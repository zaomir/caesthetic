---
owner: Дмитрий (стратегический наставник) + Total
status: active / founder-approved / presentation-only
layer: 2
type: ssot
created: 2026-08-12
updated: 2026-08-13
decision: docs/founder-notes/DEC-814_balam-first-presentation-gate.md
links_to:
  - docs/ssot/BALAM.md
  - docs/ssot/RAIMOV.md
  - docs/ssot/RAIMOV_10M_MASTERPLAN.md
  - docs/ssot/RAIMOV_MODEL_EXPANSION.md
  - docs/ssot/RAIMOV_LEGAL_GATES.md
  - docs/legal/raimov/clearances/BALAM_KG_LICENSING_COUNSEL_2026-08-13.md
  - docs/projects/raimovdental/balam/README.md
---

Сначала прочти ПРАВИЛО №1: docs/ssot/RULE_1.md

# RAIMOV / BALAM — стратегия детской клиники

## 0. Канон решения

- **BALAM Dental** — отдельный бренд детской стоматологии.
- **Первый новый клинический формат:** детская стоматология, до орто-центра.
- Founder decision принят 2026-08-11 и подтверждён 2026-08-12.
- Сейчас статус: **PRESENTATION / PRIVATE PREVIEW ONLY**.
- Сначала BALAM показывается Атабеку Саидовичу как стратегическая концепция.
- Все реальные действия по новой клинике — только после его approval и применимых legal/operational gates.
- Текущий сайт до approval — **одна упрощённая презентационная страница**, а не patient-site и не MVP работающей клиники.
- Ближайшая post-GO архитектура по умолчанию: **Phase B** — BALAM как branded pediatric direction внутри существующего контура Expert Dental, а не автоматическое создание отдельной клиники/юрлица.

## 1. Зачем BALAM в экосистеме

BALAM — не просто ещё одна услуга Expert Dental и не суббренд `RAIMOV DENTAL Kids`.
Его роль — отдельная детская входная точка жизненного цикла:

`ребёнок → профилактика/лечение → ранняя функциональная диагностика → ортодонтия → взрослая стоматология → семья`

Экономический смысл — household LTV и внутренние направления, а не только чек одного детского визита.

## 2. Почему детская первая

1. Детский поток создаёт будущий ортодонтический поток, тогда как орто-центр сам по себе его потребляет.
2. Ребёнок создаёт длинный горизонт отношений с клиникой и семьёй.
3. Родители и siblings дают естественный household cross-referral во взрослый флагман.
4. Формат меньше зависит от личного времени Атабека, чем премиальный флагман.
5. Раннее функциональное вмешательство связано с клинической экспертизой экосистемы и может стать отличающим протоколом.
6. Отдельный детский бренд проще масштабировать и впоследствии тиражировать, чем персональный RAIMOV DENTAL.
7. Бишкекская BALAM должна стать доказанной моделью до любого франшизного/международного масштабирования.

## 3. Clinical anchor и команда

Исходный clinical anchor — **Таалайбекова Чолпон Таалайбековна**, уже работающая с детскими пациентами Expert Dental и известная проекту по evidence layer.

Правило:
- строить будущую pediatric team вокруг проверенного врача + единого протокола;
- не считать наличие отдельной «звезды» обязательным precondition бренда;
- отдельно подтвердить с клиникой формальную роль Чолпон, credentials, загрузку и готовность быть clinical anchor;
- задача системы — чтобы протокол мог воспроизводиться несколькими детскими врачами, а не зависел от одного человека.

До подтверждения клиники нельзя публично повышать фактическую квалификацию/должность Чолпон сверх подтверждённых данных.

## 4. Что делаем до approval Атабека

Разрешено:
- бренд и визуальная система;
- исследование детского рынка Бишкека;
- IA, UX, copy и дизайн **одностраничного презентационного сайта**;
- private/noindex preview;
- service model и patient journey как гипотеза;
- модель команды и profile scorecard для будущих врачей;
- финансовая модель, capacity model, funnel instrumentation;
- план измерения текущего детского потока Expert Dental.

