Task 2 — Docker Compose Infrastructure
Описание проекта

Проект разворачивает инфраструктуру на Docker Compose, состоящую из Node.js приложения, Nginx, PostgreSQL и Redis.

Архитектура
Nginx — reverse proxy, принимает запросы на порту 8080.
Node.js — три реплики приложения.
PostgreSQL — база данных с постоянным хранением данных в именованном томе pg_data.
Redis — сервис кэширования.
Сети
frontend-net — соединяет Nginx и приложение.
backend-net — соединяет приложение, PostgreSQL и Redis.
Best practices и безопасность
PostgreSQL использует именованный том pg_data.
Пароль PostgreSQL передаётся через Docker Secrets.
Файл .env и настоящий пароль исключены из Git.
В репозитории хранится .env.example.
PostgreSQL и Redis не публикуют порты на хост.
Приложение запускается после проверки готовности PostgreSQL (healthcheck).
Nginx использует read-only конфигурацию.
Приложение запускается от непривилегированного пользователя node.
Для приложения используется отдельный Dockerfile из задания №1.
Запуск проекта
1. Подготовка

Создать рабочий файл .env на основе .env.example.

Создать файл secrets/db_password.txt с надёжным паролем PostgreSQL.

2. Сборка приложения
powershell
docker compose -f task-2/docker-compose.yaml --env-file task-2/.env build app

3. Запуск инфраструктуры
powershell
docker compose -f task-2/docker-compose.yaml --env-file task-2/.env up -d --scale app=3

4. Проверка контейнеров
powershell
docker ps


Ожидается шесть работающих контейнеров:

3 экземпляра приложения;
1 Nginx;
1 PostgreSQL;
1 Redis.
5. Проверка приложения
powershell
curl.exe -i http://localhost:8080


Ожидаемый результат: HTTP/1.1 200 OK.

Тестирование и сохранение результатов

Выполнены три запроса к Nginx с использованием Tee-Object:

powershell
curl.exe -i http://localhost:8080/ | Tee-Object -FilePath task-2/access.log

powershell
curl.exe -i http://localhost:8080/?request=2 | Tee-Object -FilePath task-2/access.log -Append

powershell
curl.exe -i http://localhost:8080/?request=3 | Tee-Object -FilePath task-2/access.log -Append


Все три запроса вернули HTTP 200 OK.

Результаты сохранены в access.log.

Проверка журнала:

powershell
Get-Content task-2/access.log

Остановка проекта
powershell
docker compose -f task-2/docker-compose.yaml --env-file task-2/.env down


Для остановки с удалением томов:

powershell
docker compose -f task-2/docker-compose.yaml --env-file task-2/.env down -v


Внимание: команда с -v удаляет данные PostgreSQL.

Примечание

PostgreSQL и Redis развёрнуты и подключены к backend-сети. Исходное Echo Node.js приложение пока не выполняет запросы к этим сервисам.