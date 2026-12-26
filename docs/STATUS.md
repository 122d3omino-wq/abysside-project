# Abysside — статус целевого репозитория

Дата переноса: 2026-12-27

## Репозиторий
- Цель: `122d3omino-wq/abysside-project`.
- Default branch: `main`.
- Ветка переноса: `docs/abysside-project-transfer`.
- Репозиторий до переноса был пустым.
- Ветка создана от `main`; README добавлен в main как инициализация, остальные материалы сохраняются в ветке переноса.

## Что перенесено
- Основные требования, проектная спецификация и правила старого проекта — в архиве `docs/source-archive/stoppedtg/`.
- Перенесены стартовая инструкция, спецификация, статус, changelog, security policy, file map, issue register, work log, roadmap, upstream audit, plugin startup audit, security/vault audit, navigation audit, navigation model и PROJECT_STATE.
- Сохранены исходные тексты guarded patcher и Android build workflow как архивные референсы. Они не подключены к CI нового репозитория и не должны запускаться до повторного аудита.
- AutoCorrect не переносился.

## Что НЕ сделано
- Не переносился исходный код ExteraGram или бинарные assets.
- Не подключался Android CI в новом репозитории.
- Не выполнялась сборка APK.
- Не проверялась установка на устройстве.
- Не менялись API ID/Hash, package ID или signing.
- Не подтверждена актуальность старого upstream commit, patcher, workflow и статусов сборки.

## Историческая техническая база (не считать актуальной без перепроверки)
Старые документы фиксировали ExteraGram 12.10.6 commit `1ef789d2b3098d35f361988b86286bdfa3299dab`; более новый тогда проверенный commit 13.1.1 не собирался (721 Java errors). Старый branded APK собирался как ARM64 debug, но фактический package был `com.exteragram.messenger`, не `com.abysside.messenger`. Это исторические данные из ноября 2026 года, не текущая проверка.

## Следующие обязательные шаги
1. Просмотреть полный архив и определить недостающие файлы/референсы.
2. Проверить актуальный ExteraGram upstream, его лицензию, release и plugin lifecycle.
3. Подготовить безопасный CI только после аудита исходного workflow.
4. Перенести оригинальные branding/reference assets из доступных пользовательских источников, сохранив оригиналы и SHA-256.
5. Составить актуальный issue register и план реализации.
