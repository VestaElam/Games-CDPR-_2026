# Миры CD PROJEKT RED

Учебный фанатский сайт об играх CD PROJEKT RED: вселенные «Ведьмака» и Cyberpunk, каталог шести игр и дополнений, галерея и фильтры.
Основа — [AIP_lectures, ветка task](https://github.com/VestaElam/AIP_lectures/tree/task). Проект развивается от Express/EJS до MongoDB, сессий и регистрации игроков.

**Эта ветка:** `10_8` — пункт 10.8. Итоговая версия: страницы игр доступны после входа.

**Полная версия:** [`10_8`](https://github.com/VestaElam/Games-CDPR-_2026/tree/10_8). Всего 29 веток, по одной на подпункт пособия; `main` соответствует пункту 4.1.

**Запуск из папки проекта** при работающей локальной MongoDB:

```powershell
npm ci
node seedCDPRGames.js
npm start
```

Открыть [сайт](http://127.0.0.1:3000/). Остановка — `Ctrl+C`.
Для просмотра страниц игр создай профиль через «Войти». Сессия действует одну минуту после последнего запроса страницы.

[Все этапы и проверки](https://github.com/VestaElam/Games-CDPR-_2026/blob/10_8/docs/requirements.md). Дизайн — [Electric Xtra / TemplateMo](https://templatemo.com/tm-596-electric-xtra); игры и изображения принадлежат их правообладателям.
