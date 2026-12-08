# Verification evidence / Результаты проверок

**Product:** STWIFT English 0.2.0, local pilot. **Recorded run:** 12 November 2026. **Portfolio evidence review:** 8 December 2026.

This page summarizes existing development records. The portfolio task did not modify the application or rerun a full acceptance suite. / Это сводка сохранённых результатов. При подготовке портфолио приложение не изменялось, масштабная приёмка не повторялась.

| Type / Вид | Recorded result / Сохранённый результат | Scope / Что означает |
|---|---|---|
| Unit and integration / Модульные и интеграционные | 38 passed, 4 files | Learning rules, independent assessment, recall, content references, local persistence and migration. |
| Browser / Браузерные | 28 passed in 59.6 s | 14 scenarios run in desktop Chrome and Pixel 7 emulation. |
| Static / Статические | TypeScript and Prettier passed | Type and formatting checks, separate from behavioural testing. |
| Local build / Локальная сборка | Passed | A production bundle and offline service worker were generated. This is not public release approval. |
| Public build gate / Допуск к публичной сборке | Expected exit code 1 | Audio rights, independent teacher review and novice pilot gates remained unconfirmed. Publishing this documentation repository does not publish the application. |

[Selected original log lines / Выдержки из исходного журнала](evidence/test-results-2026-11-12.txt)

## Scenarios exercised / Проверенные сценарии

- Three sequential lessons and separate exit checks; prerequisite restrictions, including a direct URL.
- Required new example after an error, reload recovery and the next-day task.
- Saved answers that cannot be replaced to inflate the first result; listening required for the assessment threshold.
- A new retention form available after seven days; typed vocabulary recall before revealing a card.
- Explicit backup and migration, competing writes, invalid records and removal of the backup when deleting local data.
- Voluntary notification permission, refusal, quiet hours, snooze and duplicate prevention.
- Export, calendar file, saved drafts, earlier demo lessons and responsive screens.
- Actual audio playback, translation lookup, speed, bookmarks and downloaded offline range playback.

## Limits of this evidence / Границы доказательств

The tests used isolated profiles and synthetic answers. Delayed checks used controlled dates. Pixel 7 was an emulated browser configuration, not a physical Android test. Notification delivery was intercepted in the browser test to avoid sending real system notifications. A successful audio playback check does not validate pronunciation quality.

Тесты использовали отдельные профили и синтетические ответы. Отсроченные проверки выполнялись с управляемыми датами. Pixel 7 — эмуляция браузера, а не проверка физического телефона. Показ уведомлений в браузерном тесте был подменён. Проверка воспроизведения аудио не подтверждает качество произношения.

Teacher review, measured learning gains, a real seven-day learner study, physical mobile devices and guaranteed closed-app notifications remain **unverified**. The five-item threshold is a pilot rule, not a validated CEFR assessment. Free writing and pronunciation are not automatically graded.

Методическая пригодность и улучшение знаний реальных учеников **не подтверждены**. Статус прав на публичное распространение синтетического аудио **не установлен**; это не утверждение о доказанном нарушении прав. Аудио, приложение и полный учебный банк не опубликованы.

The recorded build contained non-fatal lucide-react `use client` warnings; the test environment also emitted a `NO_COLOR/FORCE_COLOR` warning. The recorded checks and build completed successfully.
