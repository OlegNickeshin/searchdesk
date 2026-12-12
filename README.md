# SearchDesk

SearchDesk is a small **Flask and SQLite** app for experimenting with e-commerce search results. Change a rule, run a query and see how each product earned its position.

For example, a store might want to keep a featured item at the top of a search for “running shoes” while prioritizing in-stock products below it. SearchDesk lets you test that policy without changing the application code.

## How it works

1. **Set up a catalog.** Give products a brand, category, color, size, price and stock status.
2. **Choose a query rule.** Match a phrase exactly or trigger the rule when the query contains it.
3. **Set priorities.** Pin selected products, boost attributes and optionally prioritize available inventory.
4. **Inspect the ranking.** Pinned items come first. The remaining items are ordered by their combined scores, with an explanation alongside each result.

The interface uses server-rendered Jinja templates and Bootstrap. The original Russian documentation follows below.

---

## О проекте

SearchDesk — это небольшое веб-приложение на Flask и SQLite, демонстрирующее
упрощённый подход к searchandising: управлению товарами, настройке правил
ранжирования и визуальной проверке того, как эти правила влияют на порядок
результатов поиска.

Основная цель проекта — показать, как логика ранжирования может настраиваться
через конфигурируемые бизнес-правила, а не быть жёстко зашитой в код. Такой
подход широко используется в e-commerce системах, где важно быстро управлять
приоритетами товаров без изменения приложения.

Приложение требует авторизации. После входа пользователь может управлять
каталогом товаров: добавлять и удалять товары, а также задавать для них
атрибуты, такие как бренд, категория, пол, размер, цвет, цена и наличие
на складе. Все данные хранятся в базе SQLite.

Ключевая часть проекта — система правил. Правила определяют, как должны
изменяться результаты поиска для конкретного запроса. Каждое правило
поддерживает два режима сопоставления:
- exact — запрос должен полностью совпадать с текстом правила
- contains — запрос содержит текст правила как подстроку

Правила позволяют задавать числовые бусты для различных атрибутов товаров,
таких как бренд, категория и пол. Все бусты суммируются в итоговый score
товара. Дополнительно правило может включать режим «in-stock first», при
котором товары в наличии получают большой приоритет.

Также реализована возможность закрепления товаров (pinning). Закреплённые
товары всегда отображаются в начале списка результатов для конкретного
правила и не участвуют в обычной логике подсчёта score. Это моделирует
бизнес-сценарии вроде продвижения отдельных товаров или маркетинговых акций.

На странице ранжирования пользователь вводит поисковый запрос, после чего
приложение выбирает наиболее подходящее правило, применяет закреплённые
товары, рассчитывает score для остальных и сортирует результаты. Для
прозрачности логики рядом с каждым товаром отображается пояснение, почему
он получил именно такой score.

Проект реализован с использованием Python, Flask, SQLite, Jinja-шаблонов и
Bootstrap. Он демонстрирует базовые концепции веб-разработки, работы с БД,
аутентификации, серверного рендеринга и реализации настраиваемой бизнес-логики.

Структура проекта:
- app.py — основной файл Flask-приложения, маршруты и логика ранжирования
- helpers.py — работа с БД, декоратор авторизации, разбор строк с бустами
- templates/ — HTML-шаблоны всех страниц
- static/styles.css — пользовательские стили
- data.db — база данных SQLite
