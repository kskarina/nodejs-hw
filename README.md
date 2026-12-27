# nodejs-hw

Express-сервер для роботи з колекцією нотаток.

## Запуск

```bash
npm install
npm run dev
```

Створіть файл `.env` за прикладом `.env.example`:

```
PORT=3000
NODE_ENV=development
```

## Маршрути

| Метод | Шлях             | Відповідь                                    |
| ----- | ---------------- | -------------------------------------------- |
| GET   | `/notes`         | `{ "message": "Retrieved all notes" }`       |
| GET   | `/notes/:noteId` | `{ "message": "Retrieved note with ID: id" }` |
| GET   | `/test-error`    | 500, `{ "message": "Simulated server error" }` |

Будь-який інший маршрут повертає 404 `{ "message": "Route not found" }`.
