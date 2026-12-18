Файлообменник на ASP.NET Core (.NET 8)

Веб-приложение для загрузки, хранения и обмена файлами: веб-интерфейс + REST API.

Возможности
Регистрация и вход (cookie для веб-интерфейса, JWT для API), роли User и Admin, пароли хешируются PBKDF2.
Загрузка одного или нескольких файлов (drag-and-drop), прогресс загрузки, лимит 100 МБ, белый список расширений, защита от path traversal, SHA-256 и метаданные в БД.
Скачивание с поддержкой HTTP Range (докачка), публичные файлы.
Список файлов: пагинация, сортировка, поиск, переименование, удаление, срок жизни, превью изображений.
Публичные ссылки с токеном, ограничением по времени и числу скачиваний, журнал скачиваний (кто, когда, IP).
Админ-панель: статистика, список пользователей, блокировка.
Фоновая очистка просроченных файлов и ссылок.
Swagger, логирование через Serilog, Docker.
Стек

.NET 8, ASP.NET Core Minimal API, EF Core + SQLite, ASP.NET Core Identity, JWT, Serilog, Swashbuckle, BackgroundService.

Запуск

Требуется .NET 8 SDK (dotnet --version).

cd FileExchange
dotnet run --urls http://localhost:5000
Сайт: http://localhost:5000
Swagger: http://localhost:5000/swagger
Администратор по умолчанию: admin / Admin123! (секция Admin в appsettings.json)

Docker:

docker compose up --build

Приложение будет на порту 8080, данные хранятся в томе fx-data.

Доступ с других устройств в локальной сети: запустите с --urls http://0.0.0.0:5000, откройте порт 5000 в брандмауэре и заходите по IP ноутбука. Публичные ссылки собираются из адреса, по которому открыт сайт, поэтому открывайте его не через localhost, а по IP или адресу туннеля.

REST API
Метод	Путь	Описание
POST	/api/auth/register	Регистрация
POST	/api/auth/login	Вход, выдача JWT (?cookie=true — ещё и cookie)
POST	/api/auth/logout	Выход
GET	/api/auth/me	Текущий пользователь
GET	/api/files	Список файлов (page, pageSize, sort, desc, q)
POST	/api/files	Загрузка файлов (multipart/form-data, поле files)
GET	/api/files/{id}	Метаданные файла
GET	/api/files/{id}/download	Скачивание (Range)
PATCH	/api/files/{id}	Переименование, публичность, срок жизни
DELETE	/api/files/{id}	Удаление
POST	/api/files/{id}/share	Публичная ссылка (часы, лимит скачиваний)
GET	/api/files/{id}/log	Журнал скачиваний
GET	/api/share/{token}	Скачивание по публичной ссылке
GET	/api/admin/users	Пользователи (Admin)
GET	/api/admin/stats	Статистика (Admin)
POST	/api/admin/users/{id}/block/{true|false}	Блокировка (Admin)
Конфигурация (appsettings.json)
Ключ	Назначение
Storage:Root	Папка загрузок (по умолчанию uploads)
Storage:MaxBytes	Лимит размера файла (104857600 = 100 МБ)
Storage:AllowedExtensions	Белый список расширений
Jwt:Key, Jwt:Issuer	Секрет и издатель JWT
Cleanup:IntervalMinutes	Период фоновой очистки
Admin:*	Логин, email и пароль администратора
