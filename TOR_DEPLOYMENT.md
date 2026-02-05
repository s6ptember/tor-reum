# 🧅 Tor Hidden Service Deployment Guide

Инструкция по запуску Django e-commerce проекта в сети Tor (.onion).

## Архитектура

```
┌─────────────────────────────────────────────────────────────────┐
│                         tor_network                              │
│                    (доступ к Tor реле)                          │
│                             │                                    │
│                       ┌─────┴─────┐                              │
│                       │    TOR    │                              │
│                       │  Service  │                              │
│                       └─────┬─────┘                              │
│                             │                                    │
├─────────────────────────────┼───────────────────────────────────┤
│                    internal_network                              │
│                  (изолированная сеть)                           │
│                             │                                    │
│    ┌───────────┬───────────┼───────────┬───────────┐           │
│    │           │           │           │           │           │
│ ┌──┴──┐   ┌───┴───┐   ┌───┴───┐   ┌───┴───┐   ┌──┴──┐       │
│ │ DB  │   │ Redis │   │ Nginx │   │  Web  │   │Celery│       │
│ └─────┘   └───────┘   └───────┘   └───────┘   └─────┘       │
└─────────────────────────────────────────────────────────────────┘
```

## Быстрый старт

### 1. Подготовка окружения

```bash
# Скопировать и настроить переменные окружения
cp .env.onion.example .env.onion

# Отредактировать .env.onion - заполнить:
# - SECRET_KEY (сгенерировать новый!)
# - DATABASE_PASSWORD
# - REDIS_PASSWORD
# - NOWPAYMENTS_API_KEY (если используется)
```

### 2. Генерация SECRET_KEY

```bash
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

### 3. Первый запуск

```bash
# Запустить все сервисы
docker compose -f docker-compose.onion.yml up -d --build

# Подождать 1-2 минуты для bootstrap Tor
sleep 120
```

### 4. Получить .onion адрес

```bash
docker compose -f docker-compose.onion.yml exec tor cat /var/lib/tor/hidden_service/hostname
```

Вывод будет примерно таким:
```
abc123xyz456xyz789abc123xyz456xyz789abc123xyz456xyz789abc123.onion
```

### 5. Добавить адрес в конфигурацию

Отредактируйте `.env.onion`:

```bash
ONION_ADDRESS=abc123xyz456xyz789abc123xyz456xyz789abc123xyz456xyz789abc123.onion
```

### 6. Перезапуск

```bash
docker compose -f docker-compose.onion.yml restart web celery
```

### 7. Миграции и статика

```bash
# Применить миграции
docker compose -f docker-compose.onion.yml exec web python manage.py migrate

# Собрать статику
docker compose -f docker-compose.onion.yml exec web python manage.py collectstatic --noinput

# Создать суперпользователя (опционально)
docker compose -f docker-compose.onion.yml exec web python manage.py createsuperuser
```

### 8. Проверка

Откройте в Tor Browser:
```
http://abc123xyz456xyz789abc123xyz456xyz789abc123xyz456xyz789abc123.onion
```

## Управление

### Просмотр логов

```bash
# Все сервисы
docker compose -f docker-compose.onion.yml logs -f

# Только Tor
docker compose -f docker-compose.onion.yml logs -f tor

# Только Django
docker compose -f docker-compose.onion.yml logs -f web
```

### Остановка

```bash
docker compose -f docker-compose.onion.yml down
```

### Полная очистка (⚠️ удалит данные!)

```bash
docker compose -f docker-compose.onion.yml down -v
```

## ⚠️ Безопасность

### Бэкап ключей Hidden Service

**КРИТИЧЕСКИ ВАЖНО!** .onion адрес генерируется из приватного ключа.
Потеря ключа = потеря адреса навсегда.

```bash
# Создать бэкап
mkdir -p ./backup/tor_keys
docker cp $(docker compose -f docker-compose.onion.yml ps -q tor):/var/lib/tor/hidden_service ./backup/tor_keys/

# Сохранить в безопасном месте!
```

### Восстановление из бэкапа

```bash
# Остановить Tor
docker compose -f docker-compose.onion.yml stop tor

# Восстановить ключи
docker cp ./backup/tor_keys/hidden_service $(docker compose -f docker-compose.onion.yml ps -q tor):/var/lib/tor/

# Запустить
docker compose -f docker-compose.onion.yml start tor
```

### Рекомендации

1. **Никогда не expose порты наружу** - все сервисы работают только через Tor
2. **Используйте сильные пароли** для БД и Redis
3. **Регулярно делайте бэкапы** ключей и базы данных
4. **Не включайте DEBUG=True** в продакшене
5. **Минимизируйте логирование** - настроено на WARNING/ERROR
6. **Не используйте реальный IP** в ALLOWED_HOSTS

## Устранение неполадок

### Tor не загружается (Bootstrapped 0%)

Проверьте логи:
```bash
docker compose -f docker-compose.onion.yml logs tor
```

Убедитесь, что:
- Tor контейнер имеет доступ к интернету (сеть `tor_network`)
- Нет блокировки Tor на уровне провайдера

### Permission denied

Пересоберите Tor образ:
```bash
docker compose -f docker-compose.onion.yml build tor --no-cache
docker compose -f docker-compose.onion.yml up -d tor
```

### CSRF verification failed

Убедитесь, что:
1. `ONION_ADDRESS` указан в `.env.onion`
2. `TOR_MODE=True`
3. Сервисы перезапущены после изменения

## Файлы конфигурации

| Файл | Описание |
|------|----------|
| `tor/Dockerfile` | Кастомный образ Tor с правильными правами |
| `tor/torrc` | Конфигурация Tor Hidden Service |
| `nginx.onion.conf` | Nginx для Tor (без SSL, увеличенные таймауты) |
| `docker-compose.onion.yml` | Docker Compose с изолированными сетями |
| `.env.onion.example` | Шаблон переменных окружения |
