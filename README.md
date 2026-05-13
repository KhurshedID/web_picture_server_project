# IMAGE HOSTING

[![Python 3.10](https://img.shields.io/badge/python-3.10-blue.svg)](https://www.python.org/downloads/release/python-310/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

## Overview

**IMAGE HOSTING** — это простой веб-сервис для загрузки, хранения и управления изображениями. Пользователи могут загружать файлы (JPG, PNG, GIF) через API, получать ссылки на них и удалять по ID. Сервис использует PostgreSQL для метаданных и Pillow для обработки изображений (валидация, ресайз, thumbnails).

## Quick Start with Docker

Проект полностью контейнеризирован с использованием Docker Compose. Это самый быстрый способ запуска.

### Prerequisites

- Docker и Docker Compose установлены.

### Run the Application

1. **Клонируйте репозиторий:**

   ```bash
   git clone https://github.com/howtoartyom/image-hosting-frontend.git
   cd image-hosting-frontend
   ```

2. **Запустите сервисы:**

   ```bash
   docker compose up --build -d
   ```

   - Это соберёт и запустит контейнеры: PostgreSQL (db), Python-приложение (app) и Nginx (nginx).
   - Сервис доступен по адресу: [http://localhost:8080](http://localhost:8080) (Nginx проксирует на backend).

3. **Проверьте статус:**

   ```bash
   docker compose ps
   ```

4. **Остановка:**

   ```bash
   docker compose down
   ```

   - Данные сохраняются в volumes (images, logs, db_data) — persistent storage.

## API Usage

Сервис предоставляет RESTful API. Все запросы через Nginx на порту 8080.

### Загрузка изображения (POST /upload)

```bash
curl -X POST http://localhost:8080/upload \
  -F "file=@test.jpg"
```

**Ответ (успех):**
```json
{
  "status": "success",
  "message": "Файл загружен.",
  "filename": "abc123.jpg",
  "thumbnail": "/thumbnails/abc456_thumb.jpg",
  "url": "/images/abc123.jpg"
}
```

### Список изображений (GET /images-list?page=1)

```bash
curl "http://localhost:8080/images-list?page=1"
```

**Ответ:**
```json
{
  "images": [...],
  "pagination": {
    "current_page": 1,
    "total_pages": 1,
    "has_next": false,
    "has_prev": false
  }
}
```

### Удаление изображения (DELETE /delete/{id})

```bash
curl -X DELETE http://localhost:8080/delete/1
```

**Ответ (успех):**
```json
{"status": "success"}
```

## Local Development (Without Docker)

Если нужно запустить локально (для отладки):

1. **Установите зависимости:**

   ```bash
   pip install -r requirements.txt
   ```

2. **Запустите PostgreSQL** (локально или через Docker: `docker run -p 5432:5432 -e POSTGRES_PASSWORD=password postgres`).

3. **Запустите приложение:**

   ```bash
   python app.py
   ```

   - API доступен на [http://127.0.0.1:8000](http://127.0.0.1:8000).
   - Для статики настройте Nginx отдельно.

## Testing

Для запуска тестов (если добавлены):

```bash
pytest
```

Тесты покрывают API-эндпоинты (загрузка, список, удаление). Покрытие: используйте `--cov=app` для отчёта.

## Architecture

- **Backend:** Python (http.server) + Pillow для обработки изображений + psycopg2 для PostgreSQL.
- **Frontend:** Статические файлы (HTML/JS) через Nginx.
- **Storage:** Файлы в `/images` и `/thumbnails`; метаданные в БД (`images` таблица).

## Contributing

1. Fork репозитория.
2. Создайте ветку: `git checkout -b feature-branch`.
3. Коммит: `git commit -m "Add feature"`.
4. Push: `git push origin feature-branch`.
5. Создайте Pull Request.

## License

Этот проект лицензирован под MIT License. См. файл [LICENSE](LICENSE) для деталей.
