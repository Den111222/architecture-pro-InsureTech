#  Переход на Event-Driven архитектуру
## Архитектура as-is
```mermaid
graph TB
    subgraph "Внешний мир"
        Client["Клиент<br>[Person]"]
        PartnerSystems["Системы партнёров<br>[Software System]<br>Системы партнёров, интегрирующие<br>страховые услуги в свои продукты"]
        InsuranceSystems["Системы страховых компаний<br>[Software System]<br>Предоставляют API для получения<br>актуальных тарифов, андерайтинга<br>и оформления страховых продуктов"]
        PaymentSystem["Платёжный сервис<br>[Software System]<br>Внешний платёжный сервис, через который<br>осуществляется оплата страховок"]
    end

    subgraph "InsureTech Prod [Виртуальная машина]"
        
        subgraph "Веб-приложение"
            WebApp["InsureTech Web<br>[Container: JavaScript, React]<br>Веб-приложение InsureTech"]
        end
        
        subgraph "Сервис управления клиентами"
            ClientInfo["client-info<br>[Container: Kotlin, SpringBoot]<br>Сервис для учёта клиентских данных"]
            ClientDB[("client-info-db<br>[Container: PostgreSQL]<br>БД используется для хранения данных клиентов:<br>ФИО, телефон, паспорт и др.")]
            ClientInfo -->|"Работа с данными [TCP]"| ClientDB
        end
        
        subgraph "Основной монолит"
            CoreApp["core-app<br>[Container: Kotlin, SpringBoot]<br>Монолитное приложение:<br>• отображает данные о доступных страховых продуктах<br>• оформляет новые страховки<br>• отображает информацию о купленных страховках"]
            MainDB[("core-app-db<br>[Container: PostgreSQL]<br>БД используется для хранения тарифов<br>страховых компаний, а также заявок<br>клиентов на страховые продукты")]
            CoreApp -->|"Работа с данными [TCP]"| MainDB
        end
        
        subgraph "Сервис агрегации продуктов"
            ProductAggregator["ins-product-aggregator<br>[Container: Kotlin, SpringBoot]<br>Сервис для интеграции со страховыми компаниями<br>с целью получения информации по страховым продуктам.<br>Предоставляет единый API для core-app"]
        end
        
        subgraph "Сервис взаиморасчётов"
            Settlement["ins-comp-settlement<br>[Container: Kotlin, SpringBoot]<br>Сервис для осуществления взаиморасчётов<br>со страховыми компаниями"]
            SettlementDB[("ins-comp-settlement-db<br>[Container: PostgreSQL]<br>БД используется для хранения данных<br>об оформленных страховках и условиях<br>взаиморасчётов с клиентами")]
            Settlement -->|"Работа с данными [TCP]"| SettlementDB
        end
        
    end

    %% Связи клиента
    Client -->|"Веб-браузер"| WebApp
    Client -->|"Оплата [HTTP]"| PaymentSystem

    %% Связи веб-приложения
    WebApp -->|"1. Получение тарифов<br>2. Создание заявок на страховки [REST]"| CoreApp
    WebApp -->|"Получение/сохранение информации<br>о клиентах [REST]"| ClientInfo
    WebApp -->|"Проведение оплаты за страховки (redirect) [HTTP]"| PaymentSystem

    %% Связи core-app
    CoreApp -->|"Получение/сохранение информации<br>о клиентах [REST]"| ClientInfo
    CoreApp -->|"Получение информации по продуктам<br>и тарифам [REST]"| ProductAggregator
    CoreApp -->|"Проведение оплаты за страховки [HTTP]"| PaymentSystem

    %% Связи агрегатора
    ProductAggregator -->|"Получение информации по продуктам<br>и тарифам [REST/SOAP/GraphQL]"| InsuranceSystems

    %% Связи сервиса взаиморасчётов
    Settlement -->|"Получение информации об<br>оформленных страховках [REST]"| CoreApp
    Settlement -->|"Получение информации по продуктам<br>и тарифам [REST]"| ProductAggregator
    Settlement -->|"Передача данных для<br>взаиморасчётов [REST/SOAP/GraphQL]"| InsuranceSystems

    %% Связи партнёров
    PartnerSystems -->|"Оформление страховок [REST]"| CoreApp

    %% Стили
    classDef person fill:#083F75,color:#fff,stroke:#06315C
    classDef software fill:#8C8496,color:#fff,stroke:#736782
    classDef container fill:#23A2D9,color:#fff,stroke:#0E7DAD
    classDef database fill:#23A2D9,color:#fff,stroke:#0E7DAD,shape:cylinder
    
    class Client person
    class PartnerSystems,InsuranceSystems,PaymentSystem software
    class WebApp,ClientInfo,CoreApp,ProductAggregator,Settlement container
    class ClientDB,MainDB,SettlementDB database
```
## Анализ текущей архитектуры
| № | От | К | Протокол | Описание | Периодичность |
|---|----|---|----------|----------|---------------|
| 1 | core-app | ins-product-aggregator | REST | Получение информации по продуктам и тарифам | Каждые 15 минут |
| 2 | ins-comp-settlement | ins-product-aggregator | REST | Получение информации по продуктам и тарифам | Раз в сутки (ночью) |
| 3 | ins-comp-settlement | core-app | REST | Получение информации об оформленных страховках | Раз в сутки |
| 4 | ins-product-aggregator | Страховые компании (1-5) | REST/SOAP/GraphQL | Получение информации по продуктам и тарифам | При каждом запросе |
| 5 | ins-comp-settlement | Страховые компании (1-5) | REST/SOAP/GraphQL | Передача данных для взаиморасчётов | Раз в месяц |
## Проблемы текущей архитектуры
```mermaid
graph TB
    subgraph "Проблемы текущей архитектуры"
        P1["1. Высокая связанность (Tight Coupling)<br>Синхронные REST вызовы между сервисами"]
        P2["2. Избыточный RPS<br>core-app опрашивает aggregator каждые 15 минут"]
        P3["3. Медленные внешние API<br>Время ответа ограничено самым медленным партнером"]
        P4["4. Риск потери данных<br>При сбое REST-запроса реестр не формируется"]
        P5["5. Сложность масштабирования<br>При 10 страховых время ответа удвоится"]
        P6["6. Отсутствие гарантий доставки<br>При сбое ins-product-aggregator данные теряются"]
        P7["7. Нет реального времени<br>Данные устаревают до 24 часов"]
        P8["8. Каскадные отказы<br>Сбой одного сервиса влияет на все зависимые"]
    end
    
    classDef problem fill:#cc0800,color:#fff,stroke:#cc0800
    class P1,P2,P3,P4,P5,P6,P7,P8 problem
```
## Детальное описание проблем
### 1. Высокая связанность (Tight Coupling)
```mermaid
sequenceDiagram
    participant CA as core-app
    participant IPA as ins-product-aggregator
    participant INS as Страховые компании
    
    CA->>IPA: REST запрос (каждые 15 минут)
    activate IPA
    IPA->>INS: Запрос к страховой 1
    INS-->>IPA: Ответ
    IPA->>INS: Запрос к страховой 2
    INS-->>IPA: Ответ
    IPA->>INS: Запрос к страховой 3
    INS-->>IPA: Ответ
    IPA->>INS: Запрос к страховой 4
    INS-->>IPA: Ответ
    IPA->>INS: Запрос к страховой 5
    INS-->>IPA: Ответ
    IPA-->>CA: Агрегированный ответ
    deactivate IPA
```
#### Риски:
* Если одна страховая компания отвечает медленно (30+ секунд) — весь запрос тормозится
* Если одна страховая компания недоступна — core-app получает ошибку
* При добавлении 10 страховых компаний время ответа удваивается
### 2. Избыточный опрос (Polling)
```mermaid
graph LR
    subgraph "Текущая модель (Pull)"
        CA[core-app] -->|Каждые 15 минут| IPA[ins-product-aggregator]
        S[ins-comp-settlement] -->|Раз в сутки| IPA
        S -->|Раз в сутки| CA
    end
    
    classDef pull fill:#cc0800,color:#fff
    class CA,IPA,S pull
```
#### Риски:
* core-app создает лишнюю нагрузку даже при отсутствии изменений
* ins-comp-settlement получает устаревшие данные (до 24 часов)
* В пиковые часы нагрузка на aggregator возрастает кратно
### 3. Риск потери данных при формировании реестра
```mermaid
sequenceDiagram
    participant S as ins-comp-settlement
    participant CA as core-app
    
    Note over S: Раз в сутки (ночью)
    S->>CA: REST запрос на получение страховок
    alt Запрос успешен
        CA-->>S: Список страховок
        S->>S: Формирование реестра
    else Сбой core-app
        CA-->>S: 500 Internal Server Error
        S->>S: Реестр не сформирован
        Note over S: Задержка выплат агентских премий
    else Сбой сети
        S->>CA: Таймаут
        S->>S: Реестр не сформирован
    end
```
#### Риски:
* При сбое запроса реестр не формируется
* Задержка выплат агентских премий
* Репутационные риски для компании
## Решение: Event-Driven архитектура с Kafka
### Общая архитектура
```mermaid
graph TB
    subgraph "Внешний мир"
        User[Пользователи]
        Partner[B2B Партнеры]
    end

    subgraph "API Gateway"
        Gateway[API Gateway]
    end

    subgraph "Зона доступности 1"
        subgraph "Kubernetes Cluster 1"
            subgraph "Микросервисы"
                CoreApp1[core-app<br>3+ реплик]
                ClientInfo1[client-info<br>2+ реплик]
                Aggregator1[ins-product-aggregator<br>2+ реплик]
                Settlement1[ins-comp-settlement<br>2+ реплик]
                Osago1[osago-aggregator<br>2+ реплик]
            end
            
            Redis1[(Redis Cache<br>Кэширование)]
            
            CoreApp1 --> ClientInfo1
            CoreApp1 --> Aggregator1
            CoreApp1 --> Osago1
            Settlement1 --> Aggregator1
            CoreApp1 --> Redis1
            ClientInfo1 --> Redis1
            Aggregator1 --> Redis1
        end
    end

    subgraph "Зона доступности 2"
        subgraph "Kubernetes Cluster 2"
            subgraph "Микросервисы"
                CoreApp2[core-app<br>3+ реплик]
                ClientInfo2[client-info<br>2+ реплик]
                Aggregator2[ins-product-aggregator<br>2+ реплик]
                Settlement2[ins-comp-settlement<br>2+ реплик]
                Osago2[osago-aggregator<br>2+ реплик]
            end
            
            Redis2[(Redis Cache<br>Кэширование)]
            
            CoreApp2 --> ClientInfo2
            CoreApp2 --> Aggregator2
            CoreApp2 --> Osago2
            Settlement2 --> Aggregator2
            CoreApp2 --> Redis2
            ClientInfo2 --> Redis2
            Aggregator2 --> Redis2
        end
    end

    subgraph "Event Streaming Platform"
        Kafka[Apache Kafka<br>Кластер из 3 брокеров]
        
        subgraph "Topics"
            T1[(product-updates<br>Partitions: 3<br>Replication: 3)]
            T2[(policy-events<br>Partitions: 3<br>Replication: 3)]
            T3[(tariff-changes<br>Partitions: 3<br>Replication: 3)]
        end
    end

    subgraph "Transactional Outbox"
        Outbox1[(Outbox Table<br>ins-product-aggregator)]
        Outbox2[(Outbox Table<br>core-app)]
        Publisher1[Outbox Publisher<br>Debezium CDC]
        Publisher2[Outbox Publisher<br>Debezium CDC]
        
        Aggregator1 -->|"Сохраняет событие"| Outbox1
        CoreApp1 -->|"Сохраняет событие"| Outbox2
        Outbox1 -->|"CDC читает"| Publisher1
        Outbox2 -->|"CDC читает"| Publisher2
    end

    subgraph "Consumers"
        CoreConsumer[core-app<br>Kafka Consumer<br>Consumer Group: core-group]
        SettlementConsumer[ins-comp-settlement<br>Kafka Consumer<br>Consumer Group: settlement-group]
    end

    subgraph "Schema Registry"
        SR[Schema Registry<br>Управление схемами]
        Kafka --> SR
    end

    subgraph "База данных (Patroni кластер)"
        DBMaster[(PostgreSQL Master<br>AZ1<br>Read-Write)]
        DBReplica[(PostgreSQL Replica<br>AZ2<br>Read-Only)]
        
        DBMaster -->|Streaming Replication| DBReplica
    end

    subgraph "Внешние системы"
        Insurance[Страховые компании<br>1-10]
    end

    %% Связи клиентов
    User --> Gateway
    Partner --> Gateway
    Gateway --> CoreApp1
    Gateway --> CoreApp2
    Gateway --> ClientInfo1
    Gateway --> ClientInfo2

    %% Связи с БД
    CoreApp1 --> DBMaster
    ClientInfo1 --> DBMaster
    ClientInfo1 --> DBReplica
    Aggregator1 --> DBReplica
    Settlement1 --> DBMaster
    Osago1 --> DBMaster
    
    CoreApp2 --> DBMaster
    ClientInfo2 --> DBMaster
    ClientInfo2 --> DBReplica
    Aggregator2 --> DBReplica
    Settlement2 --> DBMaster
    Osago2 --> DBMaster

    %% Связи Outbox с Kafka
    Publisher1 -->|"Публикует"| T1
    Publisher1 -->|"Публикует"| T3
    Publisher2 -->|"Публикует"| T2

    %% Связи Kafka с consumers
    T1 -->|"product-updates"| CoreConsumer
    T1 -->|"product-updates"| SettlementConsumer
    T2 -->|"policy-events"| SettlementConsumer
    T3 -->|"tariff-changes"| CoreConsumer
    T3 -->|"tariff-changes"| SettlementConsumer
    
    %% Связи топиков
    T1 -->|"Регистрация схемы"| SR
    T2 -->|"Регистрация схемы"| SR
    T3 -->|"Регистрация схемы"| SR
    CoreConsumer -->|"Проверка схемы"| SR
    SettlementConsumer -->|"Проверка схемы"| SR

    %% Связи с внешними системами
    Aggregator1 --> Insurance
    Aggregator2 --> Insurance
    Osago1 --> Insurance
    Osago2 --> Insurance

    %% Health Checks
    CoreApp1 -.->|"Health Check"| DBMaster
    CoreApp2 -.->|"Health Check"| DBMaster

    classDef event fill:#005c0a,color:#ffffff
    classDef outbox fill:#ab0d20,color:#ffffff
    classDef consumer fill:#000a8e,color:#ffffff
    
    class Kafka,T1,T2,T3 event
    class Outbox1,Outbox2,Publisher1,Publisher2 outbox
    class CoreConsumer,SettlementConsumer consumer
    class CoreApp1,CoreApp2,ClientInfo1,ClientInfo2,Aggregator1,Aggregator2,Settlement1,Settlement2,Osago1,Osago2 container
```
#### Детали реализации:
1. Топики Kafka

