# Анализ REST API и проектирование GraphQL схемы

## Анализ существующего REST API

| Эндпоинт | Метод | Возвращает |
|----------|-------|------------|
| `GET /clients/{id}` | GET | Объект Client |
| `GET /clients/{id}/documents` | GET | Массив Document |
| `GET /clients/{id}/relatives` | GET | Массив Relative |

**Проблемы REST подхода:**
- Для получения полной информации о клиенте требуется 3 отдельных запроса
- Каждый запрос добавляет RPS и задержку
- Клиент получает лишние данные или делает несколько запросов

## GraphQL решение

### Query root

| Query | Описание | Эквивалент REST |
|-------|----------|-----------------|
| `client(id)` | Получение клиента с произвольным набором полей | `GET /clients/{id}` |
| `clientDocuments(id)` | Получение только документов | `GET /clients/{id}/documents` |
| `clientRelatives(id)` | Получение только родственников | `GET /clients/{id}/relatives` |

### Преимущества GraphQL

1. **Один запрос вместо нескольких:**
   ```graphql
   {
     client(id: "123") {
       id
       name
       age
       documents { type number }
       relatives { name relationType }
     }
   }