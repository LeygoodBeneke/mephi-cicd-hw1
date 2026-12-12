# temp-converter

Учебный проект для задания по CI/CD (курс контейнеризации, НИЯУ МИФИ):
консольный конвертер температур между шкалами Цельсия (C), Фаренгейта (F) и Кельвина (K).
Кроссплатформенный — Java 17 + Maven, собирается на Linux, macOS и Windows.

## Сборка и запуск

```bash
mvn verify                                  # сборка + тесты
java -jar target/temp-converter.jar 100 C F # 100.00 C = 212.00 F
```

## CI/CD

GitHub Actions (`.github/workflows/ci-cd.yml`) запускается при каждом push и pull request:

- **build** — checkout, установка JDK 17 (Temurin) с кэшированием зависимостей Maven,
  `mvn verify` (сборка и тесты), публикация jar как артефакта `temp-converter-jar`;
- **deploy** — скачивает артефакт и запускает jar (демонстрация деплоя собранного приложения).