# Readme — Nx workspace

Заготовки сервисов учебного бэкенда Readme (задание 1.14).

## Сервисы

| Приложение  | Назначение                                                 | HTTP-порт |
| ----------- | ---------------------------------------------------------- | --------- |
| users       | Регистрация, авторизация и профили пользователей, подписки | 3001      |
| blog        | Публикации, комментарии, лайки, теги, лента и поиск        | 3002      |
| files       | Загрузка и хранение файлов и изображений                   | 3003      |
| notify      | Почтовые уведомления                                       | 3004      |
| api-gateway | Единая точка входа и агрегация ответов сервисов            | 3000      |

Сервисы независимы. На данном этапе это сгенерированные приложения NestJS с тестовым GET /api; доменная логика будет реализована в следующих заданиях.

## Запуск

Требуется Node.js 24 LTS (24.9.0 или новее) и npm.

```sh
npm ci
npx nx show projects
npx nx run users:serve
```

Проверка: откройте http://localhost:3001/api — ожидается JSON `{"message":"Hello API"}`.
Для других приложений замените имя проекта в команде. Остановить сервер можно сочетанием Ctrl+C.
При необходимости порт каждого приложения можно переопределить переменной окружения PORT.

## Сборка и тесты

```sh
npx nx run-many -t build
npx nx run-many -t test
```

## REST API (задание 2.11)

Документация Swagger: http://localhost:3001/docs (users), http://localhost:3002/docs (blog), http://localhost:3003/docs (files).

- Users: POST /api/users/register, POST /api/users/login, GET /api/users/:id, PATCH /api/users/:id/password, GET /api/users/:id/subscriptions, POST и DELETE /api/users/:id/subscriptions/:authorId.
- Blog: POST и GET /api/posts, GET /api/posts/search?q=, GET, PATCH и DELETE /api/posts/:id, POST /api/posts/:id/reposts, GET и POST /api/posts/:id/comments, DELETE /api/posts/:id/comments/:commentId, POST и DELETE /api/posts/:id/likes.
- Files: POST /api/files (метаданные файла), GET /api/files/:id.
- API Gateway: точка входа для будущей агрегации и маршрутизации, реализация взаимодействия запланирована для модуля 7.
- Notify: пока без REST API.

В учебных заготовках данные хранятся в памяти, пропадают при перезапуске. Идентификаторы автора пока передаются явно; JWT, проверка прав на основе токена, базы данных, фактическая загрузка файла и интеграция сервисов будут добавлены далее. Не использовать порты сервисов напрямую в production.

## MongoDB (задание 3.11)

Users хранит пользователей и подписки в MongoDB. Пароль хранится в виде bcrypt-хеша; email имеет уникальный индекс.

1. В `apps/users` скопируйте `.env.example` в `.env`. Укажите собственные длинные случайные буквенно-цифровые пароли в `MONGO_PASSWORD` и `MONGO_EXPRESS_PASSWORD`. Не коммитьте `.env`.
2. Запустите из `apps/users`: `docker compose -f docker-compose.dev.yml up -d`. Интерфейс Mongo Express доступен на http://localhost:8081.
3. Из корня рабочего пространства `project`: `npm ci`, затем `npx nx run users:serve`. Документация http://localhost:3001/docs.
4. Для остановки контейнеров: `docker compose -f docker-compose.dev.yml down`. Данные остаются в именованном томе MongoDB.

Конфигурация обязательна: сервис остановится при отсутствии переменных подключения. Files пока продолжает работать в памяти. Blog использует PostgreSQL.

## PostgreSQL (задание 4.13)

1. В `apps/blog` создайте `.env` из `.env.example`. Установите собственные пароли для PostgreSQL и pgAdmin, заполните DATABASE_URL (формат `postgresql://USER:PASSWORD@localhost:5432/readme_blog`; специальные символы пароля кодируются в URL). Не коммитьте .env.
2. Из `apps/blog`: `docker compose -f docker-compose.dev.yml up -d`. После успешной проверки состояния контейнера pgAdmin доступен на http://localhost:8082.
3. Из корня `project`:

```sh
npm ci
npx nx run blog:db-validate
npx nx run blog:db-generate
npx nx run blog:db-migrate
npx nx run blog:db-fill
npx nx run blog:serve
```

Начальная миграция создаёт публикации, комментарии, лайки и ограничения целостности. Заполнение идемпотентно. `blog:db-reset` удаляет данные базы; используйте его только для локальной разработки. Примеры запросов находятся в `apps/blog/blog.http`.

## Валидация и авторизация (задание 5.5)

В `apps/users/.env` задайте два разных случайных секрета длиной минимум 32 символа: JWT_ACCESS_SECRET и JWT_REFRESH_SECRET. Access token действует 15 минут, refresh token — 7 дней. 
POST /api/users/login возвращает пару токенов; POST /api/users/refresh принимает refreshToken; GET /api/users/check требует заголовок Authorization: Bearer <accessToken>. Изменение пароля и подписок разрешено только владельцу профиля. Примеры — в Swagger.

GET /api/posts поддерживает page, limit (до 25), sort (date/likes/comments), authorId, type, tag и status. Фильтрация, сортировка и пагинация выполняются Prisma. Комментарии разбиваются на страницы по 50.

## RabbitMQ и почтовые уведомления (задание 6.7)

