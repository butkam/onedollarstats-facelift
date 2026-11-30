# One Dollar Stats — редизайн дашборда

Прототип редизайну дашборда One Dollar Stats на прикладі проєкту news.poliakov.co.

## Файли

- `redesign.html` — прототип редизайну.
- `tufte.html` — окремий прототип на основі редизайну: графіки й таблиці за принципами Едварда Тафті, пояснення на полях.
- `tufte-changes.md` — що змінилось у прототипі за Тафті відносно редизайну.
- `tufte-ui.html` — ті самі ідеї Тафті, але в інтерфейсі редизайну: шапка, панель періоду, KPI, картки по блоках. Пояснення відкриваються пілюлею «Нотатки Тафті» або за посиланням `tufte-ui.html#tufte-notes`.
- `tufte-ui-changes.md` — що змінилось у `tufte-ui.html` відносно редизайну; цей файл показує панель нотаток.
- `dashboard.html` — оригінальний знімок дашборда (Last 14 days), для порівняння.
- `dashboard-30d.html` — знімок за 30 днів, де видно баг зі зникненням осі X.
- `audit.md` — аудит дизайну та розбір бага осі X.
- `calendar-changes.md` — що змінилось у календарі; у прототипі відкривається темною таблеткою внизу по центру або одразу за посиланням [redesign.html#calendar-changes](https://butkam.github.io/onedollarstats-facelift/redesign.html#calendar-changes).

## Як переглянути

```bash
python3 -m http.server 4173
```

Потім відкрити http://localhost:4173/redesign.html.
