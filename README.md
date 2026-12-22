<h3 align="left">· Backend Developer | Go / Python</h3>

**Telegram** [@jhornes](https://t.me/jhornes) · **Email** [gorlomak@gmail.com](mailto:gorlomak@gmail.com) · **Сайт** [lovez-hub.github.io](https://lovez-hub.github.io/ru/)

## Обо мне

Разрабатываю бэкенд на **Go и Python**. Проектирую API и настраиваю обмен событиями между сервисами. Особенно интересуюсь производительностью PostgreSQL и конкурентным доступом к данным.

## Технологический стек

<p>
  <img alt="Go" src="https://img.shields.io/badge/Go-007D9C?logo=go&amp;logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&amp;logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-007F73?logo=fastapi&amp;logoColor=white">
  <img alt="gRPC" src="https://img.shields.io/badge/gRPC-244C5A">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&amp;logoColor=white">
  <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-276C3A?logo=mongodb&amp;logoColor=white">
  <img alt="Redis" src="https://img.shields.io/badge/Redis-B9261C?logo=redis&amp;logoColor=white">
  <img alt="Kafka" src="https://img.shields.io/badge/Kafka-231F20?logo=apachekafka&amp;logoColor=white">
  <img alt="RabbitMQ" src="https://img.shields.io/badge/RabbitMQ-C54100?logo=rabbitmq&amp;logoColor=white">
  <img alt="ClickHouse" src="https://img.shields.io/badge/ClickHouse-292929?logo=clickhouse&amp;logoColor=FFCC01">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-0969C3?logo=docker&amp;logoColor=white">
  <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&amp;logoColor=white">
</p>

## Проекты

### [TxDiff](https://github.com/lovez-hub/txDiff) · Сверка транзакций

Сервис сверяет заказы, платежи, банковскую выписку и начисления кредитов. В [тестовом отчёте](https://lovez-hub.github.io/ru/#txdiff-project) итог за день сошёлся, хотя по заказу `A-41` начислили **200 кредитов вместо 100**, а по `B-42` не начислили ни одного.

Вынес импорт CSV в Celery. В [интеграционном тесте](https://github.com/lovez-hub/txDiff/blob/main/tests/jobs/test_delivery.py#L24-L57) RabbitMQ дважды доставил одно задание. Условный `UPDATE` в PostgreSQL позволил только одному воркеру начать импорт.

`Python` · `FastAPI` · `PostgreSQL` · `Celery` · `RabbitMQ`

### [ShelfFlow](https://github.com/lovez-hub/shelfFlow) · Приёмка товаров · [Демо с главами](https://lovez-hub.github.io/projects/shelfflow/)

Сотрудник магазина может заполнить форму без сети. Когда связь вернётся, сервер проверит ответы по той версии формы, которую видел сотрудник, даже если менеджер успел изменить поля.

Добавил составные индексы в PostgreSQL. В [локальном тесте](https://github.com/lovez-hub/shelfFlow/blob/main/docs/performance/README.md) на 100 000 записей с 10 одновременными читателями p95 загрузки первой страницы журнала магазина снизился **со 105,5 до 2,8 мс**.

`Go` · `Python` · `FastAPI` · `MongoDB` · `PostgreSQL`

### [Prosvet](https://github.com/lovez-hub/booking-service) · Бронирование переговорных

Защитил слоты от двойного бронирования частичным уникальным индексом PostgreSQL. Настроил отправку событий в Kafka через transactional outbox. В [интеграционном тесте](https://github.com/lovez-hub/booking-service/blob/main/services/booking/e2e/idempotency_test.go#L25-L39) восемь одновременных запросов с одним ключом создают одну бронь и одно событие.

`Go` · `PostgreSQL` · `Redis` · `Kafka` · `ClickHouse`

## Хакатоны

### [Smart Credit](https://github.com/alfabank-hackathon-2026/smart-credit) · Финал AlfaHack 2026

Вместе с коллегой спроектировал [сервис аутентификации на Go](https://github.com/alfabank-hackathon-2026/smart-credit/tree/main/services/auth) с JWT и отзывом сессий в PostgreSQL. [Настроил лимит попыток входа для каждого клиента за прокси](https://github.com/alfabank-hackathon-2026/smart-credit/commit/a9ff84e758baef0dd4208f81fae5811cdf49e8c9) и [ограничил частоту обновления JWKS при неизвестном `kid`](https://github.com/alfabank-hackathon-2026/smart-credit/commit/4f8e64a301a695955e1c331ece36a24d79aadd1e).

Доработал [ИИ-помощника на Python](https://github.com/alfabank-hackathon-2026/smart-credit/tree/main/ml/assistant). Сумму, ставку и срок кредита для бизнеса он берёт из предложения банка.

[Исправил обработчик Kafka](https://github.com/alfabank-hackathon-2026/smart-credit/commit/4e9597d97bfab9879895002289d9e1d7c6fa6e01), который зацикливался на устаревшем событии и мешал читать следующие сообщения. Добавил [интеграционный тест](https://github.com/alfabank-hackathon-2026/smart-credit/blob/main/services/client-service/internal/origination/counteroffer_kafka_integration_test.go) на этот случай.

`Go` · `Python` · `gRPC` · `JWT` · `PostgreSQL` · `Kafka`

### [Marketplace Price Search](https://github.com/crustaceano/NullPointerMarketSearchLine) · TenderHack 2026

С командой сделали [параллельный поиск](https://github.com/crustaceano/NullPointerMarketSearchLine/blob/main/backend/internal/handlers/search.go#L59) по Ozon, Wildberries и Яндекс Маркету. Если одна площадка не отвечает, покупатель всё равно видит предложения остальных. В [скрипт запуска](https://github.com/crustaceano/NullPointerMarketSearchLine/commit/540a7f069392f5f1eb3676dc496594e5c9606150) добавил создание виртуального окружения Python и установку зависимостей.

`Go` · `net/http` · `goquery` · `context`

### [Flow Note / WikiLive](https://github.com/SIniutin/flow-note/tree/dev/services/api-gateway) · МТС True Tech Hack 2026

Доработал API Gateway на Go для совместного редактора документов. Шлюз проверяет JWT и направляет REST-запросы к gRPC-сервисам. [Исправил проверку доступа](https://github.com/SIniutin/flow-note/commit/eda25da9da7eedf8cca125f3d087cbbeb45dc6a5) для маршрутов с параметрами `pageId` и `page_id`.

`Go` · `gRPC` · `Protobuf` · `REST` · `JWT` · `Redis`

## Мобильные приложения

- [Prism](https://github.com/lovez-hub/prism_app) — iOS-демо на Flutter и BLoC. Реализовал отмену генерации и дневной лимит. Генерация изображений и подписка работают в деморежиме.

## Учебные проекты

- [GitFame](https://github.com/lovez-hub/gitfame) — утилита на Go для подсчёта строк, коммитов и файлов по авторам в выбранной версии репозитория.
- [DistBuild](https://github.com/lovez-hub/distbuild) — система распределённой сборки на Go. Координатор планирует задачи с учётом зависимостей, воркеры обмениваются артефактами по HTTP.
- [Car Dealership](https://github.com/lovez-hub/car-dealership) — сервисы заказов и склада на Java и Spring Boot. Обмен событиями через Kafka, запросы к складу по gRPC.
- [C# OOP](https://github.com/lovez-hub/itmo-oop) — пять проектов, включая файловый менеджер и API банкомата на ASP.NET Core.
- [ITMOScript](https://github.com/lovez-hub/itmoscript) — интерпретатор на C++ с функциями, списками и вложенными областями видимости.
- **C++ Libraries** — [Task Scheduler](https://github.com/lovez-hub/task-scheduler) для вычислений с графом зависимостей, контейнер [Unrolled List](https://github.com/lovez-hub/unrolled-list) и [Data Pipelines](https://github.com/lovez-hub/data-pipelines) для обработки данных.
- **Machine Learning** — в [Steam MLP](https://github.com/lovez-hub/steam-mlp) реализовал перцептрон на NumPy для классификации игр Steam. В [Sprite Generation](https://github.com/lovez-hub/sprite-generation) обучил VAE и DCGAN на PyTorch генерировать спрайты.
- [Larn](https://github.com/lovez-hub/larn) и [Ceramic](https://github.com/lovez-hub/ceramic-catalog) — планировщик задач и каталог керамики на React и TypeScript.

[Все репозитории →](https://github.com/lovez-hub?tab=repositories)
