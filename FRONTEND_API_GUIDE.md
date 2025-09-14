# API Endpoints для Frontend

## 🌐 Base URL
```
http://localhost:3001
```

## 📋 Endpoints Overview

### 🔓 Публичные endpoints (не требуют токен)

| Метод | Endpoint | Описание |
|-------|----------|----------|
| GET | `/` | Главная страница с информацией |
| GET | `/health` | Проверка состояния сервера |
| POST | `/auth/signup` | Регистрация нового пользователя |
| POST | `/auth/signin` | Авторизация пользователя |

### 🔒 Защищенные endpoints (требуют Bearer token)

| Метод | Endpoint | Описание |
|-------|----------|----------|
| GET | `/auth/profile` | Получить профиль текущего пользователя |
| GET | `/auth/test` | Тестовый защищенный маршрут |
| GET | `/users` | Получить список всех пользователей |
| GET | `/users/:id` | Получить пользователя по ID |
| POST | `/users` | Создать нового пользователя |
| PATCH | `/users/:id` | Обновить пользователя |
| DELETE | `/users/:id` | Удалить пользователя |

---

## 📝 Детальная документация endpoints

### 1. Проверка состояния сервера
```javascript
// GET /health
fetch('http://localhost:3001/health')
  .then(response => response.json())
  .then(data => console.log(data));

// Ответ:
{
  "status": "ok",
  "timestamp": "2025-09-14T15:30:00.000Z",
  "uptime": 123.456,
  "message": "Backend is running successfully!"
}
```

### 2. Регистрация пользователя
```javascript
// POST /auth/signup
const signupData = {
  email: "user@example.com",
  password: "pass123",      // минимум 5 символов
  firstName: "John",        // опционально
  lastName: "Doe"           // опционально
};

fetch('http://localhost:3001/auth/signup', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify(signupData)
})
.then(response => response.json())
.then(data => {
  // Сохраните токен в localStorage или state management
  localStorage.setItem('access_token', data.access_token);
  console.log('User registered:', data.user);
});

// Успешный ответ:
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "email": "user@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "createdAt": "2025-09-14T15:30:00.000Z",
    "updatedAt": "2025-09-14T15:30:00.000Z"
  }
}

// Ошибка (пользователь уже существует):
{
  "message": "User with this email already exists",
  "error": "Conflict",
  "statusCode": 409
}
```

### 3. Авторизация пользователя
```javascript
// POST /auth/signin
const loginData = {
  email: "user@example.com",
  password: "pass123"       // минимум 5 символов
};

fetch('http://localhost:3001/auth/signin', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
  },
  body: JSON.stringify(loginData)
})
.then(response => response.json())
.then(data => {
  // Сохраните токен
  localStorage.setItem('access_token', data.access_token);
  console.log('User logged in:', data.user);
});

// Успешный ответ: (такой же как при signup)
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": { ... }
}

// Ошибка авторизации:
{
  "message": "Invalid credentials",
  "error": "Unauthorized",
  "statusCode": 401
}
```

### 4. Получение профиля пользователя
```javascript
// GET /auth/profile
const token = localStorage.getItem('access_token');

fetch('http://localhost:3001/auth/profile', {
  headers: {
    'Authorization': `Bearer ${token}`
  }
})
.then(response => response.json())
.then(data => console.log(data));

// Ответ:
{
  "user": {
    "id": 1,
    "email": "user@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "createdAt": "2025-09-14T15:30:00.000Z",
    "updatedAt": "2025-09-14T15:30:00.000Z"
  },
  "message": "This is a protected route. You are authenticated!"
}
```

### 5. Получение всех пользователей
```javascript
// GET /users
const token = localStorage.getItem('access_token');

fetch('http://localhost:3001/users', {
  headers: {
    'Authorization': `Bearer ${token}`
  }
})
.then(response => response.json())
.then(data => console.log(data));

// Ответ:
[
  {
    "id": 1,
    "email": "user1@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "createdAt": "2025-09-14T15:30:00.000Z",
    "updatedAt": "2025-09-14T15:30:00.000Z"
  },
  {
    "id": 2,
    "email": "user2@example.com",
    "firstName": "Jane",
    "lastName": "Smith",
    "createdAt": "2025-09-14T15:31:00.000Z",
    "updatedAt": "2025-09-14T15:31:00.000Z"
  }
]
```

---

## 🔧 Utility Functions для Frontend

### JavaScript/TypeScript функции для работы с API:

