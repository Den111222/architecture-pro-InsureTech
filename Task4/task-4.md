# Проектирование продажи ОСАГО
## Бизнес-требования
| Требование | Описание |
|------------|----------|
| **Новый продукт** | Оформление ОСАГО онлайн |
| **Пользовательский путь** | Заполнение заявки → Запрос предложений → Отображение по мере поступления |
| **Максимальное время ожидания** | 60 секунд |
| **Отображение** | Предложения отображаются сразу, как только пришел ответ |
| **Пиковая нагрузка** | 2 500 одновременных пользователей |
| **Страховые компании** | POST /application, GET /offer |
## Архитектурные решения
### 1. Сервис osago-aggregator
**Назначение:**
Отдельный сервис для взаимодействия со страховыми компаниями по ОСАГО.
* Почему отдельный сервис:
* * Следование тому же подходу, что и для ins-product-aggregator
* * Изоляция логики ОСАГО от других страховых продуктов
* * Возможность независимого масштабирования
* * Упрощение отладки и мониторинга
* Хранилище данных: Требуется. Зачем:
* * Хранение состояния заявок (в процессе, успешно, ошибка, таймаут)
* * Хранение промежуточных результатов от каждой страховой компании
* * Возможность восстановления после сбоев
* * Аудит и аналитика
#### Структура данных:
```mermaid
erDiagram
    osago_applications {
        uuid id PK
        uuid user_id FK
        jsonb car_data
        varchar status
        timestamp created_at
        timestamp updated_at
        timestamp expires_at
    }
    
    osago_offers {
        uuid id PK
        uuid application_id FK
        varchar insurer_name
        decimal price
        jsonb conditions
        varchar status
        int response_time_ms
        timestamp received_at
        text error_message
    }
    
    osago_applications ||--o{ osago_offers : has
```
### 2. API между core-app и osago-aggregator
```mermaid
graph LR
    CA[core-app] -->|"POST /api/v1/osago/application"| OA[osago-aggregator]
    CA -->|"GET /api/v1/osago/application/{id}/status"| OA
    CA -->|"SSE /api/v1/osago/application/{id}/stream"| OA
```
**Эндпоинты:**

