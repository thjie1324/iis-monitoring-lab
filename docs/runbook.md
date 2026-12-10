# 실습 절차

1. IIS 테스트 페이지가 정상 응답하는지 직접 엽니다. Ubuntu에서도 Windows 실습 주소의 `http://<주소>:9182/metrics`에 접근해 IIS 카운터가 포함되는지 확인합니다.
2. Ubuntu VM의 저장소 루트에서 `cp .env.example .env`와 `cp prometheus/prometheus.example.yml prometheus/prometheus.yml`을 실행합니다. `.env`에는 새로운 관리자 비밀번호를, Prometheus 설정에는 VM에서 접근 가능한 Windows 주소를 넣습니다. 이미지 태그는 실습용 예시입니다. 실행 전 공식 릴리스를 보고 지원 및 보안 패치 여부를 확인해 사용할 태그를 선택합니다.
3. `docker compose config -q`로 구성을 확인한 다음 `docker compose up -d`, `docker compose ps`를 실행합니다. 문제가 있으면 `docker compose logs --tail=50`으로 확인합니다. 비밀번호가 노출될 수 있으므로 `docker compose config` 전체 출력은 공유하지 않습니다.
4. Ubuntu VM 자체에서 Prometheus는 `http://127.0.0.1:9090/targets`, Grafana는 `http://127.0.0.1:3000`으로 엽니다. 호스트에서 보려면 SSH 접근이 이미 설정된 경우에만, 호스트 터미널에서 `ssh -N -L 127.0.0.1:9090:127.0.0.1:9090 -L 127.0.0.1:3000:127.0.0.1:3000 <사용자>@<Ubuntu-VM-IP>`로 전달합니다. 도구를 보려고 컨테이너 포트를 외부에 열지 않습니다.
5. Grafana의 기본 Prometheus 데이터 소스는 Docker 내부 주소 `http://prometheus:9090`를 사용합니다. Ubuntu나 Grafana 컨테이너의 localhost를 넣는 것이 아닙니다.
6. 실습 중단은 `docker compose down`으로 합니다. 명명된 볼륨의 데이터는 유지됩니다. 기존 Grafana 볼륨이 있다면 환경 변수로 지정한 비밀번호는 최초 초기화에만 적용됩니다.
