# Интернет магазин с использованием бесплатного Platzi Fake Store API

Официальный сайт [Platzi Fake Store API](https://fakeapi.platzi.com/).

## Авторизация пользователя только такая, чтобы получить токен (новые правила API 2025г):

| Email              | Пароль       |
|--------------------|--------------|
| `john@mail.com`    | `changeme`   |
| `maria@mail.com`   | `12345`      |
| `nicolas@mail.com` | `12345`      |

---

# Platzi Fake Store API — диагностика недоступности

**Дата проверки:** 1 декабря 2026 года  
**Репозиторий:** [anarkilimitz/platzi-store](https://github.com/anarkilimitz/platzi-store)  
**Проверяемый API:** `https://api.escuelajs.co/api/v1`

## Краткий итог

На момент проверки приложение успешно запускалось локально, однако браузер и `curl` не могли разрешить DNS-имя `api.escuelajs.co`.

DNS-имя возвращало CNAME на:

```text
dimensional-hollows-0twwiiv40jkoiumda5dlz5e3.herokudns.com
```

При проверке целевого имени через Google Public DNS и Cloudflare DNS не были получены ни A-, ни AAAA-записи. В ответах присутствовала SOA-запись зоны `herokudns.com`.

Это указывает на проблему разрешения DNS-цепочки для используемого API-домена на момент тестирования. По собранным данным нельзя достоверно установить, вызвана ли она ошибочной/устаревшей DNS-привязкой на стороне API/Heroku или другой инфраструктурной причиной. Проверки не доказывают государственную или провайдерскую блокировку.

**Код приложения не изменялся.** Не найдено оснований менять URL API, Redux, Axios или компоненты до подтверждения рабочего адреса сервиса.

## 1. Проверка проекта

В репозитории были просмотрены следующие участки:

### Базовый URL

Файл: `src/utils/constants.js`

```js
export const BASE_URL = 'https://api.escuelajs.co/api/v1';
```

### Загрузка категорий

Файл: `src/features/categories/categoriesSlice.js`

Запрос выполняется на:

```text
GET https://api.escuelajs.co/api/v1/categories
```

### Загрузка товаров

Файл: `src/features/products/productsSlice.js`

Запрос выполняется на:

```text
GET https://api.escuelajs.co/api/v1/products
```

### RTK Query

Файл: `src/features/api/apiSlice.js`

В API slice используются маршруты:

- `GET /products/:id`
- `GET /products` с параметрами, формируемыми через `buildUrl`

### Инициализация

Файл: `src/components/App/App.js`

При монтировании приложения отправляются запросы загрузки категорий и товаров.

### Вывод по коду

Используемый базовый URL и проверенные маршруты соответствуют опубликованному контракту Platzi Fake Store API. Ошибка `net::ERR_NAME_NOT_RESOLVED` возникает на этапе DNS-разрешения имени, до HTTP-обмена с API. Поэтому она сама по себе не указывает на ошибку Redux, Axios, CORS, авторизации или конкретного endpoint.

## 2. Локальный запуск

Команда:

```powershell
npm start
```

Результат:

```text
Compiled successfully!

Local: http://localhost:3000
On Your Network: http://10.6.7.1:3000
webpack compiled successfully
```

**Вывод:** React-приложение компилируется и запускается локально. Успешная компиляция не подтверждает доступность внешнего API.

## 3. Ошибки в браузере

На опубликованном приложении наблюдались ошибки:

```text
GET https://api.escuelajs.co/api/v1/categories
net::ERR_NAME_NOT_RESOLVED

GET https://api.escuelajs.co/api/v1/products
net::ERR_NAME_NOT_RESOLVED

GET https://api.escuelajs.co/api/v1/products?title=
net::ERR_NAME_NOT_RESOLVED
```

`ERR_NAME_NOT_RESOLVED` означает, что браузер не смог разрешить доменное имя в сетевой адрес. Запрос не дошёл до этапа получения HTTP-ответа от endpoint.

Параметр `title=` в поисковом запросе не объясняет эту ошибку: имя хоста не разрешается независимо от query string.

## 4. DNS-проверки

Проверки выполнялись в Windows PowerShell. Пользователь сообщил, что сравнивал работу с VPN и без VPN; проблема воспроизводилась в обоих режимах. DNS-over-HTTPS проверки ниже были отдельно выполнены с включённым VPN.

### 4.1. Системный DNS и публичные резолверы

Команды:

```powershell
Resolve-DnsName api.escuelajs.co
Resolve-DnsName api.escuelajs.co -Server 1.1.1.1
Resolve-DnsName api.escuelajs.co -Server 8.8.8.8
```

Во всех трёх ответах возвращался CNAME:

```text
api.escuelajs.co
  CNAME dimensional-hollows-0twwiiv40jkoiumda5dlz5e3.herokudns.com
```

Конечный IP-адрес в выводе не отображался.

### 4.2. A- и AAAA-записи API-домена

Команды:

```powershell
Resolve-DnsName api.escuelajs.co -Type A
Resolve-DnsName api.escuelajs.co -Type AAAA
```

Результат: CNAME на Heroku DNS target; IP-адреса в выводе отсутствовали.

### 4.3. Проверка Heroku DNS target через публичные DNS

Команды:

```powershell
Resolve-DnsName dimensional-hollows-0twwiiv40jkoiumda5dlz5e3.herokudns.com -Type A -Server 1.1.1.1
Resolve-DnsName dimensional-hollows-0twwiiv40jkoiumda5dlz5e3.herokudns.com -Type A -Server 8.8.8.8
```

Вместо A-записи в ответе отображалась SOA-запись зоны `herokudns.com`.

### 4.4. Проверка через Google Public DNS over HTTPS

Команда для исходного домена:

```powershell
curl.exe "https://dns.google/resolve?name=api.escuelajs.co&type=A"
```

Существенная часть ответа:

```json
{
  "Status": 0,
  "Answer": [
    {
      "name": "api.escuelajs.co.",
      "type": 5,
      "data": "dimensional-hollows-0twwiiv40jkoiumda5dlz5e3.herokudns.com."
    }
  ],
  "Authority": [
    {
      "name": "herokudns.com.",
      "type": 6
    }
  ]
}
```

В ответе присутствует CNAME (тип 5), но нет A-записи с IP-адресом.

### 4.5. Проверка через Cloudflare DNS over HTTPS

Команда:

```powershell
curl.exe "https://cloudflare-dns.com/dns-query?name=api.escuelajs.co&type=A" -H "accept: application/dns-json"
```

Результат аналогичный: CNAME на `dimensional-hollows-0twwiiv40jkoiumda5dlz5e3.herokudns.com`, без A-записи в ответе.

### 4.6. Проверка конечного имени Heroku

A-запись через Google DNS:

```powershell
curl.exe "https://dns.google/resolve?name=dimensional-hollows-0twwiiv40jkoiumda5dlz5e3.herokudns.com&type=A"
```

A-запись через Cloudflare DNS:

```powershell
curl.exe "https://cloudflare-dns.com/dns-query?name=dimensional-hollows-0twwiiv40jkoiumda5dlz5e3.herokudns.com&type=A" -H "accept: application/dns-json"
```

Оба ответа имели `Status: 0`, не содержали `Answer` с IP-адресом и возвращали SOA-запись зоны `herokudns.com`.

### 4.7. Проверка AAAA-записи конечного имени Heroku

Команда:

```powershell
curl.exe "https://dns.google/resolve?name=dimensional-hollows-0twwiiv40jkoiumda5dlz5e3.herokudns.com&type=AAAA"
```

Результат: `Status: 0`, без `Answer` с IPv6-адресом; присутствует SOA-запись зоны `herokudns.com`. Проверка была повторена, результат не изменился.

### 4.8. Прямой HTTPS-запрос

Команда:

```powershell
curl.exe -4 -v --connect-timeout 10 "https://api.escuelajs.co/api/v1/products"
```

Результат:

```text
Could not resolve host: api.escuelajs.co
curl: (6) Could not resolve host: api.escuelajs.co
```

HTTPS-соединение не было установлено, поскольку имя хоста не удалось разрешить.

## 5. Сверка с документацией

Проверенные материалы:

- [Официальная документация Platzi Fake Store API](https://fakeapi.platzi.com/)
- [Swagger UI API](https://api.escuelajs.co/docs)
- [Каталог API — Categories](https://apis.io/apis/platzi-fake-store-api/platzi-fake-store-api-categories-api/)
- [Каталог API — Products](https://apis.io/apis/platzi-fake-store-api/platzi-fake-store-api-products-api/)

В опубликованной спецификации используются базовый URL `https://api.escuelajs.co/api/v1`, маршруты товаров и категорий. Для списка товаров описаны, в частности, параметры `offset`, `limit`, `title`, `price`, `price_min`, `price_max` и `categoryId`.

Каталог APIs.io является сторонним агрегатором спецификаций, а не оператором API. Его сведения полезны для сверки контракта, но не гарантируют фактическую доступность сервера.

В ходе поиска также были найдены сторонние публикации и тесты, в которых API успешно использовался в 2026 году, а также более старые сообщения разработчиков о проблемах с API/SSL. Эти материалы показывают, что сервис использовался другими разработчиками, но не позволяют установить текущий статус API или причину конкретного DNS-сбоя.

## 6. Итоговый диагноз и ограничения вывода

### Подтверждено проверками

1. React-приложение успешно компилируется и запускается локально.
2. Базовый URL в проекте совпадает с опубликованным URL API.
3. Браузер и `curl` сообщали об ошибке DNS-разрешения.
4. `api.escuelajs.co` возвращал CNAME на Heroku DNS target.
5. Google Public DNS и Cloudflare DNS не вернули A-запись для конечного Heroku target.
6. Проверка AAAA-записи конечного target также не вернула IPv6-адрес.
7. Пользователь сообщил, что проблема воспроизводилась с VPN и без VPN.

### Наиболее вероятное объяснение

На момент проверки DNS-цепочка от `api.escuelajs.co` не приводила к IP-адресу. Это указывает на проблему DNS-резолвинга или DNS-привязки используемого API-домена/его Heroku target.

### Что не доказано

- Не доказано, что API окончательно закрыт.
- Не доказано, что причина — блокировка в РФ.
- Не доказано, что проблема обязательно находится именно на стороне Heroku: для окончательного вывода нужны данные владельца сервиса или проверка авторитетных DNS-серверов/актуальной конфигурации.
- Отсутствие A/AAAA в проверенных ответах не исключает другие варианты конфигурации или временный сбой.

## 7. Решение для проекта

На момент диагностики изменения кода не вносились.

Оставить текущий URL без изменений до подтверждения альтернативного официального адреса:

```js
export const BASE_URL = 'https://api.escuelajs.co/api/v1';
```

Не переписывать Redux/Axios и не менять endpoint только из-за `ERR_NAME_NOT_RESOLVED`: ошибка возникает до HTTP-запроса.

Если сервис не восстановится, дальнейшие варианты:

1. Проверить восстановление DNS и доступность API позднее.
2. Найти подтверждённый рабочий endpoint у владельца Platzi Fake Store API.
3. При необходимости выбрать альтернативный Fake Store API и отдельно адаптировать модели/ответы товаров, категорий, фильтров и авторизации.

---

**Статус:** диагностика выполнена; причина на уровне DNS-цепочки локализована, первопричина и владелец неисправной конфигурации не установлены. Код приложения не изменён.
