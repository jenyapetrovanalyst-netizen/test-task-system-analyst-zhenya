# Задача 2 — REST API экрана «Выберите магазин»

UI-референс: [../assets/partner-stores-mockup.jpg](../assets/partner-stores-mockup.jpg)

Экран отображает список магазинов-партнёров с ближайшим слотом доставки или временем экспресс-доставки. Клик по плашке — переход на **внешний ресурс** партнёра (WebView или системный браузер).

---
## Контекст вызова

Запрос выполняется при **открытии экрана** «Выберите магазин» — после того как пользователь указал или выбрал адрес доставки (строка адреса в верхней части макета).

---

## HTTP-запрос

```http
GET /api/v1/partner-stores?addressId=addr_7f3a2b1c&locale=ru-RU HTTP/1.1
Host: api.petrushka-zelenaya.ru
Accept: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
X-App-Platform: ios
X-App-Version: 2.4.0
```

### Альтернатива без сохранённого адреса (геолокация)

```http
GET /api/v1/partner-stores?lat=55.751244&lon=37.618423&locale=ru-RU HTTP/1.1
Host: api.petrushka-zelenaya.ru
Accept: application/json
Authorization: Bearer <token>
X-App-Platform: ios
X-App-Version: 2.4.0
```

---

## Параметры

| Параметр | Где | Обяз. | Описание |
|----------|-----|-------|----------|
| `addressId` | query | * | ID сохранённого адреса пользователя. Взаимоисключающе с `lat`/`lon` |
| `lat` | query | * | Широта, если адрес не сохранён |
| `lon` | query | * | Долгота |
| `locale` | query | нет | Локаль UI, по умолчанию `ru-RU` |
| `Authorization` | header | да* | Bearer JWT. *Для гостя — optional, если API допускает |
| `X-App-Platform` | header | нет | `ios` / `android` — для аналитики и A/B |
| `X-App-Version` | header | нет | Версия приложения |

**Правило:** обязателен либо `addressId`, либо пара `lat` + `lon`.

---

## Успешный ответ

**HTTP 200 OK**  
**Content-Type:** `application/json`

Пример тела — [api-response.example.json](./api-response.example.json)

---

## Маппинг полей → UI (макет)

| Поле JSON | Элемент на экране |
|-----------|-------------------|
| `data[].name` | Название магазина (METRO, Ашан, …) |
| `data[].logoUrl` | Иконка справа |
| `data[].deliveryInfo.text` | Строка под названием («Ближайшая доставка…» / «Быстрая доставка…») |
| `data[].deliveryInfo.highlightedPart` | Выделенная часть (синим на макете: «от 20 до 60 минут») |
| `data[].externalUrl` | URL при тапе на плашку |
| `deliveryAddress` | Строка адреса в шапке экрана |

---

## Коды ответов

| HTTP | Когда | Тело (пример) |
|------|-------|---------------|
| 200 | Список получен (может быть пустым) | `{ "data": [], ... }` |
| 400 | Нет ни `addressId`, ни `lat`/`lon` | `{ "error": "INVALID_PARAMS", "message": "addressId or lat/lon required" }` |
| 401 | Требуется авторизация, токен невалиден | `{ "error": "UNAUTHORIZED" }` |
| 404 | `addressId` не найден | `{ "error": "ADDRESS_NOT_FOUND" }` |
| 503 | Сервис партнёров недоступен | `{ "error": "PARTNER_SERVICE_UNAVAILABLE" }` |

---

## Поведение клиента при клике

1. Пользователь нажимает на карточку магазина `storeId`.
2. Клиент открывает `externalUrl` из ответа:
   - предпочтительно **in-app WebView** с возможностью вернуться назад;
   - или системный браузер / deep link партнёра, если URL с custom scheme.
3. Опционально: отправка аналитики `partner_store_selected` с `storeId`.

---

## Допущения

- Список партнёров **ранжирован** по близости/доступности слотов для переданного адреса (порядок как на макете).
- Логотипы отдаются CDN-URL; клиент кеширует по `logoUrl`.
- Время слотов рассчитывается на бэкенде с учётом TZ адреса.

---

## Пример curl

```bash
curl -s -X GET \
  'https://api.petrushka-zelenaya.ru/api/v1/partner-stores?addressId=addr_7f3a2b1c&locale=ru-RU' \
  -H 'Accept: application/json' \
  -H 'Authorization: Bearer <token>' \
  -H 'X-App-Platform: ios' \
  -H 'X-App-Version: 2.4.0'
```
