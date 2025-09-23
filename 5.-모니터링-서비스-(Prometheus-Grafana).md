# Grafana 대시보드
![그라파나 대시보드](https://github.com/user-attachments/assets/401b5fa3-4fba-4cee-9af3-a866c0b74375)

<br>
<br>

# Grafana 대시보드 접속 정보
[Grafana 대시보드로 이동](http://192.0.3.13:31960/d/4b545447f/1-kubernetes-all-in-one-cluster-monitoring-kr?var-duration=5m&orgId=1&from=now-3h&to=now&timezone=browser&var-node=&var-instance=prometheus&var-namespace=&var-pod=&refresh=5s)

- ID: admin
- 비밀번호 확인 방법 (마스터 서버에서 실행):
```bash
kubectl get secret --namespace ysm grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
```



