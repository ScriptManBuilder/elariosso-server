# NestJS Backend with JWT Authentication

Профессионально структурированный NestJS backend с JWT аутентификацией, включающий регистрацию (SignUp) и авторизацию (SignIn) пользователей.

## 📁 Структура проекта

```
src/
├── auth/                    # Модуль аутентификации
│   ├── dto/                 # Data Transfer Objects
│   │   ├── login.dto.ts
│   │   ├── signup.dto.ts
│   │   └── index.ts
│   ├── strategies/          # Passport стратегии
│   │   └── jwt.strategy.ts
│   ├── auth.controller.ts   # Контроллер аутентификации
│   ├── auth.service.ts      # Сервис аутентификации
│   └── auth.module.ts       # Модуль аутентификации
├── users/                   # Модуль пользователей
│   ├── dto/                 # Data Transfer Objects
│   │   ├── create-user.dto.ts
│   │   ├── update-user.dto.ts
│   │   └── index.ts
│   ├── entities/            # Сущности
│   │   └── user.entity.ts
│   ├── users.controller.ts  # Контроллер пользователей
│   ├── users.service.ts     # Сервис пользователей
│   └── users.module.ts      # Модуль пользователей
├── common/                  # Общие компоненты
│   ├── guards/              # Гарды (защита роутов)
│   │   └── jwt-auth.guard.ts
│   └── decorators/          # Декораторы
│       └── current-user.decorator.ts
├── app.controller.ts        # Главный контроллер
├── app.service.ts           # Главный сервис
├── app.module.ts            # Главный модуль
└── main.ts                  # Точка входа
```

## 🚀 Установка и запуск

### 1. Установка зависимостей
```bash
npm install
```

### 2. Настройка окружения
Скопируйте `.env` файл и настройте переменные:
```bash
# JWT Configuration
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
JWT_EXPIRES_IN=24h

# Application Configuration
PORT=3000
NODE_ENV=development
```

### 3. Запуск приложения

**Разработка:**
```bash
npm run start:dev
```

**Продакшн:**
```bash
npm run build
npm run start:prod
```

Приложение будет доступно по адресу: `http://localhost:3000`

## 📋 API Endpoints

### 🔓 Публичные маршруты

| Метод | Endpoint | Описание |
|-------|----------|----------|
| GET | `/` | Главная страница с информацией |
| GET | `/health` | Проверка состояния сервера |
| POST | `/auth/signup` | Регистрация нового пользователя |
| POST | `/auth/signin` | Авторизация пользователя |

### 🔒 Защищенные маршруты (требуют токен)

| Метод | Endpoint | Описание |
|-------|----------|----------|
| GET | `/auth/profile` | Получить профиль текущего пользователя |
| GET | `/auth/test` | Тестовый защищенный маршрут |

## 📝 Примеры использования

### Регистрация пользователя
```bash
POST /auth/signup
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123",
  "firstName": "John",
  "lastName": "Doe"
}
```

**Ответ:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "email": "user@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "createdAt": "2025-09-14T12:00:00.000Z",
    "updatedAt": "2025-09-14T12:00:00.000Z"
  }
}
```

### Авторизация пользователя
```bash
POST /auth/signin
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}
```

### Доступ к защищенным маршрутам
```bash
GET /auth/profile
Authorization: Bearer your-jwt-token-here
```

## 🔐 Безопасность

- **Хеширование паролей:** Используется bcrypt с salt rounds = 10
- **JWT токены:** Действительны 24 часа
- **Валидация данных:** class-validator для проверки входящих данных
- **Защищенные маршруты:** JWT Guard для защиты приватных роутов

## 🛠 Технологии

- **NestJS** - Фреймворк для Node.js
- **TypeScript** - Типизированный JavaScript
- **JWT** - JSON Web Tokens для аутентификации
- **bcrypt** - Хеширование паролей
- **class-validator** - Валидация данных
- **Passport** - Middleware для аутентификации

## 📋 Команды разработки

```bash
# Запуск в режиме разработки
npm run start:dev

# Сборка проекта
npm run build

# Запуск тестов
npm run test

# Линтинг кода
npm run lint

# Форматирование кода
npm run format
```

## 🗂 Состояние данных

В настоящее время данные хранятся в памяти (in-memory storage). Для продакшна рекомендуется интегрировать базу данных (PostgreSQL, MySQL, MongoDB).

## 📞 Поддержка

Если у вас есть вопросы или проблемы, создайте issue в репозитории проекта.