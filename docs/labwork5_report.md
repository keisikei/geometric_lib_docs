# Лабораторная работа №5 — знакомство с CI/CD

## Цель
Настроить автоматический запуск unit-тестов из четвертой лабы при каждом push
с помощью gitHub actions на двух раннерах : ubuntu-latest и windows-latest.

## Что я сделал:
- Создал для начала ветку Labwork5 на основе Labwork4
- Добавил workflow-файл
- Работает через Matrix, это параллельный запуск на Linux и Windows
- Есть и ручной запуск (workflow_dispatch), а также fail-fast: false
- Добавил статус тестов в README

## Небольшая сводка по workflow (как он вообще работает)
- Тригер push запускает workflow после каждого push-а
- strategy.matrix.os создаёт две job, то есть по одной на каждую ОС
- Шаги каждого job: checkout кода  -->  установка Python v3.12  --> 
   python -m unittest discover -v

## Результат:
Все тесты из четвертой лабораторки проходят на обеих ОС, все тесты успешно проходят.
Историю запусков можно глянуть тут: https://github.com/keisikei/geometric_lib_docs/actions/workflows/main.yml