| Метод | Путь | Описание | Ответ |
|-------|------|----------|-------|
| POST | /api/v1/osago/application | Создать заявку на ОСАГО | 202 Accepted с applicationId |
| GET | /api/v1/osago/application/{id}/status | Получить статус заявки и готовые предложения | Статус + список предложений |
| GET | /api/v1/osago/application/{id}/stream | SSE-стрим для получения предложений в реальном времени | Поэтапная отправка предложений |
**Пример запроса (POST):**
```json
{
  "userId": "CL12345",
  "carData": {
    "vin": "XTA211540R1234567",
    "brand": "Toyota",
    "model": "Camry",
    "year": 2020,
    "enginePower": 150,
    "licensePlate": "A123BC77"
  },
  "drivers": [
    {
      "fullName": "Иванов Иван Иванович",
      "birthDate": "1985-01-01",
      "licenseNumber": "77AA123456"
    }
  ]
}
```
**Пример ответа (202 Accepted):**
```json
{
  "applicationId": "app-12345-67890",
  "status": "PROCESSING",
  "expiresAt": "2026-01-01T12:01:00Z"
}
```
**Пример ответа (GET status):**
```json
{
  "applicationId": "app-12345-67890",
  "status": "PROCESSING",
  "offers": [
    {
      "insurer": "Страховая А",
      "price": 5000,
      "status": "SUCCESS",
      "conditions": {
        "franchise": 500,
        "coverage": 400000
      }
    }
  ]
}
```
**Пример SSE события:**
```json
event: offer
data: {
  "insurer": "Страховая Б",
  "price": 4500,
  "status": "SUCCESS",
  "conditions": {
    "franchise": 1000,
    "coverage": 400000
  }
}
```
### 3. Интеграция между веб-приложением и core-app
```mermaid
graph LR
    W[Веб-приложение] -->|REST POST| CA[core-app]
    CA -->|REST GET| W
    W -->|SSE| CA
```
#### Используемые протоколы:
| Протокол | Для чего |
|----------|----------|
| REST | Создание заявки, получение статуса |
| SSE (Server-Sent Events) | Стриминг предложений от страховых в реальном времени |
#### Почему SSE, а не WebSockets:
* Односторонний поток (сервер → клиент)
* Автоматическое переподключение
* Проще в реализации и дебаге
* Меньше накладных расходов
#### Пользовательский поток:
```mermaid
sequenceDiagram
    participant W as Веб-приложение
    participant CA as core-app
    participant OA as osago-aggregator
    participant I1 as Страховая А
    participant I2 as Страховая Б
    participant I3 as Страховая В
    
    W->>CA: POST /api/v1/osago/application
    CA->>OA: POST /api/v1/osago/application
    OA-->>CA: 202 Accepted (applicationId)
    CA-->>W: 202 Accepted (applicationId)
    
    W->>CA: SSE /api/v1/osago/application/{id}/stream
    CA->>OA: SSE /api/v1/osago/application/{id}/stream
    
    par Запрос к страховым компаниям
        OA->>I1: POST /application
        OA->>I2: POST /application
        OA->>I3: POST /application
    end
    
    par Получение ответов (по мере поступления)
        I1-->>OA: offer
        OA-->>CA: offer (SSE)
        CA-->>W: offer (SSE)
        Note over W: Отображение предложения
        
        I2-->>OA: offer
        OA-->>CA: offer (SSE)
        CA-->>W: offer (SSE)
        Note over W: Отображение предложения
        
        I3-->>OA: offer
        OA-->>CA: offer (SSE)
        CA-->>W: offer (SSE)
        Note over W: Отображение предложения
    end
    
    Note over W: Все предложения получены
```
### 4. Интеграция со страховыми компаниями
```mermaid
graph LR
    subgraph "osago-aggregator"
        OA[osago-aggregator]
    end
    
    subgraph "Страховые компании (10)"
        I1[Страховая 1-10]
    end
    
    OA -->|POST /application| I1
    
    I1 -->|GET /offer| OA
```
### 5. Паттерны отказоустойчивости
| Шаг | Паттерн | Что проверяет | Действие при сбое |
|-----|---------|---------------|-------------------|
| 1 | Rate Limiting | Лимит запросов | 429 Too Many Requests |
| 2 | Bulkhead | Свободные слоты | 503 Service Unavailable |
| 3 | Circuit Breaker | Состояние сервиса | Fallback |
| 4 | Timeout | Время ответа | Переход к Retry |
| 5 | Retry | Повторные попытки | Ошибка или Fallback |
| 6 | Fallback | Резервное значение | UNAVAILABLE |
#### 5.1. Timeout
* Где применяется: На каждый запрос к страховой компании
* Настройка:
```yaml
timeout: 60s  # Соответствует бизнес-требованию
```
* Что происходит:
* * Если страховая не ответила за 60 секунд → запрос прерывается
* * В БД сохраняется статус TIMEOUT
* * Пользователю показывается "Страховая компания не ответила"
#### 5.2. Circuit Breaker
* Где применяется: Для каждой страховой компании отдельно
* Настройка:
```yaml
circuit-breaker:
  failure-threshold: 5         # 5 ошибок подряд
  timeout: 30s                 # 30 секунд ожидания ответа
  sleep-window: 60s            # 60 секунд в открытом состоянии
  failure-threshold-percent: 50 # 50% ошибок за последние 10 запросов
```
* Что происходит:
* * Closed: Запросы идут нормально
* * Open: Все запросы к этой страховой отклоняются (после 5 ошибок)
* * Half-Open: Пробный запрос через 60 секунд для проверки
* Преимущества:
* * Защита от "медленных" или "падающих" страховых компаний
* * Остальные страховые продолжают работать
#### 5.3. Retry
* Где применяется: Для временных сетевых ошибок
* Настройка:
```yaml
retry:
  max-attempts: 3
  backoff: exponential
  initial-interval: 1s
  max-interval: 30s
  multiplier: 2
```
* Что происходит:
* * Первая попытка: 1s задержка
* * Вторая попытка: 2s задержка
* * Третья попытка: 4s задержка