Не делаем:
- публичный patient acquisition от имени BALAM;
- активацию `balamdental.com` как работающей клиники;
- публичные claims «клиника открыта», «принимаем», «24/7», «седация» и т. п. без доказательств/gates;
- аренду, капекс, договоры или операционный найм новой клиники;
- публичное объявление Чолпон medical director без подтверждения.

## 5. Сайт для презентации — текущий scope

До approval сайт — **decision artifact** для Атабека, строго **one-page**.

### Цель страницы

1. За 3–5 минут показать, зачем детская клиника нужна первой.
2. Показать бренд BALAM визуально и эмоционально.
3. Объяснить feeder-модель: ребёнок → ортодонтия → взрослая стоматология → семья.
4. Показать модель команды вокруг Чолпон как initial clinical anchor.
5. Показать, что юридическая/операционная реализация начнётся только после GO Атабека.
6. Получить решение: **GO / REVISE / NO-GO**.

### Что должно быть на единственной странице

- hero: BALAM + `Здесь детям спокойно.`;
- короткое объяснение «почему детская первая»;
- схема роли BALAM внутри RAIMOV ecosystem;
- будущая patient journey на уровне концепции;
- team concept: Чолпон как initial clinical anchor + команда детских врачей вокруг протокола;
- блок «что происходит после GO» с legal/licensing sequence;
- финальный CTA только для решения Атабека.

### Что не нужно сейчас

- service catalog;
- отдельные doctor/service pages;
- цены;
- онлайн-запись;
- lead forms;
- SEO-контент;
- блог;
- отзывы/кейсы;
- публичный maps/local SEO contour;
- production analytics/patient CRM integration.

Pre-approval root: `site-raimovdental/balam-preview/`.

Требования:
- protected или локальный preview;
- `noindex`;
- одна страница;
- никаких форм реальной записи;
- CTA уровня презентации: обсуждение / решение, не patient booking;
- все future-state элементы явно маркируются как концепция/план.

`balamdental.com` остаётся `held` до отдельного release decision.

## 6. Legal Gate 1.3 — ответ получен 2026-08-13

Юрист подтвердил: **отдельная лицензионная процедура обязательна** и при создании новых юридических лиц, и при запуске новых подразделений/филиалов действующей клиники.

### Если BALAM = новое юридическое лицо

Требуется новая медицинская лицензия для нового юрлица. Лицензия Expert Dental не переносится автоматически. До запуска также потребуются СЭЗ на помещение, подтверждение профильных специалистов и оснащения.

### Если BALAM = подразделение/филиал существующего юрлица

Требуется переоформление/расширение действующей лицензии с добавлением нового адреса и применимых видов медицинской помощи. Новый адрес также проходит отдельную проверку.

### Базовая последовательность до реального запуска

`выбор структуры → помещение → СЭЗ → кадры/оснащение → лицензирование/расширение лицензии → operational readiness → public patient launch`

Counsel evidence: `docs/legal/raimov/clearances/BALAM_KG_LICENSING_COUNSEL_2026-08-13.md`.

В `RAIMOV_LEGAL_GATES.md`:
- Gate 1.3 как юридический вопрос = **PASSED**;
- Gate 1.3A как фактическое получение требуемых разрешений = **BLOCKED** до реального execution.

Это не блокирует одностраничную private/noindex презентацию Атабеку. Gate 1.5 остаётся обязательным до будущего публичного medical patient-site.

## 7. Архитектура брендов

| Бренд | Роль |
|---|---|
| Expert Dental Studio | действующий операционный бизнес и база пилотов |
| RAIMOV DENTAL | мастер-бренд / персональный премиальный флагман |
| RAIM SMILE SYSTEM | методология и протоколы |
| **BALAM Dental** | детское направление / будущая масштабируемая клиническая единица |
| ELITE DENTAL | более поздняя партнёрская/full-cycle модель |

BALAM намеренно не содержит фамилии Раимова: будущая тиражируемая единица должна быть способна работать без постоянного присутствия звёздного врача.

## 8. Repo / phased architecture до и после Atabek GO

### Pre-GO — presentation-only contour

- `docs/ssot/RAIMOV_BALAM.md` — **главный syncable strategy SSOT**;
- `docs/ssot/BALAM.md` — brand/logo/domain SSOT;
- `docs/projects/raimovdental/balam/` — execution/index;
- `site-raimovdental/balam-preview/` — root одностраничного private preview;
- `agents/manifests/raimovdental.yaml` и project router маршрутизируют BALAM сюда.

