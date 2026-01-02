## Структура проекта

```text
app/
├── Http/
│   ├── Controllers/
│   │   └── Api/
│   │       └── V1/
│   │           └── TaskController.php
│   │
│   ├── Requests/
│   │   ├── StoreTaskRequest.php
│   │   └── UpdateTaskRequest.php
│   │
│   └── Resources/
│       └── TaskResource.php
│
├── Models/
│   └── Task.php
│
database/
├── factories/
│   └── TaskFactory.php
│
├── migrations/
│   └── 2025_12_31_192623_create_tasks_table.php
│
└── seeders/
│   └── DatabaseSeeder.php
│
routes/
└── api.php

Controllers — логика обработки запросов
Models — работа с базой данных
Requests — проверка входных данных
API Resources — формат ответа API
Factories / Seeders — генерация тестовых данных
```
