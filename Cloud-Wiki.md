## 단계별 설계 문서

1단계 - [EC2 + Docker Compose 기반 초기 배포 설계](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/EC2---Docker-Compose-%EA%B8%B0%EB%B0%98-%EC%B4%88%EA%B8%B0-%EB%B0%B0%ED%8F%AC-%EC%84%A4%EA%B3%84)

2단계 - [CI 파이프라인 설계](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/Need-U-V1-:-CI(%EC%A7%80%EC%86%8D%EC%A0%81-%ED%86%B5%ED%95%A9)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EC%84%A4%EA%B3%84)

3단계 - [CD 파이프라인 설계](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/Need-U-V1-:-CD-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EC%84%A4%EA%B3%84)

4단계 - [컨테이너 기반 서비스 확장 및 운영 자동화 설계](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88-%EA%B8%B0%EB%B0%98-%EC%84%9C%EB%B9%84%EC%8A%A4-%ED%99%95%EC%9E%A5-%EB%B0%8F-%EC%9A%B4%EC%98%81-%EC%9E%90%EB%8F%99%ED%99%94-%EC%84%A4%EA%B3%84)

5단계 - [Kubernetes 기반 운영 플랫폼 설계](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/Kubernetes-%EA%B8%B0%EB%B0%98-%EC%9A%B4%EC%98%81-%ED%94%8C%EB%9E%AB%ED%8F%BC-%EC%84%A4%EA%B3%84)
- [AI 추론 플랫폼 및 멀티 클라우드 도입 결정](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/AI-%EC%B6%94%EB%A1%A0-%ED%94%8C%EB%9E%AB%ED%8F%BC-%EB%B0%8F-%EB%A9%80%ED%8B%B0-%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-%EB%8F%84%EC%9E%85-%EA%B2%B0%EC%A0%95)

## 단계별 개발 문서
### v1: 컨테이너 기반 초기 배포
M1 - [애플리케이션 Docker Image 구성](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/M1-%E2%80%90-%EC%95%A0%ED%94%8C%EB%A6%AC%EC%BC%80%EC%9D%B4%EC%85%98-Docker-Image-%EA%B5%AC%EC%84%B1)

M2 - [Docker Compose 기반 서비스 실행 환경 구성](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/M2-%E2%80%90-Docker-Compose-%EA%B8%B0%EB%B0%98-%EC%84%9C%EB%B9%84%EC%8A%A4-%EC%8B%A4%ED%96%89-%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%84%B1)

M3 - [Docker Compose 기반 CI CD 파이프라인 구성](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/M3-%E2%80%90-Docker-Compose-%EA%B8%B0%EB%B0%98-CI-CD-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%84%B1)

M5 - [SLI/SLO 설계 및 문서화](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/M5-%E2%80%90-SLI-SLO-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EB%AC%B8%EC%84%9C%ED%99%94)

M6 - [배포 검증 및 롤백 프로세스 정립](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/M6-%E2%80%90-%EB%B0%B0%ED%8F%AC-%EA%B2%80%EC%A6%9D-%EB%B0%8F-%EB%A1%A4%EB%B0%B1-%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4-%EC%A0%95%EB%A6%BD)

M7 - [장애 알림 시스템 구축](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/M7-%E2%80%90-%EC%9E%A5%EC%95%A0-%EC%95%8C%EB%A6%BC-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EA%B5%AC%EC%B6%95)

M8 - [부하 테스트 시나리오 설계 및 구현](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/M8-%E2%80%90-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EA%B5%AC%ED%98%84)

M11 - [배포 이후 이슈 리포트 작성](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/M11-%E2%80%90-%EB%B0%B0%ED%8F%AC-%EC%9D%B4%ED%9B%84-%EC%9D%B4%EC%8A%88-%EB%A6%AC%ED%8F%AC%ED%8A%B8-%EC%9E%91%EC%84%B1)

M12 - [병목 지점 분석 및 비용 예측](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/M12-%E2%80%90-%EB%B3%91%EB%AA%A9-%EC%A7%80%EC%A0%90-%EB%B6%84%EC%84%9D-%EB%B0%8F-%EB%B9%84%EC%9A%A9-%EC%98%88%EC%B8%A1)

### v2: 확장 가능한 클라우드 아키텍처
M13 - [현재 Docker Compose 기반 구조의 한계 분석](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/M13-%E2%80%90-%ED%98%84%EC%9E%AC-Docker-Compose-%EA%B8%B0%EB%B0%98-%EA%B5%AC%EC%A1%B0%EC%9D%98-%ED%95%9C%EA%B3%84-%EB%B6%84%EC%84%9D)