В `apps/notify` скопируйте .env.example в .env, задайте свои пароли, заполните RABBITMQ_URL (amqp://USER:PASSWORD@localhost:5672), NOTIFY_MONGO_URL (mongodb://USER:PASSWORD@localhost:27018/readme_notify?authSource=admin) и случайный NOTIFY_CRON_SECRET длиной от 32 символов. В .env сервисов users и blog задайте тот же RABBITMQ_URL и RABBITMQ_QUEUE. Не коммитьте .env.

Из apps/notify выполните `docker compose -f docker-compose.dev.yml up -d`; из project запустите `npx nx run notify:serve`, users и blog. События регистрации и публикации передаются через RabbitMQ, сохраняются в MongoDB и обрабатываются асинхронно. Интерфейс Mailpit: http://localhost:8025. Для запуска рассылки системным планировщиком отправьте POST на http://localhost:3004/api/notifications/send с заголовком X-Cron-Secret, равным настроенному секрету. Повторная рассылка уже отмеченных публикаций пропускается. При аварии между SMTP и фиксацией результата возможно повторное письмо; для production необходим outbox и распределённая блокировка.

## API Gateway (задание 7.5)

Единая точка входа — http://localhost:3000/api, OpenAPI — http://localhost:3000/docs. Запустите все сервисы, затем `npx nx run api-gateway:serve`. При необходимости скопируйте `apps/api-gateway/.env.example` в .env и измените адреса сервисов.

Для операций изменения публикаций, подписок, комментариев, лайков и загрузки файлов передавайте Authorization: Bearer <accessToken>. Gateway проверяет пользователя через users и не доверяет идентификатору автора из тела запроса. Лента подписок доступна по GET /api/posts/feed. GET /api/posts/:id агрегирует публикацию и данные автора.

POST /api/files принимает multipart/form-data с полем file (PNG/JPEG до 1 МБ); GET /api/files/:id возвращает метаданные, GET /api/files/:id/download — содержимое. Файлы хранятся в каталоге UPLOAD_DIR (по умолчанию uploads) и сохраняются после перезапуска. Проверяются размер и сигнатура файла; для production требуется полноценная проверка декодированного изображения. Не публикуйте внутренние HTTP-порты сервисов.

## Завершение основной функциональности (задание 8.23)

- Профиль пользователя агрегирует число опубликованных постов и подписчиков. Списки публикаций, лента и поиск включают информацию об авторах.
- Лента включает публикации подписок и самого пользователя. Репост сохраняет идентификаторы оригинала и автора; уникальный составной индекс предотвращает повторный репост.
- Поиск находит заголовки по отдельным словам без учёта регистра (не более 20 результатов).
- Дату публикации можно изменить через PATCH /api/posts/:id, передав publishedAt в ISO 8601.
- Для аватара сначала отправьте multipart/form-data на POST /api/users/avatar (до 500 КБ), затем используйте полученный avatarId при регистрации. Ссылка на фото публикации также проверяется через файловый сервис.
- Авторизованный пользователь может запустить рассылку POST /api/notifications/send через Gateway. Задайте NOTIFY_CRON_SECRET одинаковым в notify и api-gateway; в Gateway также укажите NOTIFY_URL.
- После обновления проекта примените миграцию Prisma: `npx nx run blog:db-migrate`. Если старые тестовые данные уже содержат повторные репосты, устраните дубликаты перед миграцией.

## Docker stage (необязательное задание 8.24)

Конфигурация подготовлена, но пока не проверена в Docker и на Ubuntu-сервере. Для локального stage-окружения установите Docker Engine и Docker Compose v2.20+. В корне `project` создайте .env.stage из .env.stage.example, заполните собственными паролями и разными случайными секретами. Укажите URL с паролями, закодированными для URL:

- DATABASE_URL: postgresql://USER:PASSWORD@postgres:5432/readme_blog
- RABBITMQ_URL: amqp://USER:PASSWORD@rabbitmq:5672
- NOTIFY_MONGO_URL: mongodb://USER:PASSWORD@notify-mongo:27017/readme_notify?authSource=admin

```sh
docker compose --env-file .env.stage -f docker-compose.stage.yml config --quiet
docker compose --env-file .env.stage -f docker-compose.stage.yml build
docker compose --env-file .env.stage -f docker-compose.stage.yml up -d
docker compose --env-file .env.stage -f docker-compose.stage.yml ps
curl -f http://localhost:3000/docs-json
```

Dockerfiles расположены в каталогах всех пяти сервисов. Для отдельного образа из корня: `docker build -f apps/users/dockerfile -t readme.users .`. Для разработки прежние внешние сервисы определены в docker-compose.dev.yml. Stage-композиция содержит все приложения и инфраструктуру; файлы docker-compose.stage.yml в каталогах приложений подключают общую композицию. Блог запускает миграции перед стартом.

На Ubuntu-сервере повторите команды после клонирования репозитория и создания локальной конфигурации. Доступ к Gateway и Mailpit открыт только на loopback; используйте SSH-туннель или отдельно настроенный HTTPS reverse proxy. Не открывайте порты баз, SMTP и RabbitMQ в Интернет. Mailpit предназначен для тестовых писем, не для production. Реальный деплой выполнен только после сборки и успешной проверки контейнеров на выбранной машине.
