## 🧠 배경 및 문제 상황

CI/CD 파이프라인을 통해 AWS ECR 에서 컨테이너 이미지를 가져올 때 **기본적으로 퍼블릭 네트워크 경로(NAT Gateway)** 를 통해 ECR 에 접근하고 있었습니다.

이 구성은 기능적으로는 문제가 없었지만 NAT Gateway 를 통해 송수신되는 데이터에 대해 트래픽 비용이 지속적으로 발생했고 특히 배포 빈도가 늘어나면서 예상보다 NAT 사용량 요금이 증가하고 있다는 문제를 인식하게 되었습니다.    

비용 최적화를 위해 더 효율적인 네트워크 구조를 고민하게 되었습니다.

<br>

## 🔍 문제 분석 및 고민한 방향

비용 최적화를 목적으로 아래 2가지 방법을 비교했습니다.

| **방법** | **장점** | **단점** |
|---------|---------|---------|
| Nat Gateway 유지 | - 구조가 단순하고 추가 설정 불필요 | - 데이터 송수신 비용이 지속적으로 발생 |
| Interface Endpoint 도입 | - AWS 내부망으로 통신 <br> - 트래픽 비용 절감 | - VPC 추가 설정 필요 |

Interface Endpoint 를 활용하면 퍼블릭 인터넷을 거치지 않고 AWS 내부망을 통해 ECR 에 직접 접근할 수 있어 NAT 트래픽 비용을 줄일 수 있다는 점이 큰 장점이었습니다.

또한 보안적인 측면에서도 ECR 접근이 Private Subnet 안에서만 이루어질 수 있다는 장점도 함께 고려했습니다.

<br>

## ✅ 적용 결과 및 개선 효과

- NAT Gateway 트래픽량 대폭 감소
- ECR Pull 시 데이터 전송 비용 절감
- Private Subnet 내에서만 통신 가능해 보안성 강화

비용 절감뿐만 아니라 보안성까지 동시에 확보하는 효과를 얻을 수 있었습니다.

<br>

## 📎 참고 링크

- [AWS 공식문서 - AWS PrivateLink concepts](https://docs.aws.amazon.com/vpc/latest/privatelink/concepts.html)
- [AWS 공식문서 - Amazon ECR interface VPC endpoints](https://docs.aws.amazon.com/AmazonECR/latest/userguide/vpc-endpoints.html)

<br>