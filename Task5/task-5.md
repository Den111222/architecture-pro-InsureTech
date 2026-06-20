# Проектирование GraphQL API
## Анализ существующего REST API (Swagger)
### Существующие REST эндпоинты
| Метод | Путь | Описание | Возвращаемые данные |
|-------|------|----------|---------------------|
| GET | /clients/{id} | Получить информацию о клиенте | id, name, age |
| GET | /clients/{id}/documents | Список документов клиента | id, type, number, issueDate, expiryDate |
| GET | /clients/{id}/relatives | Информация о родственниках клиента | id, relationType, name, age |
### Проблемы текущего REST API
```mermaid
graph TB
    subgraph "Проблемы REST API"
        P1["1. Множество запросов<br>Для получения полной информации<br>нужно 3 отдельных запроса"]
        P2["2. Избыточные данные<br>Возвращаются все поля,<br>даже если не нужны"]
        P3["3. Высокий RPS<br>Нагрузка на сервис client-info<br>растет кратно"]
        P4["4. Сложность расширения<br>При добавлении новых полей<br>нужно создавать новые эндпоинты"]
    end
    
    classDef problem fill:#cc0800,color:#fff
    class P1,P2,P3,P4 problem
```
### Пример текущего взаимодействия (REST)
```mermaid
sequenceDiagram
    participant Client as Клиент
    participant CI as client-info
    
    Client->>CI: GET /clients/123
    CI-->>Client: {id, name, age}
    
    Client->>CI: GET /clients/123/documents
    CI-->>Client: [{documents}]
    
    Client->>CI: GET /clients/123/relatives
    CI-->>Client: [{relatives}]
    
    Note over Client,CI: 3 запроса для получения<br>всей информации
```
## Решение: GraphQL API
### Преимущества GraphQL
| Проблема REST | Решение GraphQL |
|---------------|-----------------|
| 3 запроса для получения всех данных | 1 запрос с нужными полями |
| Все поля возвращаются всегда | Клиент запрашивает только нужные поля |
| Высокий RPS (3 запроса вместо 1) | Снижение RPS в 3 раза |
| Сложность расширения API | Добавление полей без создания новых эндпоинтов |
### Схема GraphQL
* Корневой тип Query
```graphql
type Query {
    # Получить клиента по ID с возможностью выбора только нужных полей
    client(id: ID!): Client
}
```
* Тип Клиент
```graphql
type Client {
    id: ID!
    name: String!
    age: Int!
    # Связь с документами — подгружаются только по запросу
    documents: [Document!]!
    # Связь с родственниками — подгружаются только по запросу
    relatives: [Relative!]!
}
```
* Тип Документ
```graphql
type Document {
    id: ID!
    type: String!
    number: String!
    issueDate: String!
    expiryDate: String!
}
```
* Тип Родственник
```graphql
type Relative {
    id: ID!
    relationType: String!  # например: "Супруг", "Ребенок", "Родитель"
    name: String!
    age: Int!
}
```
### Сравнение REST vs GraphQL
| Аспект | REST API | GraphQL API |
|--------|----------|-------------|
| Количество запросов | 3 запроса | 1 запрос |
| Объем данных | Все поля всегда | Только запрошенные поля |
| RPS | Высокий | В 3 раза ниже |
| Гибкость | Низкая (фиксированные эндпоинты) | Высокая (клиент выбирает поля) |
| Расширение | Новый эндпоинт для каждого случая | Добавление полей в схему |
| Документация | Swagger | GraphQL Introspection |
| Валидация | Server-side | Server-side (на основе схемы) |
| Кэширование | HTTP кэш | Требуется дополнительная настройка |
### Примеры GraphQL запросов
* Пример 1: Получить только имя и возраст клиента
```graphql
query {
  client(id: "123") {
    name
    age
  }
}
```
* * Ответ:
```json
{
  "data": {
    "client": {
      "name": "Иванов Иван Иванович",
      "age": 35
    }
  }
}
```
* Пример 2: Получить клиента с документами (без родственников)
```graphql
query {
  client(id: "123") {
    name
    age
    documents {
      type
      number
      issueDate
      expiryDate
    }
  }
}
```
* * Ответ:
```json
{
  "data": {
    "client": {
      "name": "Иванов Иван Иванович",
      "age": 35,
      "documents": [
        {
          "type": "Паспорт",
          "number": "1234 567890",
          "issueDate": "2015-01-01",
          "expiryDate": "2025-01-01"
        }
      ]
    }
  }
}
```
* Пример 3: Получить клиента с документами и родственниками (все данные)
```graphql
query {
  client(id: "123") {
    name
    age
    documents {
      type
      number
    }
    relatives {
      relationType
      name
      age
    }
  }
}
```
* * Ответ:
```json
{
  "data": {
    "client": {
      "name": "Иванов Иван Иванович",
      "age": 35,
      "documents": [
        {
          "type": "Паспорт",
          "number": "1234 567890"
        }
      ],
      "relatives": [
        {
          "relationType": "Супруг",
          "name": "Иванова Мария Петровна",
          "age": 33
        }
      ]
    }
  }
}
```
* Пример 4: Получить только документы (без данных клиента)
```graphql
query {
  client(id: "123") {
    documents {
      type
      number
      issueDate
    }
  }
}
```
* * Ответ:
```json
{
  "data": {
    "client": {
      "documents": [
        {
          "type": "Паспорт",
          "number": "1234 567890",
          "issueDate": "2015-01-01"
        }
      ]
    }
  }
}
```
* Пример 5: Получить только родственников (с именами)
```graphql
query {
  client(id: "123") {
    relatives {
      relationType
      name
    }
  }
}
```
* * Ответ:
```json
{
  "data": {
    "client": {
      "relatives": [
        {
          "relationType": "Супруг",
          "name": "Иванова Мария Петровна"
        },
        {
          "relationType": "Ребенок",
          "name": "Иванов Петр Иванович"
        }
      ]
    }
  }
}
```
## Снижение нагрузки при переходе на GraphQL
| Метрика | До (REST) | После (GraphQL) | Улучшение |
|---------|-----------|-----------------|-----------|
| Количество запросов | 3 на клиента | 1 на клиента | -66% |
| RPS на client-info | Высокий | В 3 раза ниже | -66% |
| Передаваемые данные | Все поля | Только нужные | -30-70% |
| Сложность API | 3 эндпоинта | 1 эндпоинт | -66% |
## Файл схемы GraphQL - [schema.graphql](schema.graphql)