| Топик | Партиции | Репликация | Retention | Описание |
|-------|----------|------------|-----------|----------|
| product-updates | 3 | 3 | 7 дней | Изменения продуктов и тарифов |
| policy-events | 3 | 3 | 30 дней | События по страховкам (создание, изменение, оплата) |
| tariff-changes | 3 | 3 | 7 дней | Изменения тарифов страховых компаний |
2. Schema Registry
* Для управления схемами событий используется Schema Registry.
* Функции:
* * Версионирование схем
* * Совместимость между версиями
* * Валидация сообщений
* * Эволюция схем без поломок
* Поддерживаемые форматы:
* * JSON Schema
* * Avro
* * Protobuf
3. Схемы событий:
* Событие ProductUpdated
```json
{
  "eventId": "uuid",
  "eventType": "PRODUCT_UPDATED",
  "timestamp": "2026-01-01T12:00:00Z",
  "source": "ins-product-aggregator",
  "data": {
    "productId": "P12345",
    "name": "Страхование жизни",
    "tariffs": [
      {
        "id": "T123",
        "minAmount": 10000,
        "maxAmount": 1000000,
        "rate": 0.02
      }
    ],
    "insurer": "Страховая_А",
    "validFrom": "2026-01-01",
    "validTo": "2026-12-31"
  }
}
```
* Событие PolicyCreated
```json
{
  "eventId": "uuid",
  "eventType": "POLICY_CREATED",
  "timestamp": "2026-01-01T12:00:00Z",
  "source": "core-app",
  "data": {
    "policyId": "POL12345",
    "clientId": "CL12345",
    "productId": "P12345",
    "amount": 100000,
    "premium": 2000,
    "status": "ACTIVE",
    "createdAt": "2026-01-01T12:00:00Z",
    "validFrom": "2026-01-01",
    "validTo": "2027-01-01"
  }
}
```
* Событие TariffChanged
```json
{
  "eventId": "uuid",
  "eventType": "TARIFF_CHANGED",
  "timestamp": "2026-01-01T12:00:00Z",
  "source": "ins-product-aggregator",
  "data": {
    "tariffId": "T123",
    "oldRate": 0.02,
    "newRate": 0.025,
    "effectiveFrom": "2026-02-01"
  }
}
```
3. Transactional Outbox паттерн
```mermaid
sequenceDiagram
    participant A as ins-product-aggregator
    participant DB as PostgreSQL
    participant Outbox as Outbox Table
    participant D as Debezium CDC
    participant K as Kafka
    participant C as Consumer (core-app/settlement)
    
    Note over A,DB: 1. Транзакционное сохранение
    A->>DB: BEGIN TRANSACTION
    A->>DB: UPDATE products
    A->>Outbox: INSERT INTO outbox<br>(event_id, event_type, payload, status)
    A->>DB: COMMIT
    
    Note over Outbox,D: 2. CDC чтение
    D->>Outbox: Читает WAL логи
    D->>Outbox: Находит новые события
    D->>K: Публикует в Kafka
    
    Note over K,C: 3. Доставка
    K->>C: Доставляет сообщение
    C->>C: Обрабатывает событие
    C->>K: Подтверждение (ACK)
    
    Note over Outbox: 4. Очистка
    D->>Outbox: UPDATE status = 'SENT'
    Outbox->>Outbox: Автоматическая очистка через 24 часа
```
4. Новые потоки данных
```mermaid
graph TB
    subgraph "1. Обновление продуктов (было: Polling)"
        A1[ins-product-aggregator] -->|Получает данные| INS[Страховые компании]
        A1 -->|Публикует| T1[product-updates]
        T1 -->|Читает| C1[core-app]
        T1 -->|Читает| C2[ins-comp-settlement]
        
        Note1["Обновление в реальном времени<br>Нет лишних запросов"]
    end
    
    subgraph "2. Оформление страховок (было: REST запрос раз в сутки)"
        C3[core-app] -->|Публикует| T2[policy-events]
        T2 -->|Читает| C4[ins-comp-settlement]
        
        Note2["Реестр формируется в реальном времени<br>Нет риска потери данных"]
    end
    
    subgraph "3. Изменение тарифов (новый поток)"
        A2[ins-product-aggregator] -->|Публикует| T3[tariff-changes]
        T3 -->|Читает| C5[core-app]
        T3 -->|Читает| C6[ins-comp-settlement]
        
        Note3["Мгновенное обновление тарифов<br>Актуальные цены"]
    end
    
    classDef producer fill:#0066cc,color:#fff
    classDef topic fill:#f9a825,color:#fff
    classDef consumer fill:#0088aa,color:#fff
    classDef note fill:#005c0a,stroke:#5282ff
    
    class A1,A2,C3 producer
    class T1,T2,T3 topic
    class C1,C2,C4,C5,C6 consumer
    class Note1,Note2,Note3 note
```
5. Обработка ошибок и гарантии доставки
```mermaid
graph TB
    subgraph "Уровни гарантий"
        G1["1. At-least-once доставка<br>Kafka гарантирует доставку минимум 1 раз"]
        G2["2. Dead Letter Queue (DLQ)<br>Неудачные сообщения отправляются в DLQ для анализа"]
        G3["3. Retry с экспоненциальной задержкой<br>Повторные попытки с увеличивающимся интервалом"]
        G4["4. Мониторинг потребителей<br>Lag мониторинг, оповещения"]
    end
    
    classDef guarantee fill:#005c0a,color:#fff
    class G1,G2,G3,G4 guarantee
```
6. Конфигурация Kafka - [kafka-config.yaml](kafka-config.yaml)
### Обновленная диаграмма контейнеров C4
```mermaid
graph TB
    subgraph "Внешний мир"
        Client["Клиент<br>[Person]"]
        PartnerSystems["Системы партнёров<br>[Software System]"]
        InsuranceSystems["Страховые компании (1-10)<br>[Software System]"]
        PaymentSystem["Платёжный сервис<br>[Software System]"]
    end

    subgraph "InsureTech Prod"
        
        subgraph "Веб-приложение"
            WebApp["InsureTech Web<br>[Container: JavaScript, React]"]
        end
        
        subgraph "Сервис управления клиентами"
            ClientInfo["client-info<br>[Container: Kotlin, SpringBoot]<br>GraphQL API"]
            ClientDB[("client-db<br>[Container: PostgreSQL]")]
            ClientInfo -->|"TCP"| ClientDB
        end
        
        subgraph "Основной монолит"
            CoreApp["core-app<br>[Container: Kotlin, SpringBoot]"]
            MainDB[("core-db<br>[Container: PostgreSQL]")]
            CoreApp -->|"TCP"| MainDB
        end
        
        subgraph "Сервис агрегации продуктов"
            ProductAggregator["ins-product-aggregator<br>[Container: Kotlin, SpringBoot]"]
            Outbox1[("Outbox Table<br>[PostgreSQL]")]
            Publisher1["Outbox Publisher<br>[Debezium CDC]"]
            
            ProductAggregator --> Outbox1
            Outbox1 --> Publisher1
        end
        
        subgraph "Сервис взаиморасчётов"
            Settlement["ins-comp-settlement<br>[Container: Kotlin, SpringBoot]"]
            SettlementDB[("settlement-db<br>[Container: PostgreSQL]")]
            Settlement -->|"TCP"| SettlementDB
        end
        
        subgraph "Сервис ОСАГО"
            OsagoAggregator["osago-aggregator<br>[Container: Kotlin, SpringBoot]"]
        end
        
        subgraph "Event Streaming"
            Kafka[("Apache Kafka<br>[Cluster: 3 brokers]")]
            
            ProductUpdates[("product-updates<br>[Topic]")]
            PolicyEvents[("policy-events<br>[Topic]")]
            TariffChanges[("tariff-changes<br>[Topic]")]
        end
        
        subgraph "Schema Registry"
            SchemaRegistry[("Schema Registry<br>[Confluent Schema Registry]")]
        end
        
        subgraph "Consumers"
            CoreConsumer["core-app<br>[Kafka Consumer]"]
            SettlementConsumer["ins-comp-settlement<br>[Kafka Consumer]"]
        end
    end

    %% Связи WebApp
    Client --> WebApp
    WebApp --> CoreApp
    WebApp --> ClientInfo

    %% Связи core-app (синхронные)
    CoreApp --> ClientInfo
    CoreApp --> OsagoAggregator
    CoreApp --> PaymentSystem

    %% Связи aggregator (ВНЕШНИЕ - синхронные)
    ProductAggregator --> InsuranceSystems

    %% Связи aggregator (ВНУТРЕННИЕ - асинхронные через Kafka)
    Publisher1 --> Kafka
    Kafka --> ProductUpdates
    ProductUpdates --> CoreConsumer
    ProductUpdates --> SettlementConsumer
    
    %% Связи core-app (асинхронные через Kafka)
    CoreApp --> PolicyEvents
    PolicyEvents --> SettlementConsumer

    %% Связи settlement (асинхронные через Kafka)
    SettlementConsumer --> Settlement
    Kafka --> TariffChanges
    TariffChanges --> CoreConsumer
    TariffChanges --> SettlementConsumer

    %% Связи со Schema Registry
    ProductUpdates --> SchemaRegistry
    PolicyEvents --> SchemaRegistry
    TariffChanges --> SchemaRegistry
    CoreConsumer --> SchemaRegistry
    SettlementConsumer --> SchemaRegistry

    %% Связи settlement (синхронные - для обратной совместимости)
    Settlement --> InsuranceSystems

    %% Связи osago-aggregator
    OsagoAggregator --> InsuranceSystems

    %% Связи партнёров
    PartnerSystems --> CoreApp

    %% Health Checks
    CoreApp -.->|"Health Check"| ClientInfo
    CoreApp -.->|"Health Check"| ProductAggregator
    CoreApp -.->|"Health Check"| OsagoAggregator
    ProductAggregator -.->|"Health Check"| InsuranceSystems

    classDef event fill:#005c0a,color:#ffffff
    classDef outbox fill:#8f2424,color:#ffffff
    classDef consumer fill:#6b680a,color:#ffffff
    classDef schema fill:#46115c,color:#ffffff
    classDef container fill:#000661,color:#ffffff
    classDef database fill:#572a54,color:#ffffff
    
    class Kafka,ProductUpdates,PolicyEvents,TariffChanges event
    class Outbox1,Publisher1 outbox
    class CoreConsumer,SettlementConsumer consumer
    class SchemaRegistry schema
    class WebApp,ClientInfo,CoreApp,ProductAggregator,Settlement,OsagoAggregator container
    class ClientDB,MainDB,SettlementDB database
```
### Преимущества нового решения
| Проблема | Решение | Преимущество |
|----------|---------|--------------|
| 1 | Синхронная связанность | Асинхронные события через Kafka | Развязка сервисов |
| 2 | Избыточный Polling | Push-модель (события) | Нет лишней нагрузки |
| 3 | Медленные внешние API | Асинхронная обработка | Время не зависит от медленных партнеров |
| 4 | Риск потери данных | Transactional Outbox + Kafka | Гарантированная доставка |
| 5 | Сложность масштабирования | Event-Driven + Kafka Consumers | Горизонтальное масштабирование |
| 6 | Нет гарантий доставки | At-least-once доставка | Минимум 1 раз |
| 7 | Устаревшие данные | Реальное время | Данные актуальны всегда |
| 8 | Каскадные отказы | Асинхронные взаимодействия | Изоляция отказов |
| 9 | Добавление новых страховых | Горизонтальное масштабирование | Линейная масштабируемость |
### Риски внедрения и их компенсирующие меры
| Риск                    | Вероятность | Влияние  | Компенсирующие меры                                         |
|-------------------------|-------------|----------|-------------------------------------------------------------|
| Сложность отладки       | Средняя     | Высокое  | Distributed tracing (Jaeger), структурированное логирование |
| Задержки в Kafka        | Низкая      | Среднее  | Мониторинг lag, увеличение партиций                         |
| Потеря порядка событий  | Низкая      | Высокое  | Использование ключей для партиционирования                  |
| Сложность развертывания | Средняя     | Среднее  | GitOps, CI/CD, canary deployments                           |
| Ошибки в консьюмерах    | Средняя     | Высокое  | Dead Letter Queue, мониторинг, алерты                       |
| Конфликт версий схем    | Низкая      | Высокое  | Schema Registry, backwards compatibility                    |
## Заключение
### Переход на Event-Driven архитектуру с использованием Apache Kafka и паттерна Transactional Outbox позволяет:
* Устранить синхронную связанность между сервисами
* Исключить избыточный опрос (polling)
* Обеспечить гарантированную доставку событий
* Получить данные в реальном времени
* Масштабироваться горизонтально при добавлении новых страховых компаний
* Изолировать отказы и предотвратить каскадные сбои