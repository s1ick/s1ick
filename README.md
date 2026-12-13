![Иван Матвеев — Frontend-разработчик](./assets/profile.svg)

Пишу интерфейсы на **Angular, React и TypeScript**. В этих проектах я работаю с поиском, визуализацией данных и синхронизацией пользовательских коллекций. Одну и ту же кинотеку реализовал дважды, чтобы сравнить Angular Signals и React Hooks.

**[Telegram](https://t.me/estheticmadness) · [Написать на почту](mailto:berkut89@list.ru)**

## Избранные проекты

| Проект | Что попробовать | Как это устроено |
| :--- | :--- | :--- |
| [Open Library](https://github.com/s1ick/Open-Library) | Найти книги по автору и сохранить подборку в браузере | [Отмена запросов через RxJS](https://github.com/s1ick/Open-Library/blob/master/src/app/books.service.ts) |
| [CrossLife](https://github.com/s1ick/crosslife) | Сравнить население городов и скачать график в PDF | [Формирование отчёта](https://github.com/s1ick/crosslife/blob/main/src/app/pages/home/report.ts) |
| [SoftArtel](https://github.com/s1ick/softArtel) | Отобрать задачи по продукту и типу, посмотреть очередь работы | [Фильтры на Angular Signals](https://github.com/s1ick/softArtel/blob/main/src/app/services/task.service.ts) |

## Одна кинотека, две реализации

Обе версии запускаются без ключей на локальной подборке фильмов. Можно добавить фильм в избранное, получить рекомендации и выгрузить список в CSV. С подключёнными OMDb и Firebase доступны поиск по каталогу и сохранение избранного в аккаунте.

| | Angular | React |
| :--- | :--- | :--- |
| Приложение | [Movie Database](https://github.com/s1ick/theMovieDatabaseAngular) | [Movie Finder](https://github.com/s1ick/theMovieDatabase) |
| Поиск | [MovieService](https://github.com/s1ick/theMovieDatabaseAngular/blob/main/src/app/services/movie.ts) | [Модуль каталога](https://github.com/s1ick/theMovieDatabase/blob/main/src/catalog.ts) |
| Рекомендации | [RecommendationsService](https://github.com/s1ick/theMovieDatabaseAngular/blob/main/src/app/services/recommendations.ts) | [useRecommendations](https://github.com/s1ick/theMovieDatabase/blob/main/src/hooks/useRecommendations.ts) |
| Проверка в Chromium | [Сценарий Angular](https://github.com/s1ick/theMovieDatabaseAngular/blob/main/e2e/smoke.cjs) | [Сценарий React](https://github.com/s1ick/theMovieDatabase/blob/main/e2e/smoke.cjs) |

## Запуск проектов

Во всех пяти приложениях зависимости устанавливаются через `npm ci`. Команда `npm start` запускает локальный сервер, а `npm run build` собирает production-версию. В README каждого проекта есть инструкция для браузерного теста на Playwright.
