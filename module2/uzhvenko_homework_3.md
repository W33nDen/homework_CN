# Домашня робота №3 — мережеві протоколи

**Студент:** Денис Ужвенко  
**Середовище:** Linux sandbox, перевірки виконано 7 грудня 2026 року.  
**Примітка про відтворюваність:** нижче наведено тільки адреси та значення, які реально підтверджені командами. Зовнішні запити виконувалися з цього середовища; змінних `HTTP_PROXY`, `HTTPS_PROXY`, `ALL_PROXY` і `NO_PROXY` під час перевірки не було виведено. Якщо в іншій мережі присутній корпоративний TLS-проксі, сертифікат і маршрут можуть відрізнятися — це треба перевірити повторно, а не переносити мої значення механічно.

## 1. Перевірка заголовків через `curl -I`

Команда (сайт не `google.com`):

```bash
curl -I -sS -D - -o /dev/null https://example.org
```

Фактично отримано (скорочено, без зміни значень):

```text
HTTP/2 200
date: Mon, 07 Dec 2026 12:43:19 GMT
content-type: text/html; charset=utf-8
server: cloudflare
last-modified: Fri, 04 Dec 2026 18:02:55 GMT
allow: GET, HEAD
accept-ranges: bytes
age: 5651
cache-control: max-age=14400
cf-cache-status: HIT
cf-ray: a6639d85ec7dd934-AMS
alt-svc: h3=":443"; ma=86400
```

**Висновок.** Сервер відповів статусом **200 OK**. Версія протоколу — **HTTP/2** (це видно в першому рядку `HTTP/2 200`). Заголовок `Location` у цій відповіді відсутній, отже перенаправлення саме в цьому запиті не було. `Allow: GET, HEAD` показує дозволені методи, а `cache-control: max-age=14400` і `cf-cache-status: HIT` вказують, що відповідь могла бути видана з кешу CDN. `curl -I` надсилає HEAD і отримує заголовки без основного тіла.

## 2. Локальний API: POST із фактичним статусом 201

Для незалежного досліду використано власний локальний API, а не JSONPlaceholder. Він слухає тільки `127.0.0.1:8765`, тому не публікує дані в Інтернеті.

### Запуск

Спочатку скопіювати повний код із підрозділу нижче в локальний файл `min_api.py`, потім у першому терміналі виконати:

```bash
python3 min_api.py
```

У другому:

```bash
curl -sS -i http://127.0.0.1:8765/health
curl -sS -i -X POST http://127.0.0.1:8765/items \
  -H 'Content-Type: application/json' \
  --data '{"name":"мережевий тест","value":42}'
curl -sS -i http://127.0.0.1:8765/items/1
```

Фактична перевірка `GET /health`:

```text
HTTP/1.0 200 OK
Server: BaseHTTP/0.6 Python/3.12.3
Content-Type: application/json
Content-Length: 15
{"status":"ok"}
```

Фактична перевірка `POST /items`:

```text
HTTP/1.0 201 Created
Server: BaseHTTP/0.6 Python/3.12.3
Date: Mon, 07 Dec 2026 12:47:56 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 92
Location: /items/1
{"received": {"name": "мережевий тест", "value": 42}, "created": true, "id": 1}
```

Фактична перевірка `GET /items/1` після POST:

```text
HTTP/1.0 200 OK
Server: BaseHTTP/0.6 Python/3.12.3
Date: Mon, 07 Dec 2026 12:47:56 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 92
{"received": {"name": "мережевий тест", "value": 42}, "created": true, "id": 1}
```

Для перевірки унікальності ID другим POST було створено `/items/2`, а наступний GET повернув його збережене представлення:

```text
HTTP/1.0 201 Created
Server: BaseHTTP/0.6 Python/3.12.3
Date: Mon, 07 Dec 2026 12:47:56 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 90
Location: /items/2
{"received": {"name": "другий ресурс", "value": 43}, "created": true, "id": 2}

HTTP/1.0 200 OK
Server: BaseHTTP/0.6 Python/3.12.3
Date: Mon, 07 Dec 2026 12:47:56 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 90
{"received": {"name": "другий ресурс", "value": 43}, "created": true, "id": 2}
```

Отже, ресурс тепер реально зберігається in-memory: `GET /items/1` після створення повертає **200 OK** і те саме представлення, а наступне створення отримує інший ID.

Таким чином, створення ресурсу підтверджено реальною відповіддю **201 Created**, а `Location: /items/1` повідомляє адресу створеного ресурсу. Цей сервер повертає HTTP/1.0, бо так працює стандартний `http.server` Python; це не є вимогою протоколу для API.

### Повний мінімальний сервер (`min_api.py`)

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
import json

