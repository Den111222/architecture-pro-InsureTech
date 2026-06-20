# Анализ текущей архитектуры (as-is)
```mermaid
graph TB
    subgraph "Внешний мир"
        User[Пользователи<br>Браузер]
        Partner[B2B Партнеры<br>API интеграция]
    end

    subgraph "Зона доступности 1"
        subgraph "Kubernetes Cluster 1"
            LB[LoadBalancer<br>K8s Service]
            
            subgraph "InsureTech namespace"
                CoreApp[core-app<br>Монолит]
                ClientInfo[client-info<br>Управление клиентами]
                Aggregator[ins-product-aggregator<br>Агрегатор страховых]
                Settlement[ins-comp-settlement<br>Взаиморасчеты]
            end
            
            CoreApp --> ClientInfo
            CoreApp --> Aggregator
            Settlement --> Aggregator
            Settlement --> CoreApp
        end
        
        DB[(PostgreSQL<br>Master<br>Single Instance)]
        
        CoreApp --> DB
        ClientInfo --> DB
        Aggregator --> DB
        Settlement --> DB
    end

    subgraph "Внешние системы"
        Insurance1[Страховая 1]
        Insurance2[Страховая 2]
        Insurance3[Страховая 3]
        Insurance4[Страховая 4]
        Insurance5[Страховая 5]
        PaymentService[Платёжный сервис]
    end

    User --> LB
    Partner --> LB
    LB --> CoreApp
    
    Aggregator --> Insurance1
    Aggregator --> Insurance2
    Aggregator --> Insurance3
    Aggregator --> Insurance4
    Aggregator --> Insurance5
    
    CoreApp --> PaymentService

    classDef problem fill:#cc0800,color:#fff,stroke:#cc0800
    classDef normal fill:#e3ebff,stroke:#5282ff
    
    class DB problem
    class LB problem
    class CoreApp problem
```
## Проблемы текущей архитектуры:
* Single Point of Failure: Одна зона доступности
* База данных: Один экземпляр PostgreSQL без репликации
* Монолит: core-app — единая точка отказа
* Нет кэширования: Все запросы идут в БД
* Нет CDN: Медленная загрузка статики
* Нет HPA: Ручное масштабирование
* Нет мониторинга: Проблемы узнают от пользователей
* Синхронные вызовы: Задержки от страховых компаний
* Нет Rate Limiting: Один партнер "съедает" все ресурсы
## Требования к новой архитектуре (to-be)
| Требование      | Значение |
|-----------------|----------|
| Доступность     | 99.9% |
| RTO             | 45 минут |
| RPO             | 15 минут |
| География       | Регионы РФ, все часовые пояса |
| Масштабирование | Автоматическое, горизонтальное |
| Нагрузка        | Поиск: 50 RPS, Оформление: 10 RPS |
## Архитектурные решения
### 1. Масштабирование и отказоустойчивость
#### Выбор стратегии: Горизонтальное масштабирование
##### Почему не вертикальное:
* Вертикальное масштабирование имеет аппаратные ограничения
* Стоимость растет экспоненциально
* Single Point of Failure сохраняется
##### Решение:
* Две зоны доступности (AZ) в одном регионе
* Активно-активный (Active-Active) режим
### 2. Kubernetes кластеры
#### Выбор: Два независимых кластера
##### Обоснование:
* Изоляция отказов: сбой в одной AZ не влияет на другую
* Простота обновлений: можно обновлять кластеры по очереди
* Меньше сложность, чем у растянутого кластера
* Легче отладка и мониторинг
### 3. Балансировка нагрузки
#### Три уровня балансировки:
* Глобальный уровень (CDN + DNS):
* * Распределяет трафик между AZ
* * Географическая маршрутизация (GeoDNS)
* * Health checks для каждой AZ
* Уровень кластера (Ingress Controller):
* * NGINX Ingress в каждом кластере
* * Балансировка между подами
* * L7 маршрутизация
* Уровень сервиса (Service):
* * Kubernetes Service (ClusterIP)
* * Внутренняя балансировка
### 4. База данных
* Конфигурация:
* * Patroni для управления PostgreSQL кластером
* * Master в AZ1, Replica в AZ2
* * Асинхронная репликация (Streaming Replication)
* * Резервное копирование: WAL-логи в Object Storage каждые 5 минут
* Почему не шардирование:
* * Объем данных 50 ГБ — небольшой для PostgreSQL
* * Шардирование добавляет сложность без необходимости
* * Правильная индексация + кэширование решат проблемы производительности
### 5. Кэширование
#### Redis Cluster:
* Кэширование горячих данных (продукты, тарифы)
* Кэширование сессий пользователей
* Уменьшение нагрузки на БД
### 6. CDN
#### Для статического контента:
* CSS, JS, изображения
* Ускорение загрузки в регионах
* Снижение нагрузки на backend
### 7. Мониторинг и логирование
#### Стек:
* Prometheus + Grafana для метрик
* ELK Stack для логов
* AlertManager для оповещений
## Итоговая схема технологической архитектуры (to-be)
```mermaid
graph TB
    subgraph "Внешний мир"
        User[Пользователи<br>Веб-браузер]
        Partner[B2B Партнеры<br>API интеграция]
    end

    subgraph "Глобальный уровень"
        DNS[Cloud DNS<br>GeoDNS]
        CDN[CDN<br>Статика]
        GlobalLB[Global Load Balancer<br>Распределение трафика]
        
        DNS --> GlobalLB
    end

    subgraph "Failover Strategy (Active-Active)"
        Failover[При сбое AZ1 -> весь трафик на AZ2<br>RTO: секунды-минуты <br>Соответствует требованию 45 мин]
        GlobalLB -->|Fallback| Failover
        Failover -->|Traffic| Ingress2
    end

    subgraph "Зона доступности 1 (ru-central1-a)"
        subgraph "Kubernetes Cluster 1"
            Ingress1[Ingress Controller<br>NGINX]
            
            subgraph "Микросервисы"
                CoreApp1[core-app<br>3+ реплик]
                ClientInfo1[client-info<br>2+ реплик]
                Aggregator1[ins-product-aggregator<br>2+ реплик]
                Settlement1[ins-comp-settlement<br>2+ реплик]
                Osago1[osago-aggregator<br>2+ реплик]
            end
            
            Redis1[(Redis Cache<br>Кэширование)]
            
            CoreApp1 -->|REST| ClientInfo1
            CoreApp1 -->|REST| Aggregator1
            CoreApp1 -->|REST| Osago1
            Settlement1 -->|REST| Aggregator1
            CoreApp1 --> Redis1
            ClientInfo1 --> Redis1
            Aggregator1 --> Redis1
            
            Ingress1 -.->|Liveness/Readiness| CoreApp1
            Ingress1 -.->|Liveness/Readiness| ClientInfo1
            Ingress1 -.->|Liveness/Readiness| Aggregator1
            Ingress1 -.->|Liveness/Readiness| Settlement1
            Ingress1 -.->|Liveness/Readiness| Osago1
            
            CoreApp1 -.->|Health Check| ClientInfo1
            CoreApp1 -.->|Health Check| Aggregator1
        end
        
        Comment1[Выбраны НЕЗАВИСИМЫЕ кластеры<br> Изоляция отказов<br> Простота обновлений<br> Меньше сложности]
        Ingress1 -.-> Comment1
    end

    subgraph "Зона доступности 2 (ru-central1-b)"
        subgraph "Kubernetes Cluster 2"
            Ingress2[Ingress Controller<br>NGINX]
            
            subgraph "Микросервисы"
                CoreApp2[core-app<br>3+ реплик]
                ClientInfo2[client-info<br>2+ реплик]
                Aggregator2[ins-product-aggregator<br>2+ реплик]
                Settlement2[ins-comp-settlement<br>2+ реплик]
                Osago2[osago-aggregator<br>2+ реплик]
            end
            
            Redis2[(Redis Cache<br>Кэширование)]
            
            CoreApp2 -->|REST| ClientInfo2
            CoreApp2 -->|REST| Aggregator2
            CoreApp2 -->|REST| Osago2
            Settlement2 -->|REST| Aggregator2
            CoreApp2 --> Redis2
            ClientInfo2 --> Redis2
            Aggregator2 --> Redis2
            
            Ingress2 -.->|Liveness/Readiness| CoreApp2
            Ingress2 -.->|Liveness/Readiness| ClientInfo2
            Ingress2 -.->|Liveness/Readiness| Aggregator2
            Ingress2 -.->|Liveness/Readiness| Settlement2
            Ingress2 -.->|Liveness/Readiness| Osago2
            
            CoreApp2 -.->|Health Check| ClientInfo2
            CoreApp2 -.->|Health Check| Aggregator2
        end
    end

    subgraph "База данных (Patroni кластер)"
        DBMaster[(PostgreSQL Master<br>AZ1<br>Read-Write)]
        DBReplica[(PostgreSQL Replica<br>AZ2<br>Read-Only)]
        
        DBMaster -->|Streaming Replication| DBReplica
        
        CoreApp1 -->|Read/Write| DBMaster
        ClientInfo1 -->|Read/Write| DBMaster
        ClientInfo1 -->|Read Only| DBReplica
        Aggregator1 -->|Read Only| DBReplica
        Settlement1 -->|Read/Write| DBMaster
        Osago1 -->|Read/Write| DBMaster
        
        CoreApp1 -.->|Health Check| DBMaster
        ClientInfo1 -.->|Health Check| DBMaster
        Aggregator1 -.->|Health Check| DBMaster
        Settlement1 -.->|Health Check| DBMaster
        Osago1 -.->|Health Check| DBMaster
        
        Comment2[Шардирование НЕ применяется<br> Объем данных: 50 ГБ<br> PostgreSQL справляется<br> Кэширование + индексация]
        DBMaster -.-> Comment2
    end

    subgraph "Резервное копирование"
        Backup[Object Storage<br>WAL Backup<br>каждые 5 минут]
        DBMaster -->|WAL Logs| Backup
    end

    subgraph "RTO/RPO Соответствие"
        RTO_Info[RTO: 45 минут<br> Достигнуто: секунды-минуты]
        RPO_Info[RPO: 15 минут<br> Достигнуто: 5 минут]
    end

    subgraph "Мониторинг и логирование"
        Prometheus[Prometheus<br>Метрики]
        Grafana[Grafana<br>Дашборды]
        ELK[ELK Stack<br>Логи]
        AlertManager[AlertManager<br>Оповещения]
    end

    subgraph "Внешние системы"
        Insurance[Страховые компании<br>1-10]
        PaymentService[Платёжный сервис<br>Оплата страховок]
    end

    %% Связи клиентов
    User -->|Использует| CDN
    User -->|Использует| GlobalLB
    Partner -->|Использует API| GlobalLB

    %% Глобальный уровень
    GlobalLB -->|Active-Active| Ingress1
    GlobalLB -->|Active-Active| Ingress2
    CDN -->|Статика| User

    %% Связи с БД (AZ2)
    CoreApp2 -->|Read/Write| DBMaster
    ClientInfo2 -->|Read/Write| DBMaster
    ClientInfo2 -->|Read Only| DBReplica
    Aggregator2 -->|Read Only| DBReplica
    Settlement2 -->|Read/Write| DBMaster
    Osago2 -->|Read/Write| DBMaster

    %% Связи с внешними системами
    Aggregator1 -->|REST/SOAP/GraphQL| Insurance
    Aggregator2 -->|REST/SOAP/GraphQL| Insurance
    Osago1 -->|REST/SOAP/GraphQL| Insurance
    Osago2 -->|REST/SOAP/GraphQL| Insurance
    
    CoreApp1 -->|HTTP| PaymentService
    CoreApp2 -->|HTTP| PaymentService

    %% Мониторинг
    CoreApp1 -.->|Метрики| Prometheus
    ClientInfo1 -.->|Метрики| Prometheus
    Aggregator1 -.->|Метрики| Prometheus
    Settlement1 -.->|Метрики| Prometheus
    Osago1 -.->|Метрики| Prometheus
    CoreApp2 -.->|Метрики| Prometheus
    ClientInfo2 -.->|Метрики| Prometheus
    Aggregator2 -.->|Метрики| Prometheus
    Settlement2 -.->|Метрики| Prometheus
    Osago2 -.->|Метрики| Prometheus
    DBMaster -.->|Метрики| Prometheus
    DBReplica -.->|Метрики| Prometheus
    Redis1 -.->|Метрики| Prometheus
    Redis2 -.->|Метрики| Prometheus
    
    Prometheus --> Grafana
    Prometheus --> AlertManager
    CoreApp1 -.->|Логи| ELK
    CoreApp2 -.->|Логи| ELK

    classDef improved fill:#005c0a,color:#fff,stroke:#2b8a3e
    classDef critical fill:#cc0800,color:#fff,stroke:#cc0800
    classDef normal fill:#000a8e,stroke:#5282ff,color:#ffffff
    classDef monitoring fill:#734444,stroke:#e67700,color:#fff
    classDef warning fill:#8c4900,color:#fff,stroke:#cc7a00
    classDef info fill:#004466,color:#fff,stroke:#004466
    
    class GlobalLB,CDN,DNS improved
    class Ingress1,Ingress2 improved
    class Redis1,Redis2 improved
    class DBMaster,DBReplica improved
    class Backup improved
    class Prometheus,Grafana,ELK,AlertManager monitoring
    class CoreApp1,CoreApp2,ClientInfo1,ClientInfo2,Aggregator1,Aggregator2,Settlement1,Settlement2,Osago1,Osago2 normal
    class Failover,RTO_Info,RPO_Info warning
    class Comment1,Comment2 info
```
