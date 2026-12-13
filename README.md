![Иван Матвеев — Frontend-разработчик](./assets/profile.svg)

Разрабатываю интерфейсы на **Angular и TypeScript**. В моих проектах можно найти книги по автору, сравнить население городов и собрать свою кинотеку. Для двух версий кинотеки я использовал разные подходы к управлению состоянием — Angular Signals и React Hooks.

**[Telegram](https://t.me/estheticmadness) · [Написать на почту](mailto:berkut89@list.ru)**

## Избранные проекты

| Проект | Что можно посмотреть в коде |
| :--- | :--- |
| [Open Library](https://github.com/s1ick/Open-Library) | Поиск книг по автору, обложки и карточки из Open Library API. Angular, RxJS и Material. |
| [CrossLife](https://github.com/s1ick/crosslife) | Сравнение двух групп городов. Выбор из списка, график населения и экспорт отчёта в PDF. |
| [SoftArtel](https://github.com/s1ick/softArtel) | Интерфейс для работы с задачами. Карточки показывают продукт, исполнителя и ход согласования. |

## Одна кинотека, две реализации

Оба приложения ищут фильмы через OMDb и сохраняют избранное в Firebase. Вот с чего можно начать сравнение исходников.

| | Angular | React |
| :--- | :--- | :--- |
| Приложение | [Movie Database](https://github.com/s1ick/theMovieDatabaseAngular) | [Movie Finder](https://github.com/s1ick/theMovieDatabase) |
| Поиск | [Компонент и сервис](https://github.com/s1ick/theMovieDatabaseAngular/blob/main/src/app/components/home/home.ts) | [Запрос в Home](https://github.com/s1ick/theMovieDatabase/blob/main/src/pages/Home.tsx) |
| Рекомендации | [RecommendationsService](https://github.com/s1ick/theMovieDatabaseAngular/blob/main/src/app/services/recommendations.ts) | [useRecommendations](https://github.com/s1ick/theMovieDatabase/blob/main/src/hooks/useRecommendations.ts) |
