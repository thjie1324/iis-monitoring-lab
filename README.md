# VMware와 Docker로 IIS 모니터링 환경 만들기

Windows IIS의 사이트별 요청 수를 Ubuntu VM의 Prometheus로 수집하고 Grafana에서 확인하는 독립 실습입니다. 웹서버에 요청을 보냈을 때 카운터가 늘어나는지 확인하는 것까지가 목표입니다.

```text
Windows 실습 서버                    VMware의 Ubuntu VM (Docker Compose)
IIS 사이트 ── Windows 성능 카운터 ──▶ windows_exporter
                                        ▲                       │
                                        └──── /metrics 수집 ── Prometheus
                                                                 ▲
                                                                 └── Grafana가 쿼리
```

## 준비

- Windows: IIS가 설치되어 있고, 테스트 페이지 하나를 열 수 있어야 합니다.
- Ubuntu VM: Docker와 Docker Compose v2가 필요합니다.
- 네트워크: Ubuntu에서 Windows의 실습용 IP와 exporter 포트에 접근할 수 있어야 합니다. IP는 Windows가 VMware 호스트인지 별도 장비인지에 따라 달라집니다. 인터넷 포트포워딩은 필요하지 않습니다.

[windows_exporter v0.32.2](https://github.com/prometheus-community/windows_exporter/tree/v0.32.2)의 공식 설치 안내에 따라 설치할 때 IIS 수집기를 명시적으로 포함합니다. [IIS 수집기 문서](https://github.com/prometheus-community/windows_exporter/blob/v0.32.2/docs/collector.iis.md)에 따르면 기본값은 비활성입니다. 내장 방화벽 예외를 넓게 열지 말고, TCP 9182는 실습용 Ubuntu VM에서만 접근할 수 있도록 제한합니다. 설치 전부터 열려 있던 광범위한 예외도 확인합니다.

설정과 실행은 [실습 절차](docs/runbook.md), 완료 기준은 [검증 기록](docs/verification.md)을 참고합니다. 현재는 실습 준비 단계이며 Windows/IIS에서의 실제 결과는 기록하지 않았습니다.
