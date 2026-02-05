# Промпт для настройки Django-проекта на работу в сети Tor (.onion)

Мне нужна полная и безопасная конфигурация для запуска моего Django e-commerce проекта в сети Tor (.onion). Пожалуйста, предоставь детальные инструкции и готовые конфигурационные файлы.

---

## ⚠️ КРИТИЧЕСКИЕ МОМЕНТЫ (избежать типичных ошибок)

### 1. Права доступа Tor (Permission denied)

**Проблема**: Tor требует, чтобы директория hidden_service принадлежала пользователю `tor` с правами 700.

**Решение**: Создать кастомный Dockerfile для Tor:

```dockerfile
# tor/Dockerfile
FROM alpine:3.19

RUN apk add --no-cache tor

RUN mkdir -p /var/lib/tor/hidden_service && \
    chown -R tor:tor /var/lib/tor && \
    chmod 700 /var/lib/tor/hidden_service

USER tor

ENTRYPOINT ["tor", "-f", "/etc/tor/torrc"]
```

❌ НЕ использовать `dperson/torproxy` или `goldy/tor-hidden-service` — у них проблемы с правами.

### 2. Сетевая изоляция (Bootstrapped 0%)

**Проблема**: Если сеть Docker полностью `internal: true`, Tor не сможет подключиться к реле-серверам.

**Решение**: Две сети — внутренняя для сервисов, внешняя для Tor:

```yaml
networks:
  # Изолированная сеть для Django, DB, Redis, Nginx
  internal_network:
    driver: bridge
    internal: true
  
  # Сеть для Tor (нужен выход в интернет)
  tor_network:
    driver: bridge

services:
  tor:
    networks:
      - internal_network  # Для связи с nginx
      - tor_network       # Для выхода в Tor сеть
  
  web:
    networks:
      - internal_network  # Только внутренняя!
  
  nginx:
    networks:
      - internal_network
```

### 3. Минимальный torrc

```conf
# tor/torrc
DataDirectory /var/lib/tor
HiddenServiceDir /var/lib/tor/hidden_service/
HiddenServicePort 80 nginx:80
SocksPort 0
Log notice stdout
SafeLogging 1
HiddenServiceVersion 3
```

❌ НЕ добавлять `User tor` — это делает Dockerfile.
❌ НЕ добавлять `RunAsDaemon` — контейнер должен работать в foreground.

---

## Что мне нужно получить

### 1. Конфигурация Tor Hidden Service

- **Кастомный Dockerfile** в директории `tor/` (см. выше)
- Настройка torrc для генерации .onion адреса
- Проброс трафика на Nginx: `HiddenServicePort 80 nginx:80`
- Volume для сохранения ключей: `tor_keys:/var/lib/tor/hidden_service`

### 2. Модификация Nginx

Адаптируй nginx.conf для работы в .onion сети:
- Убрать SSL/HTTPS (Tor обеспечивает end-to-end шифрование)
- Увеличенные таймауты для медленного Tor (120s)
- `server_tokens off;` для анонимности

### 3. Модификация Django settings.py

```python
TOR_MODE = config('TOR_MODE', default=False, cast=bool)

if TOR_MODE:
    ONION_ADDRESS = config('ONION_ADDRESS', default='')
    if ONION_ADDRESS:
        ALLOWED_HOSTS.append(ONION_ADDRESS)
    
    CSRF_TRUSTED_ORIGINS = [f'http://{host}' for host in ALLOWED_HOSTS if host]
    
    SESSION_COOKIE_SECURE = False  # http, не https
    CSRF_COOKIE_SECURE = False
    SECURE_SSL_REDIRECT = False
    SECURE_HSTS_SECONDS = 0
```

### 4. Модификация docker-compose.yml

- Сервис Tor с `build: ./tor`
- **Две сети**: `internal_network` (internal: true) + `tor_network`
- Tor в обеих сетях, остальные — только в internal
- Volumes для сохранения ключей

### 5. Рекомендации по безопасности

- БД и Redis — только в internal_network, без expose портов
- Redis с `--requirepass`
- Минимальное логирование (level: WARNING/ERROR)
- Не добавлять реальный IP сервера в ALLOWED_HOSTS

### 6. Файл .env.onion

```bash
TOR_MODE=True
ONION_ADDRESS=xxxxx.onion  # После первого запуска
DEBUG=False
REDIS_PASSWORD=secure-password
```

### 7. Инструкции по деплою

1. `docker compose -f docker-compose.onion.yml up -d`
2. Подождать 1-2 минуты (bootstrap Tor)
3. Получить адрес: `docker exec tor cat /var/lib/tor/hidden_service/hostname`
4. Добавить адрес в `.env.onion` → перезапустить
5. Бэкап ключей: `docker cp tor:/var/lib/tor/hidden_service ./backup/`
