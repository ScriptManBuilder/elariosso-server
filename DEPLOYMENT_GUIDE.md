# 🚀 Deployment Guide

## Подготовка к деплою

### 1. Переменные окружения для продакшена

Создайте `.env` файл на продакшн сервере:

```bash
# Database Configuration (замените на ваши данные)
DATABASE_URL="postgresql://username:password@hostname:5432/database_name"

# JWT Configuration (сгенерируйте новый секретный ключ!)
JWT_SECRET=your-super-long-secure-jwt-secret-key-for-production
JWT_EXPIRES_IN=24h

# Application Configuration
PORT=3001
NODE_ENV=production

# CORS Configuration (замените на ваш домен)
FRONTEND_URL=https://your-frontend-domain.com
ALLOWED_ORIGINS=https://your-frontend-domain.com,https://www.your-frontend-domain.com
```

### 2. Настройка базы данных

Выполните на продакшн сервере:

```bash
# Генерация Prisma клиента
npx prisma generate

# Синхронизация схемы с базой данных
npx prisma db push

# Или создание миграции
npx prisma migrate deploy
```

### 3. Сборка приложения

```bash
# Установка зависимостей
npm ci --only=production

# Сборка проекта
npm run build

# Запуск в продакшене
npm run start:prod
```

## Платформы для деплоя

### 🌐 Heroku

1. **Добавьте buildpack для Node.js**
2. **Настройте переменные окружения в Heroku Dashboard:**
   - `DATABASE_URL`
   - `JWT_SECRET` 
   - `NODE_ENV=production`
   - `FRONTEND_URL`
   - `ALLOWED_ORIGINS`

3. **Добавьте release script в package.json:**
```json
{
  "scripts": {
    "heroku-postbuild": "npm run build",
    "start": "node dist/main"
  }
}
```

### ☁️ Vercel

1. **Настройте vercel.json:**
```json
{
  "version": 2,
  "builds": [
    {
      "src": "dist/main.js",
      "use": "@vercel/node"
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "dist/main.js"
    }
  ]
}
```

2. **Добавьте переменные окружения в Vercel Dashboard**

### 🐳 Docker

**Dockerfile:**
```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

EXPOSE 3001

CMD ["npm", "run", "start:prod"]
```

**docker-compose.yml:**
```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "3001:3001"
    environment:
      - DATABASE_URL=${DATABASE_URL}
      - JWT_SECRET=${JWT_SECRET}
      - FRONTEND_URL=${FRONTEND_URL}
      - ALLOWED_ORIGINS=${ALLOWED_ORIGINS}
    depends_on:
      - postgres

  postgres:
    image: postgres:14
    environment:
      POSTGRES_DB: elariosso_db
      POSTGRES_USER: postgres  
      POSTGRES_PASSWORD: your_password
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

## Настройка фронтенда

Убедитесь что фронтенд использует правильные переменные окружения:

### React/Next.js
```bash
# .env.local
REACT_APP_API_URL=https://your-backend-domain.com
# или для Next.js
NEXT_PUBLIC_API_URL=https://your-backend-domain.com
```

### Vue/Nuxt
```bash
# .env
VUE_APP_API_URL=https://your-backend-domain.com
# или для Nuxt
NUXT_PUBLIC_API_URL=https://your-backend-domain.com
```

## Безопасность для продакшена

### 1. JWT Secret
```bash
# Сгенерируйте надежный JWT секрет
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

### 2. CORS
Указывайте только нужные домены:
```bash
ALLOWED_ORIGINS=https://yourapp.com,https://www.yourapp.com
```

### 3. HTTPS
Всегда используйте HTTPS в продакшене!

### 4. Переменные окружения
- Никогда не коммитьте `.env` файлы
- Используйте разные JWT секреты для разных сред
- Регулярно ротируйте секреты

## Checklist перед деплоем

- [ ] ✅ Все URLs берутся из переменных окружения
- [ ] ✅ JWT_SECRET изменен для продакшена  
- [ ] ✅ DATABASE_URL настроен правильно
- [ ] ✅ CORS настроен только для нужных доменов
- [ ] ✅ NODE_ENV=production
- [ ] ✅ Prisma схема синхронизирована
- [ ] ✅ Фронтенд настроен на правильный API URL
- [ ] ✅ HTTPS настроен (если применимо)

## Мониторинг

После деплоя проверьте:

```bash
# Health check
curl https://your-backend-domain.com/health

# Тест регистрации  
curl -X POST https://your-backend-domain.com/auth/signup \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"test123"}'
```

Ваш backend готов к деплою! 🎉