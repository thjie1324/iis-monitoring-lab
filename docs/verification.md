# 검증 기록

Windows 11 Pro VM에 IIS와 windows_exporter 0.32.2를 설치하고, 같은 VMware NAT 네트워크의 Ubuntu 24.04 VM에서 Docker Compose로 Prometheus 3.13.7과 Grafana 13.3.3을 실행했습니다.

| 확인 지점 | 관측 결과 |
| --- | --- |
| IIS | Windows VM의 로컬 테스트 페이지에 보낸 GET 요청 20건이 모두 HTTP 200으로 응답 |
| windows_exporter | Ubuntu VM에서 `/metrics`에 접근해 `site="Default Web Site"`, `method="GET"` 시계열 확인 |
| Prometheus | `up{job="windows-iis"}`가 1이며, 해당 IIS 시계열의 누적값이 0에서 20으로 증가 |
| Grafana | `IIS Lab: Request Counter`에서 같은 시계열이 0에서 20으로 바뀌는 구간 확인 |

![Grafana에서 Default Web Site의 GET 누적 요청 수가 0에서 20으로 증가](images/grafana-iis-get-0-to-20.png)

## 같은 방식으로 확인하기

1. Prometheus에서 아래 쿼리로 기준값을 기록합니다. 사이트 이름이 다르면 먼저 레이블 값을 확인합니다.
2. Windows VM의 PowerShell에서 아래 명령을 실행합니다. 브라우저에서 IIS 페이지를 열면 부가 요청이 섞일 수 있으니, 증가량을 비교할 때는 테스트 명령만 사용합니다.
3. 다음 수집 이후 같은 쿼리를 실행해 기준값과 비교합니다. 이전에 요청이 있었다면 0이 아닐 수 있으므로 절대값이 아니라 **증가량**을 봅니다.

```promql
windows_iis_requests_total{job="windows-iis",site="Default Web Site",method="GET"}
```

```powershell
1..20 | ForEach-Object {
    curl.exe -fsS -o NUL -w '%{http_code}\n' http://127.0.0.1/
} | Group-Object
```

`up=1`은 Prometheus가 exporter 수집에 성공했다는 뜻입니다. IIS가 실제로 요청에 응답했는지는 HTTP 상태로 별도로 확인했습니다. 그래프는 누적 요청 수이며, 요청/초·오류율·알림은 이번 실습 범위에 포함하지 않았습니다.
