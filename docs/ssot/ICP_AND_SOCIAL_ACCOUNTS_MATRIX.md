---
owner: Platform & Outreach Engineering
status: active
version: 1.0.0
last_updated: 2026-11-21
scope: Canonical ICP & Social Accounts Outreach Matrix for all ecosystem projects
authority:
  - docs/ssot/SENDER1_SSOT.md
  - docs/ssot/OUTREACH_CHANNELS.md
  - docs/ssot/DOLPHIN_PROFILE_CONTROL.md
  - docs/ssot/LINKEDIN_VALERIIA_OUTREACH_SSOT.md
  - docs/ssot/SIMON_OUTREACH_CANON_v1_2026-10-20.md
  - AGENTS.md
---

# Единая матрица: Сбор ICP и рабочие соцаккаунты экосистемы

> **Дата актуализации:** 21 ноября 2026 г.  
> **Основание:** Реорганизация и консолидация направлений лидогенерации, сбора ICP и аутрича.

---

## 1. Сводная матрица всех активных проектов

| № | Проект / Направление | Статус | Входящие репозитории и домены | Что собираем (ICP & Поля данных) | Рабочие соцаккаунты, профили Dolphin и платформы |
|:---|:---|:---|:---|:---|:---|
| **1** | **Агробизнес и сырьевой экспорт (Agro & Commodities)** | **Единый укрупненный кластер** | `agro` (`zaomir/trade`, `diroco.com`) + `orekh` (`zaomir/orekh`) | **Данные закупщиков агросырья:**<br>• Компании-импортеры и портовые брокеры (Гамбург, Роттердам, Антверпен, Верона).<br>• Кондитерские и хлебопекарные фабрики, ритейл-фасовщики Private Label в ЕС.<br>• Импортеры Кувейта (программа Kuwait 1000) и стран Залива.<br>• Экспоненты выставки *Food Africa* (Каир).<br>• **Поля:** Company Name, LPR (Category Buyer, Head of Procurement), Email, WhatsApp/Phone, порты CIF/DAP, объемы закупки.<br>• **Базы:** Yusuf (1 197 компаний / 16 688 контактов), Kuwaityello, Volza customs data. | **WhatsApp & Email контур:**<br>• **WhatsApp:** Серверные рабочие номера на таймерах под управлением AI-брокера (`ai_broker_engine.py`).<br>• **Email:** Пул из **50 доменов** (`accounts_50_domains.json`) через Cloudflare DNS.<br>• **Формы:** Автозаполнение B2B-запросов (`icp_forms_fill.mjs`).<br>*(Домен `diroco.com` — строго проектный ящик: только прогрев и ответы).* |
| **2** | **ROVLEX & CAESTHETIC (Aesthetics & MedSpa)** | **Единый укрупненный кластер** | `caesthetic.com` (`caesthetic`), `toxifillers.com` (`Fillers`), модуль `icp-collector` | **Данные клиник эстетической медицины:**<br>• **США:** Single-location MedSpa с высокой динамикой отзывов (Review Velocity за 90 дней $>15$) по ZIP-тайлам городов.<br>• **Global:** Клиники эстетической медицины, пластические хирурги, оптовые закупщики филлеров/токсинов (ЕС, ОАЭ, LATAM, СНГ).<br>• **Бишкек:** Премиум-клиники под партнерские клиентские ивенты ROVLEX v3.0.<br>• **Поля:** Place ID, Review count & velocity, LPR (Clinic Owner, Medical Director), EmailVerifier status, Instagram handle, Phone. | **Профиль Valeriia Petrova + Бренд-аккаунты:**<br>• **LinkedIn:** **Valeriia Petrova / Valerie Petra** (Dolphin profile **`833304152`** на VDS, Sales Navigator + CDP).<br>• **Instagram:** Личный `valerie.petra.uk` + брендовые `@caesthetic` (`instagram.com/caesthetic.com`) и `@toxifillers` (Dolphin `833304152`). Потоки автоответов с Prompt Guard.<br>• **Facebook:** `valerie.petra.uk` + страницы `B_CAE_FB` / `B_TXF_FB`.<br>• **Email:** `@rovlex.com` + 53 ящика Google Workspace DWD.<br>• **WhatsApp:** WAHA P2P прогрев (US-1012 и др.).<br>*(Домен `caesthetic.com` — строго проектный ящик).* |
| **3** | **Девелопмент, отели и инвестиции (Development & Hospitality)** | **Единый укрупненный кластер** | `oxfordframe.com` (`Simon_SMM`), `artemisresort.com` (`artemis`) | **Данные крупного капитала и недвижимости:**<br>• Family Offices Залива (ОАЭ, Катар, Саудовская Аравия, Кувейт).<br>• UHNW-инвесторы под транш €20M в Artemis Resort на Крите.<br>• Владельцы отелей 2–3★ и пустующих офисов в Париже/Иль-де-Франс под конверсию.<br>• **Поля:** LPR (Managing Partner, Family Office CIO, Owner), Portfolio Size, Asset class, Email, LinkedIn profile, Ticket size (€7M–€80M). | **Профили Simon Subic & Valerie Petra:**<br>• **LinkedIn (Simon):** **Simon Subic** (Dolphin profile **`830274558`**, Simon Fleet Engine на VPS2402, когорта 0).<br>• **LinkedIn (Valerie):** **Valerie Petra** (Dolphin profile **`833304152`**, Sales Navigator, `valerie-petra-uk`).<br>• **Facebook (Simon):** Личный профиль **Simon Subic** (FB ID **`61586454322409`** на Dolphin `830274558`). Экспертный комментинг.<br>• **Facebook (Valerie):** `valerie.petra.uk`.<br>• **Instagram:** `@mr.s.subic` (Dolphin `830274558`) + `valerie.petra.uk`.<br>*(Домены `oxfordframe.com` и `artemisresort.com` — проектные ящики).* |
| **4** | **Стоматология и медицинский туризм (Dental Care & Medical Tourism)** | **Самостоятельный активный проект** | `Expert_dental` (`zaomir/raimovdental`, `raimovdental.com`), `grainee-v2` | **Данные пациентов и партнеров:**<br>• **B2C Пациенты:** Клиенты под программы `raim-smile` (All-on-4/6, виниры, ортодонтия) в городах Бишкек, Дубай, Стамбул, Майами, Москва, Париж.<br>• **B2B Партнеры:** Врачи-ортопеды, региональные клиники (рефералы) и работодатели (корпоративные программы заботы).<br>• **Поля:** Пациент/Клиника, город, клинический статус, WhatsApp, договор E-Sign. | **Профиль Д-ра Раимова & Мессенджеры:**<br>• **WhatsApp:** Сервисные инстансы WAHA на VPS2402 (`stream-bishkek-dental-outreach` — Outbox лидогенерация по Бишкеку; `stream-expert-dental-waha-esign` — отправка планов лечения и договоров).<br>• **Instagram:** Профессиональный профиль **Д-р Атабек Раимов** (`@doctor_raimov`, display «Атабек Саидович»).<br>• **Web/CRM:** Формы международных программ на `raimovdental.com`. |
| **5** | **Финтех и денежные переводы (Cross-border Payments)** | **Самостоятельный активный проект** | `Anobanko` (`zaomir/anobanko-bot`, `anobanko.com`) | **Данные экспатов и авторов запросов:**<br>• Вопросы и посты в тематических Facebook-группах экспатов Великобритании, ЕС, Центральной Азии.<br>• **Поля / Триггеры:** Вопросы по переводам денег, SWIFT, комиссиям, отправке средств родственникам/бизнесу, ID автора поста/треда, URL треда. | **Профиль Lana Evans (Facebook):**<br>• **Facebook:** Персональный профиль **Lana Evans** (`lana.evans.uk`, строго личный аккаунт, не бизнес-страница).<br>• **Механика:** Органичный комментинг от 1-го лица («Сама недавно...», «Я отправляла...») по правилу 9–15 слов. Строго **Zero-DM** (никаких спам-сообщений в личку и ссылок). |
| **6** | **Сквозная инфраструктура рассылок (Platform Infrastructure)** | **Общесистемный сервисный контур** | `services/email-engine/`, центральный пульт SENDER1 / COCK2 (`sender.evo.do`) | **Служебный сбор статусов и ответов:**<br>• Входящие email-ответы, дедупликация контактов, учет квот и статусов прогрева почт/номеров. | **Централизованный диспетчер:**<br>• **`stream-platform-email-engine`**: 53 ящика Google Workspace API DWD + AI-классификация лидов в Twenty CRM.<br>• **`stream-platform-waha-warmup-desk`**: P2P прогрев пула WhatsApp. |

---

## 2. Отключенные проекты (DEACTIVATED)

Следующие направления выведены из активного контура сбора ICP и исходящих коммуникаций:

1. **Управление репутацией на картах (Local ORM — Grainee / EVO)**:
   * *Статус:* ⛔ **ОТКЛЮЧЕН**. Сбор сторонних бизнесов на Google Maps/2GIS/Яндекс и рассылки остановлены. Система работает исключительно на обслуживание текущих клиентов.
2. **Бизнес-финансирование в США (TOTAL / Interlaan)**:
   * *Статус:* ⛔ **ОТКЛЮЧЕН**. Холодный поиск заемщиков остановлен; бот `@businessloan_bot` переведен в пассивный режим входящего трафика.
3. **IT-нетворкинг и рекрутинг (Robertas SMM)**:
   * *Статус:* ⛔ **ОТКЛЮЧЕН**. Сбор профилей IT-рекрутеров и LinkedIn Ghost Hook выключены.
