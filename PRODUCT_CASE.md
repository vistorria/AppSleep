# AppSleep — Product Case

🇬🇧 English · [🇷🇺 Русский](#-русская-версия)

*A personal product project: from a notebook habit to a working mobile web app. This is an honest account of how the product was shaped. There was no market research, no user interviews and no metrics, and none are claimed.*

---

## 1. Background

I wanted a clear picture of how my days actually go. Before the app, I drew a day timeline by hand in a notebook. The format worked, but the habit was fragile.

## 2. Problem

When a sleep schedule becomes irregular, it is hard to tell how much you really slept, when, and in how many pieces. The same applies to the rest of the day: it often feels like something was done, but it is unclear where the hours went — or, for example, how long a "short" scroll through social media really took.

Usual charts did not fit what I needed. A day is not a set of unrelated numbers, it is **a continuous line, like a marathon**. I wanted to see it as segments.

## 3. Personal Motivation

The app was built first of all for myself, to solve a concrete everyday need. Publishing it on GitHub came later, as a way to keep the result and to show it as an example of building a digital product.

## 4. Product Vision

A phone app where recording takes a few seconds and the result is one clear line for the day: how long each part lasted, what overlapped, what was left unfilled.

## 5. Target Audience

The product was made for one user — me. It could also be useful for people who want to understand their daily rhythm or notice where their time goes. **This has not been validated:** nobody else has tried the app yet.

## 6. Product Scope (version 1)

- Log sleep and wakefulness; add "Reels" and custom activities.
- Show the day as a timeline with daily statistics.
- Edit and delete records.
- History of previous days.

## 7. MVP Strategy

Starting with a single-file, local-only app was a reasonable choice for a personal tool:

- it could be built and used quickly;
- it needs no server, accounts or maintenance;
- real daily use is the fastest way to see what is missing.

I did not try to build "a platform". I first needed the core loop to work: log → see the day.

## 8. Prioritization

1. **Core:** the timeline and quick entry from a phone.
2. **Trust in the data:** preview before saving, overlap checks, filling gaps.
3. **Usefulness:** daily statistics and history.
4. **Safety of the data (version 2):** manual backup, since records live only in the browser.

Left out on purpose: accounts, sync, notifications, analytics across weeks.

## 9. Product Decisions

| Decision | Why |
|---|---|
| Timeline instead of charts | A day is a line; segments show where time goes |
| Phone-first, quick "now" entry | Logging must be easier than a paper notebook |
| Preview and confirmation before saving | The user can verify how the app understood the entry |
| Overlaps are blocked, not auto-fixed | Records are never silently changed |
| Unfilled time shown as its own segment | Makes missing data visible and easy to fill |
| Day boundary was fixed at 10:00 in the first test version, then adjusted to the records | A long sleep should not be split between two days |
| No backend, one HTML file | Keeps the personal MVP simple and private |
| Manual backup added in version 2 | Addresses the main weakness of local storage |

Early test choices (such as the 10:00 start of the day and the "Reels" category) were deliberately treated as a first version, not as final answers.

## 10. User Experience

- Main screen: today's timeline, the current activity and a large "Add" button.
- Adding: pick an activity, then "now" or a manual time.
- Draft preview: the timeline is shown before saving, with clear error messages.
- Tap a segment to edit or delete; tap a gap to fill it.
- Light and dark themes follow the device; the app can sit on the iPhone home screen and open full-screen.

## 11. Current Solution

A working single-file web app (HTML, CSS, JavaScript) with the features above, in two versions so far. It runs in the browser, stores data locally, and is published for a demo at [vistorria.github.io/AppSleep](https://vistorria.github.io/AppSleep/). Screenshots are in the [README](README.md).

## 12. Limitations

- Russian-language interface only.
- Data stays on one device; backup is manual.
- No offline guarantee or custom app icon; it is not a full PWA.
- Day-by-day view only; no weekly or monthly analysis.
- Used by one person for a short time; no feedback from other users.
- No automated tests.

## 13. Learnings

These are early observations, since the app has been in use for a short time:

- A personal need gives very concrete requirements, but those requirements still have to be checked in real use.
- Early assumptions (the fixed day start, the choice of built-in categories) turned out to be provisional and were worth revisiting.
- Storing data only in the browser is simple, but it makes the product fragile; backup is a necessary part of even a small MVP.
- Showing the user a preview and clear errors builds trust in the data.

## 14. Future Opportunities

*Hypotheses, not plans or commitments.*

- English interface.
- Weekly overview.
- App icon and offline support.
- Reminders and optional sync.
- Checking with other users whether the timeline idea is useful to them.

---

# 🇷🇺 Русская версия

[🇬🇧 English](#appsleep--product-case) · 🇷🇺 Русский

# AppSleep — Product Case

*Личный продуктовый проект: от привычки вести тетрадь до работающего мобильного веб-приложения. Это честный рассказ о том, как формировался продукт. Исследований рынка, интервью с пользователями и метрик не было, и они не заявляются.*

---

## 1. Background / Предыстория

Мне хотелось ясно видеть, как на самом деле проходят мои дни. До приложения я рисовала шкалу суток вручную в тетради. Формат работал, но привычка держалась плохо.

## 2. Problem / Проблема

Когда режим сна сбивается, трудно понять, сколько ты на самом деле спала, когда и сколькими кусками. То же с остальным днём: кажется, что что-то сделано, но непонятно, куда ушли часы, или, например, сколько на самом деле длилась «короткая» прокрутка соцсетей.

Обычные графики не подходили. Сутки — это не набор несвязанных цифр, а **непрерывная линия, как марафон**. Хотелось видеть их отрезками.

## 3. Personal Motivation / Личная мотивация

Приложение создавалось прежде всего для себя, чтобы решить конкретную бытовую задачу. Публикация на GitHub появилась позже, чтобы сохранить результат и показывать его как пример создания цифрового продукта.

## 4. Product Vision / Видение продукта

Приложение на телефоне, где запись занимает несколько секунд, а результат — одна понятная линия суток: сколько длился каждый отрезок, что пересеклось, что осталось незаполненным.

## 5. Target Audience / Аудитория

Продукт сделан для одного пользователя — для меня. Он может пригодиться и тем, кто хочет понять свой ритм дня или увидеть, куда уходит время. **Это не проверено:** другие люди приложение пока не пробовали.

## 6. Product Scope / Состав первой версии

- Запись сна и бодрствования; «Reels» и свои активности.
- Сутки на шкале со статистикой.
- Изменение и удаление записей.
- История прошлых суток.

## 7. MVP Strategy / Стратегия MVP

Начать с одного файла и локального хранения было разумно для личного инструмента:

- его можно быстро сделать и сразу использовать;
- не нужны сервер, аккаунты и поддержка;
- реальное ежедневное использование быстрее всего показывает, чего не хватает.

Я не пыталась сделать «платформу». Сначала нужно было, чтобы работал основной цикл: записал — увидел день.

## 8. Prioritization / Приоритеты

1. **Ядро:** шкала суток и быстрая запись с телефона.
2. **Доверие к данным:** предпросмотр перед сохранением, проверка пересечений, заполнение пропусков.
3. **Польза:** статистика суток и история.
4. **Сохранность данных (версия 2):** резервная копия вручную, так как записи живут только в браузере.

Сознательно не вошло: аккаунты, синхронизация, уведомления, аналитика по неделям.

## 9. Product Decisions / Продуктовые решения

| Решение | Почему |
|---|---|
| Шкала вместо графиков | Сутки — линия; отрезки показывают, куда уходит время |
| Телефон прежде всего, быстрая запись «сейчас» | Запись должна быть проще бумажной тетради |
| Предпросмотр и подтверждение перед сохранением | Можно проверить, как приложение поняло запись |
| Пересечения блокируются, а не исправляются автоматически | Записи никогда не меняются молча |
| Незаполненное время — отдельный отрезок | Пропуски видны и легко заполняются |
| Граница суток в тестовой версии была 10:00, затем подстроена под записи | Длинный сон не должен делиться между двумя днями |
| Без backend, один HTML-файл | Личный MVP остаётся простым и приватным |
| Резервная копия вручную во второй версии | Закрывает главное слабое место локального хранения |

Ранние тестовые решения (старт суток в 10:00, категория «Reels») сознательно считались первой версией, а не окончательным ответом.

## 10. User Experience / Пользовательский опыт

- Главный экран: шкала сегодняшнего дня, текущая активность и крупная кнопка «Добавить».
- Добавление: выбрать активность, затем «сейчас» или время вручную.
- Предпросмотр: шкала показывается до сохранения, ошибки объясняются понятным текстом.
- Нажатие на отрезок — изменить или удалить; нажатие на пропуск — заполнить.
- Светлая и тёмная темы следуют настройкам устройства; приложение можно поставить на главный экран iPhone и открывать на весь экран.

## 11. Current Solution / Что получилось

Работающее веб-приложение в одном файле (HTML, CSS, JavaScript) с перечисленными возможностями, уже в двух версиях. Оно работает в браузере, хранит данные локально и опубликовано для демонстрации: [vistorria.github.io/AppSleep](https://vistorria.github.io/AppSleep/). Скриншоты — в [README](README.md).

## 12. Limitations / Ограничения

- Интерфейс только на русском.
- Данные на одном устройстве; резервная копия вручную.
- Нет гарантии работы офлайн и собственной иконки; это не полноценное PWA.
- Только обзор по дням, без недельного и месячного анализа.
- Пользуется один человек и недолго; отзывов других людей нет.
- Автоматических тестов нет.

## 13. Learnings / Чему научилась

Это ранние наблюдения, так как приложение используется недолго:

- Личная потребность даёт очень конкретные требования, но их всё равно нужно проверять в реальном использовании.
- Ранние допущения (фиксированное начало суток, выбор встроенных категорий) оказались временными, и к ним стоило вернуться.
- Хранение только в браузере просто, но делает продукт хрупким; резервная копия нужна даже маленькому MVP.
- Предпросмотр и понятные ошибки повышают доверие к данным.

## 14. Future Opportunities / Возможные направления

*Гипотезы, а не планы и не обязательства.*

- Английский интерфейс.
- Недельный обзор.
- Иконка приложения и офлайн-режим.
- Напоминания и необязательная синхронизация.
- Проверить с другими людьми, полезна ли им идея шкалы суток.
