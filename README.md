# Трекер настроения (Mood Tracker)

Индивидуальный проект по дисциплине «МДК.01.03. Разработка мобильных приложений».

- **Тема:** Трекер настроения
- **Студент:** Дигина Мария Константиновна
- **Группа:** 407ИС-23
- **Руководитель:** Кусков Ф.В.

## Функционал
- Табличный календарь (сетка 7×N, `RecyclerView` + `GridLayoutManager`) с переключением месяцев.
- Выбор эмодзи настроения (SVG) за выбранный день.
- Плавная смена цвета фона (`ObjectAnimator`) и вывод цитаты.
- Локальная база данных SQLite (`SQLiteOpenHelper`) для хранения записей по месяцам и дням.
- Экран заметки за день: добавление/редактирование/удаление заметки.
- Экран истории: поиск, фильтрация по настроению, сортировка, удаление.
- Экран статистики: общая статистика и разбивка по месяцам.
- Экран «О проекте» (`AboutActivity`) с кнопкой возврата (`finish()`).

## Технологии
- Kotlin, ViewBinding + backing property
- ConstraintLayout, LinearLayout, RecyclerView
- SQLite, SharedPreferences
- ShapeDrawable, кастомные стили, строковые ресурсы
- Векторные иконки (Vector Asset)
- Кастомизация статус-бара через `themes.xml`

## Структура проекта
- `data/` — `MoodEntry`, `MoodDatabaseHelper`, `MoodRepository`
- `logic/` — `MoodStatsCalculator`
- `MainActivity`, `DetailActivity`, `HistoryActivity`, `StatisticsActivity`, `AboutActivity`
- `CalendarAdapter`, `HistoryAdapter`

## Запуск
Открыть проект в Android Studio → дождаться Sync Gradle → Run 'app'.
Готовый APK: `MoodTracker.apk` в корне репозитория.
