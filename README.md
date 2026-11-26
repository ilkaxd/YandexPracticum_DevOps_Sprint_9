# 🚀🍕 Галактическая Пиццерия

*Межгалактическая система заказа пиццы для космических путешественников*

## Содержание

- [🌟 О проекте](#-о-проекте)
  - [🎯 Возможности системы](#-возможности-системы)
- [🏗️ Архитектура системы](#️-архитектура-системы)
- [🚀 Компоненты системы](#-компоненты-системы)


## 🌟 О проекте

Добро пожаловать в Галактическую Пиццерию – инновационную микросервисную систему заказа пиццы для межгалактических путешественников! В далеком будущем галактические путешественники нуждаются в быстрой доставке пиццы на космические станции, и наша система обеспечивает это с помощью современных технологий и архитектурных решений.

### 🎯 Возможности системы

- 🍕 **Просмотр меню космических пицц** - богатый каталог с межгалактическими вкусами
- 🛸 **Заказы с разных планет** - поддержка мультипланетарных доставок
- 📡 **Отслеживание через гиперпространство** - мониторинг статуса доставки в реальном времени
- 🤖 **Умные рекомендации** - персонализированные предложения на основе истории заказов
- ⚡ **Высокая производительность** - кэширование и балансировка нагрузки

---

## 🏗️ Архитектура системы

```mermaid
graph TD
    A[👤 Пользователь] --> B[🔄 Nginx Load Balancer]
    B --> C[🌐 Frontend React]
    B --> D[🍕 Menu Service Node.js]
    B --> E[📋 Order Service Spring Boot]
    D --> F[🗄️ Redis Cache]
    E --> F
    D <--> E
```


## 🚀 Компоненты системы

### 1. 🌐 Frontend Service (React)
**Технологии**: React 18, Bootstrap 5, Axios, React Router

**Функциональность**:
- Главная страница с меню космических пицц
- Интерактивная форма оформления заказа
- Страница отслеживания заказа в реальном времени
- Адаптивный дизайн для всех устройств

### 2. 🍕 Menu Service (Node.js/Express)
**Технологии**: Node.js, Express, Redis client

**API Endpoints**:
```
GET  /api/menu                    - получить все пиццы
GET  /api/menu/:id               - получить конкретную пиццу
GET  /api/recommendations/:userId - получить рекомендации
GET  /api/popular                - популярные позиции (из кэша)
```

**Функциональность**:
- Управление каталогом межгалактических пицц
- Интеллектуальное кэширование популярных позиций
- Интеграция с Order Service для статистики

### 3. 📋 Order Service (Java/Spring Boot)
**Технологии**: Spring Boot, Spring Data Redis, RestTemplate

**API Endpoints**:
```
POST /api/orders              - создать заказ
GET  /api/orders/:id         - получить заказ
GET  /api/orders/user/:userId - заказы пользователя
PUT  /api/orders/:id/status   - обновить статус заказа
```

**Функциональность**:
- Обработка и управление заказами
- Валидация позиций через Menu Service
- Расчет стоимости доставки по галактикам
- Отслеживание статуса доставки

### 4. 🗄️ Redis Cache
**Контейнер**: `redis-cache`

**Функциональность**:
- Кэширование меню и популярных позиций
- Хранение информации о заказах

### 5. 🔄 Nginx (Reverse Proxy)
**Контейнер**: `nginx-proxy`

**Роутинг**:
```
/api/menu/*   → Menu Service
/api/orders/* → Order Service
/*            → Frontend
```

**Функциональность**:
- Балансировка нагрузки между экземплярами сервисов

---
## 🛠️ Технологический стек

| Компонент | Технологии |
|-----------|------------|
| **Frontend** | React 18, Bootstrap 5, Axios, React Router |
| **Menu Service** | Node.js, Express.js, Redis Client |
| **Order Service** | Java 17, Spring Boot, Spring Data Redis |
| **Кэш** | Redis 7.0 |
| **Proxy** | Nginx |
---

## 📁 Структура проекта

```
galactic-pizza/
├── 📄 docker-compose.yml         # Основная конфигурация
├── 📖 README.md                  # Документация
├── 🌐 frontend/                  # React приложение
│   ├── 🐳 Dockerfile
│   ├── 📦 package.json
│   ├── 📦 nginx.conf
│   ├── 📁 src/
│   └── 📁 public/
├── 🍕 menu-service/              # Node.js сервис
│   ├── 🐳 Dockerfile
│   ├── 📦 package.json
│   └── 📁 src/
├── 📋 order-service/             # Spring Boot сервис
│   ├── 🐳 Dockerfile
│   ├── 📦 pom.xml
│   └── 📁 src/main/java/
├── 🔄 nginx/                     # Reverse proxy
│   ├── 🐳 Dockerfile
│   └── ⚙️ nginx.conf
├── 🗄️ redis/                     # Redis конфигурация
│   └── ⚙️ redis.conf
```

## 🔗 API документация

### Menu Service API
```
GET    /api/menu                     # Получить все пиццы
GET    /api/menu/:id                 # Получить пиццу по ID
GET    /api/recommendations/:userId  # Рекомендации для пользователя
GET    /api/popular                  # Популярные позиции
```

### Order Service API
```
POST   /api/orders                   # Создать новый заказ
GET    /api/orders/:id               # Получить заказ по ID
GET    /api/orders/user/:userId      # Заказы пользователя
PUT    /api/orders/:id/status        # Обновить статус заказа
```

---

## 👥 Команда разработчиков

**📧 Email**: support@galacticpizza.com  
**🌐 Website**: https://galacticpizza.com  
**🐙 GitHub**: https://github.com/galactic-pizza

---

## 📄 Лицензия

Этот проект создан в образовательных целях для демонстрации микросервисной архитектуры и работы с Docker Compose.

---

**🚀🍕 Наслаждайтесь вашей межгалактической пиццей!**

*"Доставляем во всей галактике быстрее скорости света!"* ⭐

## Быстрый старт

```output
NAME                  IMAGE               COMMAND                  SERVICE         CREATED              STATUS                        PORTS
dev-menu-service-1    dev-menu-service    "docker-entrypoint.s…"   menu-service    About a minute ago   Up About a minute (healthy)   8000/tcp
dev-menu-service-2    dev-menu-service    "docker-entrypoint.s…"   menu-service    About a minute ago   Up About a minute (healthy)   8000/tcp
dev-order-service-1   dev-order-service   "/__cacert_entrypoin…"   order-service   About a minute ago   Up About a minute (healthy)   8001/tcp
dev-order-service-2   dev-order-service   "/__cacert_entrypoin…"   order-service   About a minute ago   Up About a minute (healthy)   8001/tcp
frontend              dev-frontend        "/docker-entrypoint.…"   frontend        About a minute ago   Up About a minute (healthy)   80/tcp
nginx                 nginx:latest        "/docker-entrypoint.…"   nginx           20 minutes ago       Up 49 seconds                 0.0.0.0:80->80/tcp, [::]:80->80/tcp
redis-cache           redis:7-alpine      "sh -c 'exec redis-s…"   redis           15 minutes ago       Up About a minute (healthy)   6379/tcp
```