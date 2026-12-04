# AppSleep

**A simple day-timeline tracker: see where your sleep and your time actually go.**

![Status: MVP](https://img.shields.io/badge/status-MVP-orange)
![Single file](https://img.shields.io/badge/app-single%20HTML%20file-blue)
![No backend](https://img.shields.io/badge/backend-none-lightgrey)
![Interface: Russian](https://img.shields.io/badge/interface-Russian-red)

🇬🇧 English · [🇷🇺 Русский](#-русская-версия)

**▶ Try it:** [vistorria.github.io/AppSleep](https://vistorria.github.io/AppSleep/)
*(best on a phone; the interface is in Russian)*

---

## What it is

AppSleep shows a day as **one horizontal line made of segments** — sleep, wakefulness, and anything else you choose to log. Instead of abstract charts, you see the day the way it actually went, and how long each part lasted.

It started as a personal tool. When your sleep schedule gets irregular, it is hard to tell how much you really slept and when. Logging it on a timeline makes that visible at a glance.

> **Language note:** the interface is currently **Russian only**. The documentation is bilingual; the app itself is not localised.

## Why a timeline

- A day is a continuous line, not a set of unrelated numbers. Segments make it easy to see where time went.
- Logging has to be fast. The app is meant to be used on a phone, in a few taps, at the moment something happens — faster than opening a paper notebook.
- Before the app, the same kind of timeline was kept by hand in a notebook. The app keeps the idea and removes the friction.

## Features (implemented)

- **Activities:** Sleep, Wakefulness, "Reels scrolling", and your own custom activities with a name.
- **Emotions:** log emotions (e.g. Anger, Anxiety) tied to a specific time, separately or together with an activity.
- **Quick entry:** start an activity "now" in one tap, or enter start and end times manually. An empty end time means the period is still going.
- **Automatic closing:** starting a new open period closes the previous open one.
- **Draft preview:** before anything is saved, the app shows a preview of the day's timeline and asks you to confirm it.
- **Validation:** no future times, the end must be after the start, and overlapping records are blocked with a clear message (records are never changed silently).
- **Gaps:** unfilled time is shown as a separate "Не заполнено" ("Not filled") segment; tap it to fill the gap.
- **Edit & delete:** tap any segment to change or delete it.
- **Daily statistics:** total sleep, total wakefulness, number of sleep periods, and the length of each sleep period.
- **Smart day boundary:** a day is counted around 10:00, but its boundary shifts to the nearest start or end of a record that crosses it (by up to 11 hours), so one long sleep is not cut in two.
- **History:** every previous day as its own timeline.
- **Stable colours** for custom activities.
- **Light and dark theme** that follow the device setting.
- **Manual backup:** export your records to a JSON file and import them back (at the bottom of the History screen).

## Screenshots

<table>
  <tr>
    <td align="center"><img src="screenshots/01-home.png" width="200" alt="Home screen with the day timeline and statistics"><br><sub><b>1. Today</b><br>Timeline, legend, daily stats</sub></td>
    <td align="center"><img src="screenshots/02-segment.png" width="200" alt="Segment details with Edit and Delete"><br><sub><b>2. Segment</b><br>Tap to edit or delete</sub></td>
    <td align="center"><img src="screenshots/03-add.png" width="200" alt="Add screen with activity chips and time selection"><br><sub><b>3. Add</b><br>Pick an activity and time</sub></td>
    <td align="center"><img src="screenshots/04-preview.png" width="200" alt="Draft preview of the day before saving"><br><sub><b>4. Preview</b><br>Check before saving</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/05-conflict.png" width="200" alt="Overlap error shown in the preview"><br><sub><b>5. Overlap check</b><br>Conflicts block saving</sub></td>
    <td align="center"><img src="screenshots/06-history.png" width="200" alt="History screen with several days"><br><sub><b>6. History</b><br>Each day on its own line</sub></td>
    <td align="center"><img src="screenshots/07-home-light.png" width="200" alt="Home screen in light theme"><br><sub><b>7. Light theme</b><br>Follows system setting</sub></td>
    <td></td>
  </tr>
</table>

## Try it

**In a browser:** open [vistorria.github.io/AppSleep](https://vistorria.github.io/AppSleep/).

**As a home-screen app (iPhone):** open the link in Safari → **Share** → **Add to Home Screen**. The page then opens full-screen, without the browser address bar. Other mobile browsers offer a similar "Add to Home screen" option.

**Locally:** download `index.html` and open it in any modern browser. No installation or build step is needed.

> AppSleep is a regular web app with a home-screen shortcut. It is **not** a full Progressive Web App (no offline caching or custom app icon yet).

## Your data

- Records are stored **only in your browser** (`localStorage`) on the device you use. There is no server, no account, and nothing is sent anywhere.
- Data is tied to the address of the page. Another browser, device or web address starts with an empty history.
- Clearing browser data or removing the app can delete your records. Use **Backup** (History → bottom of the screen) to save a file.
- Only import backup files you created yourself.

## Tech

- One self-contained `index.html`: plain HTML, CSS and JavaScript.
- No frameworks, no external libraries, fonts or network requests.
- Storage: browser `localStorage`. Backup: JSON file via the system share sheet when available, otherwise a regular download.
- Responsive layout for phones; respects safe areas on iPhone.

## Known limitations

- Russian-language interface only.
- Data lives on one device; no sync between devices.
- Backup is manual; there are no automatic backups or reminders.
- No offline guarantee (no service worker) and no custom app icon.
- The "Wakefulness" statistic counts only records of the Wakefulness type; Reels and custom activities are shown on the timeline but not summed there.
- No weekly or monthly overview, only day-by-day.
- No automated tests; the app has been used and checked by hand.

## Roadmap

*Not a commitment — just realistic directions. Nothing below is implemented yet.*

**Possible improvements**
- English interface.
- Weekly overview of sleep and activities.
- App icon and offline support for a smoother home-screen experience.

**Ideas for later**
- Reminders to log an activity.
- Optional sync between devices.
- More built-in activity types.

## Status

**MVP / personal project.** The app is used by its author and has not been tested with other users. No usage figures or feedback are claimed.

## Author

Created, designed and maintained by **[@vistorria](https://github.com/vistorria)** as an independent product project. For the story behind the product and the decisions made along the way, see [PRODUCT_CASE.md](PRODUCT_CASE.md).

Feedback and ideas are welcome via [Issues](https://github.com/vistorria/AppSleep/issues).

---

# 🇷🇺 Русская версия

[🇬🇧 English](#appsleep) · 🇷🇺 Русский

# AppSleep

**Простой трекер суток на шкале: видно, куда на самом деле уходят сон и время.**

**▶ Попробовать:** [vistorria.github.io/AppSleep](https://vistorria.github.io/AppSleep/)
*(лучше всего открывать на телефоне)*

---

## Что это

AppSleep показывает сутки как **одну горизонтальную линию из отрезков**: сон, бодрствование и всё остальное, что ты решила записать. Вместо отвлечённых графиков ты видишь день таким, каким он был, и сколько длился каждый отрезок.

Приложение появилось как личный инструмент. Когда режим сна сбивается, трудно понять, сколько и когда ты на самом деле спала. Запись на шкале делает это видимым с одного взгляда.

## Почему именно шкала

- Сутки — это непрерывная линия, а не набор несвязанных цифр. По отрезкам легко увидеть, куда ушло время.
- Запись должна быть быстрой. Приложение рассчитано на телефон: несколько нажатий в момент события. Это проще, чем открывать бумажную тетрадь.
- До приложения такую шкалу вели вручную в тетради. Приложение сохраняет идею и убирает неудобство.

## Возможности (реализованы)

- **Активности:** «Сон», «Бодрствование», «Залипание в Reels» и свои активности с названием.
- **Эмоции:** фиксация эмоций (например, «Злость», «Тревога») с привязкой ко времени — отдельно или вместе с активностью.
- **Быстрая запись:** начать «сейчас» в одно нажатие или указать начало и конец вручную. Пустой конец означает, что период ещё идёт.
- **Автоматическое закрытие:** новый открытый период закрывает предыдущий открытый.
- **Предпросмотр:** перед сохранением приложение показывает черновик шкалы суток и просит подтвердить.
- **Проверки:** нет времени из будущего, конец позже начала, пересечения записей блокируют сохранение с понятным сообщением (записи не меняются молча).
- **Пропуски:** незаполненное время показано отдельным отрезком «Не заполнено»; по нему можно нажать и заполнить.
- **Изменение и удаление:** нажатие на отрезок открывает «Изменить» и «Удалить».
- **Статистика суток:** общий сон, общее бодрствование, число периодов сна и длительность каждого.
- **Умная граница суток:** сутки считаются около 10:00, но граница сдвигается к началу или концу записи, которая через неё проходит (не более чем на 11 часов), чтобы длинный сон не разрезался на два дня.
- **История:** каждые прошедшие сутки на своей шкале.
- **Постоянные цвета** для своих активностей.
- **Светлая и тёмная тема** по настройкам устройства.
- **Резервная копия вручную:** экспорт записей в JSON-файл и загрузка обратно (внизу экрана «История»).

## Скриншоты

<table>
  <tr>
    <td align="center"><img src="screenshots/01-home.png" width="200" alt="Главный экран: шкала суток и статистика"><br><sub><b>1. Сегодня</b><br>Шкала, легенда, статистика</sub></td>
    <td align="center"><img src="screenshots/02-segment.png" width="200" alt="Окно отрезка с кнопками Изменить и Удалить"><br><sub><b>2. Отрезок</b><br>Нажми, чтобы изменить или удалить</sub></td>
    <td align="center"><img src="screenshots/03-add.png" width="200" alt="Экран добавления: выбор активности и времени"><br><sub><b>3. Добавить</b><br>Активность и время</sub></td>
    <td align="center"><img src="screenshots/04-preview.png" width="200" alt="Предпросмотр суток перед сохранением"><br><sub><b>4. Предпросмотр</b><br>Проверка до сохранения</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/05-conflict.png" width="200" alt="Ошибка пересечения записей"><br><sub><b>5. Проверка пересечений</b><br>Конфликт блокирует сохранение</sub></td>
    <td align="center"><img src="screenshots/06-history.png" width="200" alt="История: несколько суток"><br><sub><b>6. История</b><br>Каждые сутки на своей шкале</sub></td>
    <td align="center"><img src="screenshots/07-home-light.png" width="200" alt="Главный экран в светлой теме"><br><sub><b>7. Светлая тема</b><br>По настройке устройства</sub></td>
    <td></td>
  </tr>
</table>

## Как попробовать

**В браузере:** открой [vistorria.github.io/AppSleep](https://vistorria.github.io/AppSleep/).

**Как приложение на главном экране (iPhone):** открой ссылку в Safari → **Поделиться** → **На экран «Домой»**. Страница будет открываться на весь экран, без адресной строки. В других мобильных браузерах есть похожая функция.

**Локально:** скачай `index.html` и открой в любом современном браузере. Установка и сборка не нужны.

> AppSleep — обычное веб-приложение с ярлыком на главном экране. Это **не** полноценное PWA: пока нет офлайн-кеширования и собственной иконки.

## Твои данные

- Записи хранятся **только в браузере** (`localStorage`) на твоём устройстве. Нет сервера и аккаунтов, ничего никуда не отправляется.
- Данные привязаны к адресу страницы. В другом браузере, на другом устройстве или по другому адресу история будет пустой.
- Очистка данных браузера или удаление приложения может стереть записи. Используй **Резервную копию** (История → внизу экрана), чтобы сохранить файл.
- Загружай только копии, которые сделала сама.

## Технологии

- Один самодостаточный `index.html`: чистые HTML, CSS и JavaScript.
- Без фреймворков, внешних библиотек, шрифтов и сетевых запросов.
- Хранение: `localStorage` браузера. Резервная копия: JSON-файл через системное меню «Поделиться» или обычное скачивание.
- Адаптивная вёрстка для телефона, учитываются безопасные зоны iPhone.

## Известные ограничения

- Интерфейс только на русском языке.
- Данные хранятся на одном устройстве, синхронизации нет.
- Резервная копия делается вручную, автоматических копий и напоминаний нет.
- Нет гарантированной работы офлайн (нет service worker) и собственной иконки приложения.
- В статистике «Бодрствование» считаются только записи типа «Бодрствование»; Reels и свои активности видны на шкале, но в эту цифру не входят.
- Нет недельного и месячного обзора, только по дням.
- Автоматических тестов нет; приложение проверялось вручную в использовании.

## Планы

*Это не обязательства, а реалистичные направления. Ничего из списка ниже пока не реализовано.*

**Возможные улучшения**
- Английский интерфейс.
- Недельный обзор сна и активностей.
- Иконка приложения и офлайн-режим для более удобного использования с главного экрана.

**Идеи на будущее**
- Напоминания о записи активности.
- Необязательная синхронизация между устройствами.
- Больше встроенных типов активностей.

## Статус

**MVP / личный проект.** Приложением пользуется автор, с другими пользователями оно пока не проверялось. Никаких цифр использования и отзывов не заявляется.

## Автор

Создано, спроектировано и ведётся **[@vistorria](https://github.com/vistorria)** как самостоятельный продуктовый проект. История идеи и принятые решения описаны в [PRODUCT_CASE.md](PRODUCT_CASE.md).

Отзывы и идеи приветствуются в [Issues](https://github.com/vistorria/AppSleep/issues).
