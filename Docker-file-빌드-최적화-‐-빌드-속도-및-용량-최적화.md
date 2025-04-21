## 🧠 배경 및 문제 상황

Docker 기반 CI/CD 환경에서 컨테이너 이미지 용량이 불필요하게 크고 빌드 시간이 오래 걸리는 문제를 확인했습니다.
또한 빌드 단계에서 매번 의존성을 다시 설치하거나 불필요한 파일까지 포함되어 배포 효율성과 유지보수성에도 영향을 줄 수 있다고 판단했습니다.

이를 해결하기 위해 이미지 용량을 줄이고 빌드 속도와 재사용성을 개선하는 최적화가 필요했습니다.

<br>

## 🔍 문제 분석 및 고민한 방향

Dockerfile 최적화를 위해 아래와 같은 항목을 중심으로 검토하였습니다

| **항목** | **선택지** | **비교** |
|---------|----------|---------|
| 베이스 이미지 | openjdk:17-jdk vs openjdk:17-jdk-slim | - 용량 차이 <br> - 기능 차이 |
| 빌드 방식 | 단일 스테이지 vs 멀티 스테이지 | - 보안성 <br> - 빌드 범위 제어 |
| 캐시 전략 | 전체 복사 vs .gradle 분리 복사 | - 캐시 재사용 <br> - 빌드 속도 향상 |

- **베이스 이미지** - openjdk:17-jdk-slim 은 일반 JDK 이미지보다 가볍고 실행에 필요한 필수 구성만 포함하여 122MB 이상 경량화 가능
- **멀티 스테이지 빌드** - 빌드 도구와 실행 환경을 분리하여 보안성과 유지보수성 향상
- **캐시 분리 전략** - build.gradle, settings.gradle 을 먼저 복사해 캐시 레이어를 효율적으로 활용함으로써 빌드 시간 대폭 단축

<br>

## ⚙️ 선택한 기술 및 구현 방식

### ✅ 베이스 이미지 최적화

~~~ dockerfile
FROM openjdk:17-jdk-slim
VOLUME /tmp
COPY build/libs/*SNAPSHOT.jar app.jar
ENTRYPOINT ["java", "-jar", "/app.jar"]
~~~

- 기존의 openjdk:17-jdk 에서 slim 이미지로 변경
- 약 122MB 의 이미지 크기 감소 확인

### ✅ 멀티 스테이지 빌드 적용

~~~ dockerfile
FROM gradle:8.4-jdk17 AS builder
WORKDIR /app
COPY . .
RUN gradle build --no-daemon -x test

FROM openjdk:17-jdk-slim
VOLUME /tmp
COPY --from=builder /app/build/libs/*SNAPSHOT.jar app.jar
ENTRYPOINT ["java", "-jar", "/app.jar"]
~~~

- 약 0.23mb 의 이미지 크기 감소 확인
- 기존 단일 스테이지의 경우에도 .jar 만 포함되므로 큰 효과는 없었음
- 하지만 보안성 및 유지보수성은 향상됨

### ✅ 빌드 캐시 레이어 분리 전략 적용

~~~ dockerfile
FROM gradle:8.4-jdk17 AS builder
WORKDIR /app

COPY build.gradle .
COPY settings.gradle .
RUN gradle build --no-daemon -x test || true

COPY . .
RUN gradle build --no-daemon -x test

FROM openjdk:17-jdk-slim
VOLUME /tmp
COPY --from=builder /app/build/libs/*SNAPSHOT.jar app.jar
ENTRYPOINT ["java", "-jar", "/app.jar"]
~~~

- 캐시 레이어를 활용해 gradle 의존성 재설치 방지
- 전체 빌드 시간 26.9초 → 1.9초로 약 93% 시간 절감

<br>

## ✅ 적용 결과 및 개선 효과

| **항목** | **Before** | **After** | **개선 효과** |
|---------|------------|-----------|-------------|
| Docker 이미지 용량 | 약 900.52MB | 약 777.6MB | 약 122.92MB 감소 |
| 빌드 시간 | 26.9 초 | 1.9 초 | 약 93% 단축 |
| 이미지 빌드 방식 | 단일 스테이지 | 멀티 스테이지 | 보안성 & 유지보성 개선 |

- CI/CD 전체 속도 향상
- 배포 및 테스트 환경에서 더 빠른 이미지 pull 가능
- 운영 환경에서 리소스 효율성 향상

<br>

## 📎 참고 이미지
| **구분** | **스크린샷** |
|---------|------------|
| 베이스 이미지 변경 전 → 후 | <img width="670" src="https://github.com/user-attachments/assets/31e8f6eb-9844-4819-b930-e7e9db8439f1"/> <br> <img width="670" src="https://github.com/user-attachments/assets/2ee74e5d-dc3b-49a7-aef0-dcd03fd31184"/> |
| 멀티 스테이지 적용 전 → 후 | <img width="670" src="https://github.com/user-attachments/assets/2ee74e5d-dc3b-49a7-aef0-dcd03fd31184"/> <br> <img width="670" src="https://github.com/user-attachments/assets/5a85b122-61c7-4850-8abb-7c9f4b8a1794"/>|
| 캐시 전략 적용 전 → 후 | <img width="340" src="https://github.com/user-attachments/assets/8634dce2-9664-4d68-bfac-6aafcba38dee"/> <br> <img width="340" src="https://github.com/user-attachments/assets/8d9ecbf4-882c-4e87-b061-f15bce17df88"/> |

<br>