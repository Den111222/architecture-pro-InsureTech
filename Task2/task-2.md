# Динамическое масштабирование контейнеров
## Часть 1. Динамическая маршрутизация на основании показателей утилизации памяти
* Манифест Deployment - [deployment.yaml](deployment.yaml)
* Манифест Service - [service.yaml](service.yaml)
* Манифест HPA по памяти - [hpa-memory.yaml](hpa-memory.yaml)
* Locustfile для нагрузочного тестирования - [locustfile.py](locustfile.py)
### PROF
* снимки экрана - [screenshots](screenshots)
* logs - [logs](logs)
## Часть 2. Динамическая маршрутизация на основании RPS (Prometheus)
* Манифест HPA по RPS - [hpa-rps.yaml](hpa-rps.yaml)
* Установка Prometheus:
* * Добавляем репозиторий Prometheus
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```
* * Устанавливаем Prometheus
```bash
helm install prometheus prometheus-community/prometheus \
  --set server.persistentVolume.enabled=false \
  --set alertmanager.enabled=false \
  --set pushgateway.enabled=false
```
* ServiceMonitor для сбора метрик - [servicemonitor.yaml](servicemonitor.yaml)
* Проверка метрик в Prometheus
* * Пробрасываем порт Prometheus
```bash
kubectl port-forward svc/prometheus-server 9090:80
```
* * Открываем в браузере: http://localhost:9090
* * Проверяем Target: http://localhost:9090/targets
* * Проверяем метрику: http_requests_total в Graph
### PROOF
снимки экрана - [screenshots](screenshots)