items = {}
next_id = 1

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == '/health':
            body = b'{"status":"ok"}'
            self.send_response(200)
            self.send_header('Content-Type', 'application/json')
            self.send_header('Content-Length', str(len(body)))
            self.end_headers()
            self.wfile.write(body)
        elif self.path.startswith('/items/'):
            try:
                item_id = int(self.path.removeprefix('/items/'))
            except ValueError:
                self.send_error(404)
                return
            item = items.get(item_id)
            if item is None:
                self.send_error(404)
                return
            body = json.dumps(item, ensure_ascii=False).encode()
            self.send_response(200)
            self.send_header('Content-Type', 'application/json; charset=utf-8')
            self.send_header('Content-Length', str(len(body)))
            self.end_headers()
            self.wfile.write(body)
        else:
            self.send_error(404)

    def do_POST(self):
        if self.path != '/items':
            self.send_error(404)
            return

        length = int(self.headers.get('Content-Length', '0'))
        raw = self.rfile.read(length)
        try:
            incoming = json.loads(raw)
        except json.JSONDecodeError:
            self.send_error(400, 'invalid JSON')
            return

        global next_id
        item_id = next_id
        next_id += 1
        response = {'received': incoming, 'created': True, 'id': item_id}
        items[item_id] = response
        body = json.dumps(response, ensure_ascii=False).encode()
        self.send_response(201, 'Created')
        self.send_header('Content-Type', 'application/json; charset=utf-8')
        self.send_header('Content-Length', str(len(body)))
        self.send_header('Location', f'/items/{item_id}')
        self.end_headers()
        self.wfile.write(body)

    def log_message(self, fmt, *args):
        print(fmt % args, flush=True)


HTTPServer(('127.0.0.1', 8765), Handler).serve_forever()
```

### GET і POST: різниця та нюанси

- **GET** призначений для отримання представлення ресурсу. Дані запиту зазвичай розміщують у URL: шлях (`/items`) і query-параметри (`/items?limit=10`). Через URL вони потрапляють в історію браузера, журнали та можуть бути передані через `Referer`, тому секрети не можна класти в query string. GET за задумом safe і idempotent: повторення не повинно створювати нові ресурси.
- **POST** призначений для передавання даних на обробку, часто для створення ресурсу. Дані розміщуються в тілі HTTP-повідомлення; формат оголошується `Content-Type: application/json`. Тіло не є шифруванням: від мережевого спостерігача його захищає тільки HTTPS/TLS. POST зазвичай не кешують без явних правил, а повтор може створити дублікати, тому для повторних спроб потрібні idempotency keys або інша серверна логіка.
- Кешування GET визначається заголовками `Cache-Control`, `ETag`, `Last-Modified` та умовними запитами (`If-None-Match`). У тесті `example.org` фактично були `cache-control` і `cf-cache-status: HIT`; це не означає, що будь-який GET завжди кешується.
- Практичні нюанси: сервер повинен перевіряти метод, розмір і тип тіла, коректність JSON, автентифікацію та авторизацію. Клієнту важливо обробляти коди 2xx/3xx/4xx/5xx, тайм-аути та повтори. CORS — це обмеження браузера для cross-origin JavaScript, а не механізм автентифікації.

## 3. TLS через `openssl s_client`

Команда з SNI та перевіркою імені:

```bash
printf '' | openssl s_client \
  -connect example.org:443 \
  -servername example.org \
  -verify_hostname example.org \
  -verify_return_error </dev/null
```

Скорочений фактичний результат:

```text
CONNECTED(00000009)
subject=CN = example.org
issuer=C = US, O = SSL Corporation, CN = Cloudflare TLS Issuing ECC CA 3
Server Temp Key: X25519, 253 bits
Verification: OK
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
Verify return code: 0 (ok)
```

Ланцюжок також показав проміжний `Cloudflare TLS Issuing ECC CA 3` і кореневий `SSL.com TLS ECC Root CA 2022`. Узгоджено **TLS 1.3**, ephemeral key exchange — **X25519**, cipher suite — **TLS_AES_256_GCM_SHA384**. `-servername example.org` — це SNI: клієнт повідомляє серверу, для якого доменного імені потрібен сертифікат. `-verify_hostname` перевіряє відповідність імені, а `-verify_return_error` не дозволяє тихо ігнорувати помилку; результат `Verify return code: 0 (ok)` підтверджує успішну перевірку в цьому середовищі.

Окремий verbose-фрагмент `curl` показав пряме підключення до `example.org (104.20.26.136)`, а не напис `Uses proxy`; змінні проксі також не були наявні. Тому зафіксований сертифікат — сертифікат `example.org`, виданий Cloudflare, а не сертифікат проксі. У корпоративній мережі необхідно перевірити це знову: TLS inspection може підміняти сертифікат власним довіреним CA, і тоді його не можна називати сертифікатом сайту.

## 4. Cookie через `curl -i`

Команда:

```bash
curl -sS -i -L --max-redirs 0 https://github.com/
```

GitHub фактично відповів `HTTP/2 200` і надіслав такі `Set-Cookie` (значення замасковано, атрибути збережено):

```text
set-cookie: _gh_sess=<замасковане_значення>; path=/; HttpOnly; secure; SameSite=Lax
set-cookie: _octo=<замасковане_значення>; expires=Tue, 07 Dec 2027 12:43:23 GMT; domain=.github.com; path=/; secure; SameSite=Lax
set-cookie: logged_in=no; expires=Tue, 07 Dec 2027 12:43:23 GMT; domain=.github.com; path=/; HttpOnly; secure; SameSite=Lax
```

Зверніть увагу: наявність атрибута фіксується тільки там, де його реально побачено. Для `_gh_sess` і `logged_in` виявлено `HttpOnly`, `Secure`, `SameSite=Lax`; для `_octo` — `Secure`, `SameSite=Lax`, але **HttpOnly у відповіді не було**, тому я його не приписую. Значення сесійних cookie навмисно не публікую.

- **HttpOnly** забороняє JavaScript читати cookie через `document.cookie`, тому зменшує ризик викрадення через XSS. Він не усуває сам XSS, не захищає від CSRF і не заважає браузеру автоматично надсилати cookie.
- **Secure** дозволяє надсилати cookie тільки через HTTPS. Це захищає від передачі через звичайний HTTP, але не від XSS у вже захищеній сторінці та не замінює TLS.
- **SameSite=Lax** обмежує відправлення cookie у cross-site контекстах і зменшує CSRF-ризик, але має правила для навігацій верхнього рівня та не є повною заміною CSRF-токенів. Для чутливих операцій сервер має додатково перевіряти CSRF-токен, Origin/Referer і права доступу.

## 5. Вибір транспорту для біржових графіків і мікросервісів

### Оновлення графіків у браузері

Для потоку котирувань, де браузер довго отримує багато малих оновлень із малою затримкою, обираю **WebSocket поверх TLS (`wss://`)**. Після HTTP Upgrade встановлюється двонапрямлений канал: сервер може push-ити ticks без polling-запиту на кожну зміну, а клієнт — підписуватися на символи або змінювати налаштування. Це зменшує накладні витрати порівняно з частим HTTP polling.