Название `RAIMOV_BALAM.md` выбрано намеренно: существующий DEC-784 sync между `grainee-v2` и `zaomir/raimovdental` переносит `docs/ssot/RAIMOV*.md`.

До GO сохраняются все текущие ограничения: **PRESENTATION / PRIVATE PREVIEW ONLY**, one-page scope, children-first logic, no public patient acquisition, no booking/forms/prices/service catalog.

### Phase B — post-GO, до отдельной клиники

После GO Атабека ближайшая практическая архитектура по умолчанию — **BALAM как брендированное детское направление существующего Expert Dental**:

- BALAM работает как отдельный бренд/направление внутри существующего операционного контура Expert Dental;
- это **не** означает автоматическое создание отдельной клиники, отдельного юрлица или отдельного runtime project;
- это **не** является утверждением, что текущая лицензия Expert Dental уже покрывает pediatric scope;
- нельзя писать в публичных или внутренних execution-документах claim уровня «действующая лицензия Expert Dental уже разрешает BALAM/детскую стоматологию», пока это не подтверждено документами и counsel;
- Чолпон остаётся initial clinical anchor, но не становится автоматически medical director или публичным руководителем направления без отдельного подтверждения клиники.

Перед execution Phase B под существующим licensee обязательны inputs:

1. **Точные лицензии/заявки Expert Dental**: что именно лицензировано сегодня, по каким адресам, видам помощи, специалистам и приложениям.
2. **Credentials Чолпон**: подтверждённые документы/роль/допуски, которые можно использовать для clinical-anchor слоя без повышения claims.
3. **Narrow counsel clearance**: отдельное разрешение юриста на использование отдельного бренда BALAM действующим licensee Expert Dental, включая границы copy, вывесок, digital, записи и patient communication.

Если любой input показывает, что для Phase B нужны изменения лицензии, адреса, приложений, состава специалистов, СЭЗ или иные разрешения, execution переходит в Gate 1.3A и ждёт фактического закрытия применимых шагов. Gate 1.3 как юридический вопрос остаётся **PASSED**, но Gate 1.3A как execution остаётся **BLOCKED** до документального выполнения.

В repo Phase B остаётся внутри текущего RAIMOV/BALAM контура:

- `docs/projects/raimovdental/balam/` — operational planning и индекс;
- `site-raimovdental/balam-preview/` — protected/noindex presentation или post-GO controlled preview, пока нет release decision;
- `balamdental.com` остаётся `held` до отдельного release decision;
- локальные домены `.kg` / `.kz` / `.uz` — **HOLD until Atabek GO**: не регистрировать и не активировать так, будто они уже одобрены;
- trademark: pre-GO разрешены search / registrability check; filings — только post-GO после founder/legal decision.

### Later — separate clinic / entity / formal branch

Отдельный DEC решает promotion за пределы Phase B:

1. выбрать юридическую структуру BALAM: отдельная клиника/новое юрлицо или формальный филиал/подразделение существующего юрлица;
2. создать execution plan по Gate 1.3A;
3. добавить runtime project id `balam` в `agents/registry.yaml` и `PROJECT_DOMAIN_REGISTRY.md`;
4. создать `agents/manifests/balam.yaml` и `docs/projects/balam/`;
5. перенести runtime в `site-balam/`;
6. утвердить deploy target и DNS;
7. закрыть применимые legal/clinical/data/capacity gates;
8. только затем активировать `balamdental.com` публично.

## 9. Ближайшие доказательства до решения

Для презентации/решения собрать только то, что повышает качество решения Атабека:
- текущий детский поток Expert Dental: leads, booking, show, treatment, recall;
- parent/sibling cross-referral и household revenue;
- ortho handoff детей;
- Care 12 Kids attach/inquiry как retention signal, не как ARPU детской клиники;
- pediatric competitor map Бишкека: профильные детские клиники, седация/наркоз, emergency, цены, отзывы, врачи, UX;
- capacity и staffing model вокруг Чолпон как исходного clinical anchor.

Это research input для решения, а не условие существования бренда или one-page preview.
