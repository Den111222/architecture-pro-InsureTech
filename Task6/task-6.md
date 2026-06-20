# Настройка Rate Limiting
## Исходная конфигурация Nginx
```nginx
http {
    # Настройка upstream для балансировки нагрузки
    upstream backend_servers {
        server backend1.example.com;
        server backend2.example.com;
        server backend3.example.com;
    }

    server {
        listen 80;

        location / {
            proxy_pass http://backend_servers;
        }

    }
}
```
## Готовая конфигурация Nginx с Rate Limiting - [nginx.conf](nginx.conf)
### Объяснение настроек
* limit_req_status 429 - Возвращаем корректный HTTP статус при превышении лимита.
* * Как работает Rate Limiting
```mermaid
flowchart TD
    Start([Входящий запрос]) --> IP[Определяем IP клиента]
    IP --> Check{Лимит<br>10 запросов в минуту?}
    
    Check -->|Нет| Allow[Пропускаем запрос<br>200 OK]
    Check -->|Да| Deny[Отклоняем запрос<br>429 Too Many Requests]
    
    Allow --> End([Конец])
    Deny --> Response[Возвращаем ошибку]
    Response --> End
```
### Пример работы:
* Запрос 1-10 (в течение минуты)
```bash
curl -X GET http://api.insuretech.com/v1/policies
```
* * Ответ: 200 OK
* Запрос 11 (в течение той же минуты)
```bash
curl -X GET http://api.insuretech.com/v1/policies
```
* * Ответ: 429 Too Many Requests: **Body: {"error": "Rate limit exceeded. Maximum 10 requests per minute."}**

## Дополнительные варианты конфигурации
### Вариант 1: С разрешением "всплесков" (burst)
```nginx
limit_req_zone $binary_remote_addr zone=partner_limit:10m rate=10r/m;

server {
    location / {
        # burst=5 - разрешаем 5 дополнительных запросов сверх лимита
        # но с задержкой
        limit_req zone=partner_limit burst=5;
        limit_req_status 429;
        proxy_pass http://backend_servers;
    }
}
```
### Вариант 2: С явным ключом партнера (по API ключу)
```nginx
# Ключ: API ключ партнера (передается в заголовке)
limit_req_zone $http_x_api_key zone=partner_limit:10m rate=10r/m;

server {
    location / {
        limit_req zone=partner_limit burst=0 nodelay;
        limit_req_status 429;
        proxy_pass http://backend_servers;
    }
}
```
### Вариант 3: С разделением по методу запроса
```nginx
limit_req_zone $binary_remote_addr zone=partner_limit:10m rate=10r/m;

server {
    location /v1/api/ {
        limit_req zone=partner_limit burst=0 nodelay;
        limit_req_status 429;
        proxy_pass http://backend_servers;
    }
    
    # Для публичных эндпоинтов - другой лимит
    location /v1/public/ {
        limit_req zone=public_limit burst=0 nodelay;
        proxy_pass http://backend_servers;
    }
}
```
### Заголовки, которые должны возвращаться
* При превышении лимита рекомендуется возвращать заголовки, информирующие клиента:
```nginx

location @rate_limit {
    return 429 '{"error": "Rate limit exceeded"}\n';
    add_header Content-Type application/json;
    add_header Retry-After 60;  # рекомендуем повторить через 60 секунд
    add_header X-RateLimit-Limit 10;
    add_header X-RateLimit-Remaining 0;
    add_header X-RateLimit-Reset 60;
}
```
* * Ответ при превышении лимита
```text
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
Retry-After: 60
X-RateLimit-Limit: 10
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 60

{
  "error": "Rate limit exceeded. Maximum 10 requests per minute.",
  "retryAfter": 60,
  "limit": 10,
  "remaining": 0,
  "resetIn": 60
}
```