Порівняння:

- HTTP polling простіший і добре проходить проксі, але створює затримку та зайві запити.
- Server-Sent Events (SSE) простіший для одностороннього server-to-browser потоку і працює поверх HTTP, але для команд клієнта потрібен окремий HTTP API; двонапрямність WebSocket зручніша для підписок.
- WebTransport/HTTP/3 може бути цікавим для сучасних середовищ, але підтримка, балансувальники й операційна зрілість не всюди достатні.

Застереження: WebSocket сам по собі не гарантує доставку, правильний порядок бізнес-подій або відсутність дублікатів після reconnect. Потрібні `wss`, перевірка Origin, автентифікація під час handshake, авторизація кожної підписки, обмеження розміру повідомлення, heartbeat/ping, backoff-повторне підключення, sequence number і replay через REST/HTTP або журнал подій після розриву. Сервер має контролювати rate limits і не довіряти символу/рахунку, який надіслав клієнт.

### Зв’язок між мікросервісами

Для внутрішнього request/response зв’язку між довіреними сервісами обираю **gRPC поверх HTTP/2 з Protobuf**. Схема є контрактом, повідомлення компактні та швидко серіалізуються, доступні типізовані клієнти, deadlines, metadata і streaming. Це добре для високої частоти викликів між сервісами, але не означає автоматичну надійність.

Порівняння:

- REST/JSON через HTTP простіший для зовнішніх клієнтів, браузерів, дебагу та публічних API, але має більший текстовий overhead і слабший контракт без OpenAPI/генерації.
- Асинхронний брокер (Kafka/RabbitMQ/NATS) кращий для подій, буферизації, fan-out і від’єднання producer/consumer; він складніший, додає eventual consistency і потребує дедуплікації.
- GraphQL зручний для клієнтських вибірок, але не є автоматично кращим транспортом для внутрішніх потоків ticks.

Для gRPC потрібні TLS/mTLS, перевірка ідентичності сервісів, ACL/RBAC, deadlines, cancellation, ліміти повідомлень, health checks, load balancing, circuit breaker, метрики та трасування. Повторювати не можна бездумно: retry допустимий лише для ідемпотентних операцій і з exponential backoff та jitter. Для фінансових подій слід мати ідемпотентні ключі, кореляційні ID, чітку семантику доставки (at-least-once часто реалістичніше за exactly-once) і узгоджену стратегію відновлення.

**Підсумковий вибір:** `wss` WebSocket для живої двонапрямленої сесії браузера з біржовими оновленнями; gRPC/mTLS для типізованих внутрішніх викликів мікросервісів; REST/JSON і брокер подій — як альтернативи там, де важливі публічна сумісність або асинхронне роз’єднання.

## Підсумок і межі досліду

Усі п’ять частин виконано: `example.org` підтвердив HTTP/2 200 без `Location`, локальний API повернув реальний POST 201, TLS для `example.org` пройшов верифікацію з TLS 1.3 та `TLS_AES_256_GCM_SHA384`, GitHub надіслав перевірені cookie-атрибути, а вибір WebSocket/gRPC обґрунтовано разом із застереженнями. Тести не доводять поведінку кожної мережі чи кожного CDN: дата, DNS, балансувальник і проксі можуть змінити результат. Повторення слід виконувати командами вище та зберігати новий фактичний вивід.
