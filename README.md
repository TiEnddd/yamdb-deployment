# YaMDb · Развёртывание REST API

Учебный командный проект. Пользователи оставляют отзывы о произведениях и выставляют оценки. Этот репозиторий показывает, как устроены контейнеры и автоматизация доставки приложения.

## Как проходит запрос

[Nginx](infra/nginx/default.conf) принимает HTTP-запрос на порту 80 и передаёт запросы к API сервису web. Django работает с PostgreSQL через внутреннюю сеть Compose. Nginx и web используют общие тома для статики и загруженных файлов.

## Локальный запуск

Нужны Docker с Compose и свободный порт 80. [Compose](infra/docker-compose.yaml) ожидает образ tienddd/yamdb:latest. Для локальной проверки соберите его из исходников.

~~~bash
git clone https://github.com/TiEnddd/yamdb-deployment.git
cd yamdb-deployment
docker build -t tienddd/yamdb:latest ./api_yamdb
cd infra
~~~

Создайте локальный файл .env в каталоге infra. Замените оба значения CHANGE_ME разными случайными строками. Не добавляйте файл в Git.

~~~dotenv
DB_ENGINE=django.db.backends.postgresql
DB_NAME=postgres
POSTGRES_USER=postgres
POSTGRES_PASSWORD=CHANGE_ME
DB_HOST=db
DB_PORT=5432
SECRET_KEY=CHANGE_ME
~~~

~~~bash
docker compose up -d db
docker compose exec db pg_isready -U postgres
~~~

Когда PostgreSQL ответит «accepting connections», запустите приложение.

~~~bash
docker compose up -d web nginx
docker compose exec web python manage.py migrate
docker compose exec web python manage.py collectstatic --noinput
curl -i http://localhost/api/v1/titles/
~~~

[Документация API](http://localhost/redoc/) · [Код приложения](api_yamdb/)

## Диагностика

- При ошибке 502 проверьте состояние web и журнал прокси командой `docker compose logs --tail=80 web nginx`.
- Если Django не видит базу, проверьте готовность PostgreSQL и значение DB_HOST. Из контейнера база доступна по имени db.
- Для остановки используйте `docker compose stop`. PostgreSQL использует анонимный том. Перед пересозданием контейнеров сохраните резервную копию данных.

## CI/CD

[Workflow](.github/workflows/yamdb_workflow.yml) описывает проверку flake8 и pytest, публикацию образа в Docker Hub, деплой по SSH из master и уведомление в Telegram.

Перед использованием на сервере согласуйте имя образа. Workflow публикует api_yamdb:latest в пространстве пользователя Docker Hub, а Compose запрашивает tienddd/yamdb:latest. Текущая конфигурация не гарантирует доставку новой сборки. Версии компонентов учебные, работоспособность внешнего сервера не подтверждена.
