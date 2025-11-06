# Planer

Гибридное приложение-планировщик, построенное с использованием современного стека технологий для веб и мобильных платформ.

## 🚀 Технологии

- **Frontend**: React 19 + TypeScript + Vite
- **Backend**: Cloudflare Workers
- **Mobile**: Capacitor (Android)
- **Стилизация**: CSS
- **Линтинг**: ESLint с TypeScript поддержкой

## 📋 Требования

- Node.js (рекомендуется версия 18+)
- npm или yarn
- Android Studio (для разработки Android приложения)
- Java Development Kit (JDK) для Android сборки

## 🛠️ Установка

1. Клонируйте репозиторий:
```bash
git clone <repository-url>
cd planer
```

2. Установите зависимости:
```bash
npm install
```

## 💻 Разработка

### Веб-версия

Запуск dev-сервера с hot reload:
```bash
npm run dev
```
Приложение будет доступно по адресу `http://localhost:5173`

### Линтинг

Проверка кода:
```bash
npm run lint
```

## 🏗️ Сборка

### Сборка веб-версии

```bash
npm run build
```
Собранные файлы появятся в директории `dist/`.

### Предпросмотр production сборки

```bash
npm run preview
```

## ☁️ Деплой в Cloudflare

### Локальный предпросмотр с Workers

```bash
npm run preview
```

### Деплой в production

```bash
npm run deploy
```

### Генерация типов для Cloudflare Workers

```bash
npm run cf-typegen
```

## 📱 Мобильная разработка (Android)

### Синхронизация с Capacitor

После изменений в веб-коде, синхронизируйте с нативным проектом:
```bash
npm run cap:sync
```

### Открыть Android проект в Android Studio

```bash
npm run cap:open:android
```

### Запуск на Android устройстве/эмуляторе

```bash
npm run cap:run:android
```

### Полная сборка Android приложения

```bash
npm run cap:build:android
```

## 📁 Структура проекта

```
planer/
├── src/                    # Исходный код React приложения
│   ├── App.tsx            # Главный компонент приложения
│   ├── main.tsx           # Точка входа React
│   ├── assets/            # Статические ресурсы (изображения, и т.д.)
│   └── *.css              # Стили
├── worker/                # Cloudflare Workers API
│   └── index.ts           # Worker обработчик запросов
├── android/               # Нативный Android проект (Capacitor)
├── dist/                  # Собранные файлы (генерируется)
├── public/                # Публичные статические файлы
├── capacitor.config.ts    # Конфигурация Capacitor
├── wrangler.jsonc         # Конфигурация Cloudflare Workers
├── vite.config.ts         # Конфигурация Vite
└── package.json           # Зависимости и скрипты проекта
```

## 🔧 Конфигурация

### Capacitor

Настройки мобильного приложения находятся в `capacitor.config.ts`:
- App ID: `com.planer.app`
- App Name: `Planer`
- Web Dir: `dist/client`

### Cloudflare Workers

Настройки Workers API находятся в `wrangler.jsonc`:
- Worker Name: `planer`
- Main file: `worker/index.ts`
- SPA режим для статических ресурсов

## 🔗 API Endpoints

Worker API доступен по префиксу `/api/`:
- `GET /api/` - пример endpoint, возвращает JSON с именем

## 📝 Разработка

### Добавление новых страниц

1. Создайте компонент в `src/`
2. Импортируйте и используйте в `App.tsx`
3. Запустите `npm run build` для production сборки

### Добавление API endpoints

1. Отредактируйте `worker/index.ts`
2. Добавьте обработчики для новых путей
3. Протестируйте локально с `npm run preview`
4. Задеплойте с `npm run deploy`

### Работа с мобильной версией

1. Внесите изменения в веб-код
2. Соберите проект: `npm run build`
3. Синхронизируйте: `npm run cap:sync`
4. Тестируйте в Android Studio или на устройстве

## 🤝 Участие в разработке

1. Создайте feature branch
2. Внесите изменения
3. Запустите линтинг: `npm run lint`
4. Создайте pull request

## 📄 Лицензия

Приватный проект
