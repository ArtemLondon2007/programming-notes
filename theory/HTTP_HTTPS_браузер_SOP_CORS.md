# **📄 HTTP_HTTPS_браузер_SOP_CORS.md**

```markdown
# HTTP/HTTPS, Браузер, SOP, CORS (ДЗ Касилов)

## Оглавление
1. [Полная цепочка загрузки страницы](#полная-цепочка-загрузки-страницы)
2. [DNS-разрешение](#dns-разрешение)
3. [TCP и TLS handshake](#tcp-и-tls-handshake)
4. [HTTP/HTTPS протоколы](#httphttps-протоколы)
5. [HTTP-методы и статусы](#http-методы-и-статусы)
6. [HTTP/2 и HTTP/3](#http2-и-http3)
7. [Same-Origin Policy (SOP)](#same-origin-policy-sop)
8. [CORS механизм](#cors-механизм)
9. [Critical Rendering Path](#critical-rendering-path)
10. [Архитектура браузера](#архитектура-браузера)

## Полная цепочка загрузки страницы
```
1. URL → DNS lookup (20-50ms)
2. TCP 3-way handshake  
3. TLS handshake (HTTPS)
4. HTTP request → response
5. HTML parsing → DOM
6. CSS parsing → CSSOM
7. Render Tree → Layout → Paint → Composite
8. JS execution + Event Loop
9. Interactive page ✅
```

## DNS-разрешение
**Префиксы кэша → Рекурсивный резолвер → Root → TLD → A/AAAA запись**

```
1. Browser cache
2. OS cache  
3. Router cache
4. 8.8.8.8 (Google DNS) → Root → .com → example.com IP
```

**Оптимизация:**
```html
<link rel="dns-prefetch" href="//api.example.com">
```

**HSTS** — принудительный HTTPS:
```
http://site.com → https://site.com (автоматически)
```

## TCP и TLS handshake

### TCP 3-way handshake
```
1. Client → SYN
2. Server → SYN+ACK  
3. Client → ACK
↓
TCP connection established
```

### TLS 1.3 (HTTPS)
```
1. ClientHello (алгоритмы)
2. ServerHello + сертификат
3. Проверка цепочки CA + домен
4. Симметричный ключ шифрования
↓
Зашифрованный канал ✅
```

## HTTP/HTTPS протоколы

| Протокол | Порт | Шифрование | Безопасность |
|----------|------|------------|--------------|
| **HTTP** | 80 | ❌ Нет | Перехват данных |
| **HTTPS** | 443 | ✅ TLS | Конфиденциальность |

**Структура HTTP-запроса:**
```
GET /users HTTP/1.1
Host: api.example.com
User-Agent: Chrome/120
Accept: application/json
Authorization: Bearer token
```

**Структура HTTP-ответа:**
```
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: max-age=3600
Set-Cookie: session=abc123
```

## HTTP-методы и статусы

### Методы
| Метод | Назначение | Идемпотентный | Безопасный |
|-------|------------|---------------|------------|
| **GET** | Получить данные | ✅ | ✅ |
| **POST** | Создать ресурс | ❌ | ❌ |
| **PUT** | Полное обновление | ✅ | ❌ |
| **PATCH** | Частичное обновление | ❌ | ❌ |
| **DELETE** | Удалить | ✅ | ❌ |
| **OPTIONS** | CORS preflight | ✅ | ✅ |
| **HEAD** | Только заголовки | ✅ | ✅ |

### Статусы
```
2xx Успех: 200 OK, 201 Created
3xx Редирект: 301, 302, 304 Not Modified  
4xx Клиент: 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found
5xx Сервер: 500 Internal, 502 Bad Gateway, 503 Service Unavailable
```

## HTTP/2 и HTTP/3

### HTTP/2
```
✅ Multiplexing (много stream в 1 TCP)
✅ Бинарный протокол
✅ Header compression (HPACK)
✅ Server Push
❌ Head-of-Line blocking (TCP)
```

### HTTP/3 (QUIC)
```
✅ UDP вместо TCP
✅ 0-RTT handshake
✅ Независимые потоки
✅ Быстрее восстановление пакетов
```

## Same-Origin Policy (SOP)
**Origin = scheme + host + port**

```
https://example.com:443  ← Один origin
https://example.com      ← ДРУГОЙ (порт 80)
http://example.com       ← ДРУГОЙ (scheme)
https://api.example.com  ← ДРУГОЙ (host)
```

**SOP блокирует:**
- Чтение DOM другого origin
- Cookies / localStorage
- fetch() / XHR ответы

## CORS механизм
**Cross-Origin Resource Sharing** — сервер разрешает кросс-доменный доступ.

### Простой запрос
```
GET /api/data
Origin: https://frontend.com
```
```
Access-Control-Allow-Origin: https://frontend.com  ✅
```

### Preflight (сложный запрос)
```
OPTIONS /api/data
Origin: https://frontend.com
Access-Control-Request-Method: PUT
Access-Control-Request-Headers: Authorization
```
```
Access-Control-Allow-Origin: https://frontend.com
Access-Control-Allow-Methods: GET,PUT,POST
Access-Control-Allow-Headers: Authorization
```

## Critical Rendering Path
```
1. HTML → DOM
2. CSS → CSSOM  
3. DOM + CSSOM → Render Tree
4. Layout (Reflow) — размеры/позиции
5. Paint — пиксели (текст, цвет, тени)
6. Composite — слои GPU
```

**Блокировка парсера:**
```html
<!-- ❌ БЛОКИРУЕТ HTML парсинг -->
<script src="app.js"></script>

<!-- ✅ -->
<script async src="app.js"></script>
<script defer src="app.js"></script>
```

## Архитектура браузера
```
Browser Process    Renderer Process (по 1 на вкладку)
    │                   │
├─ UI Thread       ├─ Main Thread (JS + UI)
├─ Network Thread  ├─ Compositor Thread  
└─ GPU Process     └─ Raster Thread
```

**Site Isolation:** Каждый сайт = отдельный процесс ✅

## Практические примеры

### CORS сервер (Node.js)
```javascript
app.use((req, res, next) => {
  res.header('Access-Control-Allow-Origin', 'https://localhost:3000');
  res.header('Access-Control-Allow-Methods', 'GET,PUT,POST,DELETE');
  res.header('Access-Control-Allow-Headers', 'Content-Type,Authorization');
  next();
});
```

### Preflight обработка
```javascript
app.options('/api/*', (req, res) => {
  res.sendStatus(200);
});
```

### Проверка origin в браузере
```
F12 → Network → Запрос → Response Headers
→ Access-Control-Allow-Origin
```

## Метрики производительности (Web Vitals)
| Метрика | Цель | Что измеряет |
|---------|------|--------------|
| **LCP** | <2.5s | Largest Contentful Paint |
| **FID** | <100ms | First Input Delay |
| **CLS** | <0.1 | Cumulative Layout Shift |
| **FCP** | <1.8s | First Contentful Paint |

---
