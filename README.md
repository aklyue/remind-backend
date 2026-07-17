# Remind Backend

Backend-сервер для приложения Remind на Node.js с Express. Предоставляет REST API для управления пользователями, аутентификации и загрузки файлов.

## 📋 Содержание

- [Описание проекта](#-описание-проекта)
- [Технологии](#-технологии)
- [Требования](#-требования)
- [Установка и запуск](#-установка-и-запуск)
- [API](#-api)
- [Структура проекта](#-структура-проекта)
- [Конфигурация](#-конфигурация)

## 📖 Описание проекта

Сервер Remind предоставляет следующие возможности:
- Регистрация и аутентификация пользователей
- Управление профилями пользователей
- Загрузка файлов
- WebSocket соединения
- CORS поддержка для клиентских приложений

## 🛠 Технологии

- **Node.js 22** - Среда выполнения JavaScript
- **Express 4.21** - Веб-фреймворк
- **PostgreSQL** - База данных
- **JWT (jsonwebtoken)** - Аутентификация
- **bcryptjs** - Хеширование паролей
- **multer** - Загрузка файлов
- **ws** - WebSocket
- **PM2** - Менеджер процессов

## 🚀 Установка и запуск

### Локальный запуск

```bash
# Перейти в директорию сервера
cd remind-backend/server

# Установить зависимости
npm install

# Скопировать .env.example в .env и настроить
cp .env.example .env

# Запустить сервер
npm run dev
```

### Запуск через Docker

```bash
# Перейти в директорию сервера
cd remind-backend/server

# Скопировать .env.example в .env и настроить
cp .env.example .env

# Собрать и запустить контейнер
docker build -t remind-backend .
docker run -p 4000:4000 --env-file .env remind-backend
```

## 🔌 API

### Аутентификация

#### Регистрация

```http
POST /register
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}
```

**Ответ:**
```json
{
  "token": "jwt_token_here",
  "user": {
    "id": 1,
    "username": "user@example.com",
    "email": "user@example.com",
    "avatar": "https://...",
    "description": "",
    "followers": [],
    "followed": [],
    "friends": [],
    "posts": [],
    "messages": []
  }
}
```

#### Вход

```http
POST /login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}
```

**Ответ:**
```json
{
  "token": "jwt_token_here",
  "user": { ... }
}
```

### Пользователи

Все эндпоинты требуют заголовок `Authorization: Bearer <token>`

#### Получить всех пользователей

```http
GET /users
Authorization: Bearer <token>
```

#### Получить пользователя по ID

```http
GET /users/:userId
Authorization: Bearer <token>
```

#### Обновить пользователя

```http
PUT /users/:userId
Authorization: Bearer <token>
Content-Type: application/json

{
  "username": "new_username",
  "email": "new@example.com",
  "avatar": "https://...",
  "description": "Описание",
  "followers": [],
  "followed": [],
  "friends": [],
  "posts": [],
  "messages": []
}
```

### Загрузка файлов

#### Загрузка файла

```http
POST /upload
Content-Type: multipart/form-data

file: <файл>
```

Файлы сохраняются в директорию `/uploads` и доступны по адресу `/uploads/<filename>`

## 📁 Структура проекта

```
remind-backend/server/
├── server.js              # Точка входа
├── package.json           # Зависимости и скрипты
├── Dockerfile             # Docker конфигурация
├── config/
│   └── db.js              # Конфигурация PostgreSQL
├── controllers/
│   ├── authController.js  # Контроллеры аутентификации
│   ├── userController.js  # Контроллеры пользователей
│   └── uploadController.js # Контроллеры загрузки
├── middleware/
│   └── authMiddleware.js  # JWT middleware
├── routes/
│   ├── authRoutes.js      # Маршруты аутентификации
│   ├── userRoutes.js      # Маршруты пользователей
│   └── uploadRoutes.js    # Маршруты загрузки
├── utils/
│   └── websocket.js       # WebSocket утилиты
└── uploads/               # Директория для загруженных файлов
```

## ⚙️ Конфигурация

### Переменные окружения (.env)

| Переменная | Описание | Пример |
|------------|----------|--------|
| `PORT` | Порт сервера | 4000 |
| `SECRET_KEY` | Секретный ключ для JWT | your_secret_key |
| `DB_HOST` | Хост PostgreSQL | localhost |
| `DB_PORT` | Порт PostgreSQL | 5432 |
| `DB_USER` | Пользователь БД | postgres |
| `DB_PASSWORD` | Пароль БД | password |
| `DB_DATABASE` | Имя базы данных | remind_db |

### Таблица users (PostgreSQL)

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  username VARCHAR(255),
  email VARCHAR(255) UNIQUE,
  password VARCHAR(255),
  avatar TEXT,
  description TEXT,
  followers JSONB,
  followed JSONB,
  friends JSONB,
  posts JSONB,
  messages JSONB
);
```

## 📄 Лицензия

ISC