```javascript
// API base URL
const API_BASE_URL = 'http://localhost:3001';

// Utility функция для запросов с токеном
const apiRequest = async (endpoint, options = {}) => {
  const token = localStorage.getItem('access_token');
  
  const config = {
    headers: {
      'Content-Type': 'application/json',
      ...options.headers,
    },
    ...options,
  };

  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }

  const response = await fetch(`${API_BASE_URL}${endpoint}`, config);
  
  if (!response.ok) {
    const error = await response.json();
    throw new Error(error.message || 'Request failed');
  }
  
  return response.json();
};

// Функции аутентификации
export const authAPI = {
  // Регистрация
  signup: async (userData) => {
    const data = await apiRequest('/auth/signup', {
      method: 'POST',
      body: JSON.stringify(userData),
    });
    
    // Автоматически сохраняем токен
    localStorage.setItem('access_token', data.access_token);
    return data;
  },

  // Авторизация
  signin: async (credentials) => {
    const data = await apiRequest('/auth/signin', {
      method: 'POST',
      body: JSON.stringify(credentials),
    });
    
    // Автоматически сохраняем токен
    localStorage.setItem('access_token', data.access_token);
    return data;
  },

  // Выход
  signout: () => {
    localStorage.removeItem('access_token');
  },

  // Получение профиля
  getProfile: () => apiRequest('/auth/profile'),

  // Проверка токена
  isAuthenticated: () => {
    const token = localStorage.getItem('access_token');
    return !!token;
  },
};

// Функции для работы с пользователями
export const usersAPI = {
  // Получить всех пользователей
  getAll: () => apiRequest('/users'),

  // Получить пользователя по ID
  getById: (id) => apiRequest(`/users/${id}`),

  // Создать пользователя
  create: (userData) => apiRequest('/users', {
    method: 'POST',
    body: JSON.stringify(userData),
  }),

  // Обновить пользователя
  update: (id, userData) => apiRequest(`/users/${id}`, {
    method: 'PATCH',
    body: JSON.stringify(userData),
  }),

  // Удалить пользователя
  delete: (id) => apiRequest(`/users/${id}`, {
    method: 'DELETE',
  }),
};

// Функция для проверки состояния сервера
export const healthAPI = {
  check: () => apiRequest('/health'),
};
```

---

## 🎯 Примеры использования в React

### 1. Hook для аутентификации:
```jsx
import { useState, useEffect } from 'react';
import { authAPI } from './api';

export const useAuth = () => {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const checkAuth = async () => {
      if (authAPI.isAuthenticated()) {
        try {
          const profileData = await authAPI.getProfile();
          setUser(profileData.user);
        } catch (error) {
          authAPI.signout();
        }
      }
      setLoading(false);
    };

    checkAuth();
  }, []);

  const login = async (credentials) => {
    const data = await authAPI.signin(credentials);
    setUser(data.user);
    return data;
  };

  const register = async (userData) => {
    const data = await authAPI.signup(userData);
    setUser(data.user);
    return data;
  };

  const logout = () => {
    authAPI.signout();
    setUser(null);
  };

  return {
    user,
    loading,
    login,
    register,
    logout,
    isAuthenticated: !!user,
  };
};
```

### 2. Компонент для регистрации:
```jsx
import React, { useState } from 'react';
import { useAuth } from './useAuth';

export const SignupForm = () => {
  const [formData, setFormData] = useState({
    email: '',
    password: '',
    firstName: '',
    lastName: '',
  });
  const [error, setError] = useState('');
  const { register } = useAuth();

  const handleSubmit = async (e) => {
    e.preventDefault();
    try {
      await register(formData);
      // Перенаправление или обновление UI
    } catch (err) {
      setError(err.message);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        placeholder="Email"
        value={formData.email}
        onChange={(e) => setFormData({...formData, email: e.target.value})}
        required
      />
      <input
        type="password"
        placeholder="Пароль"
        value={formData.password}
        onChange={(e) => setFormData({...formData, password: e.target.value})}
        required
      />
      <input
        type="text"
        placeholder="Имя"
        value={formData.firstName}
        onChange={(e) => setFormData({...formData, firstName: e.target.value})}
      />
      <input
        type="text"
        placeholder="Фамилия"
        value={formData.lastName}
        onChange={(e) => setFormData({...formData, lastName: e.target.value})}
      />
      <button type="submit">Зарегистрироваться</button>
      {error && <div style={{color: 'red'}}>{error}</div>}
    </form>
  );
};
```

---

## ⚠️ Важные моменты для фронтенда:

1. **Токен аутентификации**: Всегда добавляйте `Bearer ${token}` в заголовок Authorization для защищенных роутов

2. **Обработка ошибок**: API возвращает стандартные HTTP коды ошибок:
   - 400: Неверные данные
   - 401: Не авторизован
   - 403: Доступ запрещен
   - 404: Не найдено
   - 409: Конфликт (например, email уже существует)

3. **CORS**: Если возникнут проблемы с CORS, сообщите - добавим настройки в backend

4. **Валидация**: Backend проверяет данные, но лучше добавить валидацию и на фронтенде

5. **Безопасность**: Токен хранится в localStorage, для продакшна рассмотрите использование httpOnly cookies

Этот файл содержит всю необходимую информацию для подключения фронтенда к вашему NestJS backend! 🚀