M14 - [데이터베이스 무중단 마이그레이션](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/Need-U-V1-%E2%86%92-V2-DB-%EB%AC%B4%EC%A4%91%EB%8B%A8-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-%EC%84%A4%EA%B3%84)
- [1차 리허설 시나리오](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/1%EC%B0%A8-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-%EB%A6%AC%ED%97%88%EC%84%A4-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4)
- [1차 리허설 결과](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/V1-%E2%86%92-V2-Staging-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-1%EC%B0%A8-%EB%A6%AC%ED%97%88%EC%84%A4-%EA%B2%B0%EA%B3%BC-%EB%B3%B4%EA%B3%A0%EC%84%9C)
- [2차 리허설 결과](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/NeedU-V1-%E2%86%92-V2-2%EC%B0%A8-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-%EB%A6%AC%ED%97%88%EC%84%A4-%EA%B2%B0%EA%B3%BC-%EB%B3%B4%EA%B3%A0%EC%84%9C)
- [3차 리허설 결과](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/V1-%E2%86%92-V2-Staging-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-3%EC%B0%A8-%EB%A6%AC%ED%97%88%EC%84%A4-%EA%B2%B0%EA%B3%BC#8-gate-off-%EC%9D%B4%ED%9B%84-%EC%A1%B0%ED%9A%8C-api-%EB%B3%B5%EA%B5%AC-%EA%B2%80%EC%A6%9D)
- [4차 리허설 결과](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/V1-%E2%86%92-V2-Staging-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-4%EC%B0%A8-%EB%A6%AC%ED%97%88%EC%84%A4-%EA%B2%B0%EA%B3%BC-%EB%B3%B4%EA%B3%A0%EC%84%9C)
- [5차 리허설 결과](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/NeedU-V1-%E2%86%92-V2-5%EC%B0%A8-Production-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-%EA%B2%B0%EA%B3%BC-%EB%B3%B4%EA%B3%A0%EC%84%9C)
- [6차 리허설 결과](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/NeedU-V1-%E2%86%92-V2-Production-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-%EA%B2%B0%EA%B3%BC-%EB%B3%B4%EA%B3%A0%EC%84%9C)
- [NeedU V1 → V2 마이그레이션 1~6차 비교 및 개선 결과](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/NeedU-V1-%E2%86%92-V2-%EB%A7%88%EC%9D%B4%EA%B7%B8%EB%A0%88%EC%9D%B4%EC%85%98-1~6%EC%B0%A8-%EB%B9%84%EA%B5%90-%EB%B0%8F-%EA%B0%9C%EC%84%A0-%EA%B2%B0%EA%B3%BC)

M15 - [IaC 도입 및 확장된 인프라 구조 문서화](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/IaC-%EB%8F%84%EC%9E%85-%EB%B0%8F-%ED%99%95%EC%9E%A5%EB%90%9C-%EC%9D%B8%ED%94%84%EB%9D%BC-%EA%B5%AC%EC%A1%B0-%EB%AC%B8%EC%84%9C%ED%99%94)

M16 - [CI/CD 파이프라인 재설계](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/CI-CD-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EC%9E%AC%EC%84%A4%EA%B3%84)

M18 - [다중 인스턴스 환경 부하 테스트](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/%5BM18%5D-V2-Staging-%EB%8B%A4%EC%A4%91-%EC%9D%B8%EC%8A%A4%ED%84%B4%EC%8A%A4-%ED%99%98%EA%B2%BD-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B2%B0%EA%B3%BC)

M25 - [병목 지점 및 장애 대응 결과 분석](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/%5BM25%5D-NeedU-V2-%EB%B3%91%EB%AA%A9-%EC%A7%80%EC%A0%90-%EB%B0%8F-%EC%9E%A5%EC%95%A0-%EB%8C%80%EC%9D%91-%EA%B2%B0%EA%B3%BC-%EB%B6%84%EC%84%9D) 

M34 - [최종 아키텍처 부하 테스트](https://github.com/100-hours-a-week/KTB4-4th-wiki/wiki/%EC%B5%9C%EC%A2%85-%EC%95%84%ED%82%A4%ED%85%8D%EC%B3%90-%EB%B6%80%ED%95%98-%ED%85%8C%EC%8A%A4%ED%8A%B8)