**Важно: Используется только для 5xx ошибок, не для 4xx.**
#### 5.4. Rate Limiting
* Где применяется: На уровне osago-aggregator и на уровне API Gateway
* Настройки:

| Уровень | Лимит | Период |
|---------|-------|--------|
| На страховую компанию | 10 RPS | 1 секунда |
| На пользователя | 5 запросов | 1 минута |
| На IP-адрес | 50 запросов | 1 минута |
| Общий лимит | 500 RPS | 1 секунда |
#### 5.5. Bulkhead (Изоляция)
* Где применяется: Ограничение количества одновременных запросов к страховой компании
* Настройка:
```yaml
bulkhead:
  max-concurrent-calls: 20   # максимум 20 одновременных запросов
  max-wait-duration: 5s      # ожидание 5 секунд, если лимит превышен
```
#### 5.6. Fallback (Резервное поведение)
* Где применяется: При срабатывании Circuit Breaker или исчерпании Retry
* Пример:
```json
{
  "insurer": "Страховая Б",
  "status": "UNAVAILABLE",
  "price": null,
  "errorMessage": "Сервис временно недоступен"
}
```
#### Полная последовательность обработки одного запроса
```mermaid
flowchart TD
    Start([Запрос к страховой компании]) --> RateLimit{Rate Limiting<br>Лимит не превышен?}
    
    RateLimit -->|Нет| Return429[Вернуть 429<br>Too Many Requests]
    RateLimit -->|Да| Bulkhead{Bulkhead<br>Есть свободные слоты?}
    
    Bulkhead -->|Нет| Return503[Вернуть 503<br>Service Unavailable]
    Bulkhead -->|Да| CircuitBreaker{Circuit Breaker<br>Состояние CLOSED?}
    
    CircuitBreaker -->|OPEN| ReturnFallback[Вернуть Fallback<br>UNAVAILABLE]
    CircuitBreaker -->|CLOSED или HALF_OPEN| ExecuteRequest[Выполнить запрос<br>с таймаутом 60 секунд]
    
    ExecuteRequest --> Timeout{Таймаут 60 сек?}
    Timeout -->|Да| SaveTimeout[Сохранить TIMEOUT в БД]
    SaveTimeout --> RetryCheck{Retry<br>Попыток < 3?}
    
    RetryCheck -->|Да| WaitExpBackoff[Ожидание<br>1с, 2с, 4с]
    WaitExpBackoff --> ExecuteRequest
    
    RetryCheck -->|Нет| MarkError[Пометить как ERROR]
    MarkError --> CircuitBreakerCheck{Circuit Breaker<br>Ошибок > порога?}
    
    CircuitBreakerCheck -->|Да| OpenCircuit[Разомкнуть Circuit Breaker]
    CircuitBreakerCheck -->|Нет| ReturnError
    
    Timeout -->|Нет| Success[Получен успешный ответ]
    Success --> SaveOffer[Сохранить предложение в БД]
    SaveOffer --> StreamToUser[Отправить через SSE пользователю]
    StreamToUser --> End([Завершить])
    
    Return429 --> End
    Return503 --> End
    ReturnFallback --> End
    ReturnError --> End
```
#### Конфигурация (Nginx):
```nginx
# Ограничение для каждой страховой
limit_req_zone $http_x_insurer zone=insurer_limit:10m rate=10r/s;

# Ограничение на пользователя
limit_req_zone $remote_user zone=user_limit:10m rate=5r/m;

# Ограничение на IP
limit_req_zone $binary_remote_addr zone=ip_limit:10m rate=50r/m;
```
### 6. Масштабирование
#### Сервисы и их реплики:
| Сервис | Реплики | Обоснование |
|--------|---------|-------------|
| osago-aggregator | 3+ | Высокая нагрузка (2500 пользователей), неблокирующие операции |
| core-app | 3+ | Обработка запросов пользователей, создание заявок |
| client-info | 2+ | Получение данных клиентов |
| Redis | 1+ | Кэширование, сессии |
#### Почему osago-aggregator масштабируется горизонтально:
* Каждый инстанс работает с разными страховыми компаниями
* Можно распределить нагрузку по страховым компаниям (шардирование по страховой)
* При пиковой нагрузке (2500 пользователей) — добавление реплик
### 7. Итоговая схема (C4)
```mermaid
graph TB
    subgraph "Внешний мир"
        Client["Клиент<br>[Person]"]
        InsuranceSystems["Страховые компании (1-10)<br>[Software System]<br>REST API:<br>POST /application<br>GET /offer"]
    end

    subgraph "InsureTech Prod"
        WebApp["InsureTech Web<br>[Container: JavaScript, React]"]
        
        CoreApp["core-app<br>[Container: Kotlin, SpringBoot]"]
        
        subgraph "Сервис ОСАГО"
            OsagoAggregator["osago-aggregator<br>[Container: Kotlin, SpringBoot]<br>• Создание заявок<br>• Опрос страховых<br>• SSE стриминг"]
            OsagoDB[("osago-db<br>[Container: PostgreSQL]<br>Хранение заявок и предложений")]
            OsagoAggregator -->|"TCP"| OsagoDB
        end
        
        Redis[(Redis Cache<br>Кэширование)]
    end

    subgraph "Паттерны отказоустойчивости"
        Timeout["Timeout: 60s"]
        CircuitBreaker["Circuit Breaker<br>Для каждой страховой"]
        Retry["Retry<br>Exponential backoff"]
        RateLimiting["Rate Limiting<br>10 RPS на страховую"]
        Bulkhead["Bulkhead<br>20 одновременных запросов"]
        Fallback["Fallback<br>Резервное значение"]
    end

    %% Связи клиента
    Client --> WebApp
    
    %% Связи WebApp
    WebApp -->|"REST<br>POST /osago/application"| CoreApp
    WebApp -.->|"SSE<br>/osago/application/{id}/stream"| CoreApp
    WebApp -->|"REST<br>GET /osago/application/{id}"| CoreApp
    
    %% Связи core-app
    CoreApp -->|"REST<br>POST /api/v1/osago/application"| OsagoAggregator
    CoreApp -.->|"SSE<br>/api/v1/osago/application/{id}/stream"| OsagoAggregator
    CoreApp -->|"REST<br>GET /api/v1/osago/application/{id}"| OsagoAggregator
    
    %% Связи osago-aggregator
    OsagoAggregator -->|"REST<br>POST /application<br>GET /offer<br>Timeout: 60s"| InsuranceSystems
    
    %% Паттерны на связи osago-aggregator
    OsagoAggregator -.->|"Circuit Breaker"| InsuranceSystems
    OsagoAggregator -.->|"Retry"| InsuranceSystems
    OsagoAggregator -.->|"Rate Limiting<br>10 RPS"| InsuranceSystems
    OsagoAggregator -.->|"Bulkhead<br>20 concurrent"| InsuranceSystems
    OsagoAggregator -.->|"Fallback"| InsuranceSystems
    
    %% Кэширование
    CoreApp --> Redis
    OsagoAggregator --> Redis
    
    %% Паттерны на схеме
    Timeout -.-> OsagoAggregator
    CircuitBreaker -.-> OsagoAggregator
    Retry -.-> OsagoAggregator
    RateLimiting -.-> OsagoAggregator
    Bulkhead -.-> OsagoAggregator
    Fallback -.-> OsagoAggregator

    classDef container fill:#05700a,color:#ffffff
    classDef database fill:#000767,color:#ffffff
    classDef pattern fill:#694710,color:#ffffff
    classDef software fill:#46115c,color:#ffffff
    
    class WebApp,CoreApp,OsagoAggregator container
    class OsagoDB,Redis database
    class Timeout,CircuitBreaker,Retry,RateLimiting,Bulkhead,Fallback pattern
    class InsuranceSystems software
```
