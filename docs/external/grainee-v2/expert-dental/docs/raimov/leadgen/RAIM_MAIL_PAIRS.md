# RAIM SMILE: Workspace, парные адреса и прогрев

Поручение владельца 16.11.2026: найти аккаунты в Google Workspace, при необходимости создать пары к рассылочным ящикам, поставить в прогрев, отвечать с адресов RAIM по аналогии с Diroco. Authority manifest SHA-256 `6222de9d1598ca6eb2b614af4e5fd604365c02e177cd6ebadd470109acf8772b`.

## Найденное и целевая конфигурация

Google Directory реально доступен. Найден активный существующий `raimsmile@raimovdental.com`, создан 05.09.2026; Gmail DWD проверен. Новые платные users не нужны: семь отдельных адресов создаются как Google aliases этого ящика, на каждый настраивается Gmail SendAs. Адрес RAIM используется и для организационных обращений с сайта. `raimsmile.com` не выдаётся за уже настроенный почтовый домен.

| Cold-адрес | Reply / warmup адрес RAIM |
| --- | --- |
| willow@caesthetic.co | willow@raimovdental.com |
| chloebennett@caesthetic.co | chloebennett@raimovdental.com |
| sienna@caesthetic.co | sienna@raimovdental.com |
| scarlett@caesthetic.co | scarlett@raimovdental.com |
| aurora@caesthetic.co | aurora@raimovdental.com |
| lana@caesthetic.co | lana@raimovdental.com |
| harper@caesthetic.co | harper@raimovdental.com |

Зарезервированный для Oxford `valerie@caesthetic.co` исключён. Остальные бренды, проекты, From, холодные разрешения и прежние reply targets не переименовываются. У cold-строк добавляется только ключ `reply_targets.raimovdental`; сам по себе этот ключ не меняет проект обычного CAESTHETIC письма и не запускает кампанию RAIM.

## Входящие и ответы

Один физический inbox опрашивается существующим email-engine; aliases учитываются через `alias_of`. Атрибуция по исходному сообщению/To сохраняет адрес пары. Точные RAIM primary/aliases относятся к tenant `raimovdental` и партнёрскому stream, остальные адреса клинического домена сохраняют прежний `expert_dental`. Новая настройка не импортирует старую переписку: native poll query ограничен `inbound_since` момента подключения.

RAIM reply plan требует явного project и реального исходного Message-ID, сохраняет In-Reply-To/References, From и Reply-To соответствующей пары. Для Google auth используется физический primary. Native Perepiska получает проект RAIM с `reply_domain=raimovdental.com` и отдельными member boxes; отправитель чужого домена не проходит project gate. Добавлен guard `X-RAIM-SMILE-Reply`, запрещающий ответ от cold-адреса.

Первое **RAIM** касание должно выставлять соответствующий Reply-To и явный RAIM context через существующий SENDER1 executor, с общим журналом и постоянным dedup. Legacy `send-cold` без проектного контекста не является активированным RAIM потоком. Обходить health, HOLD, DNC, окно, источник сообщения и штатные ограничения нельзя. Автоматическое заключение договоров/медицинские обещания не добавлены. Вопрос владельца о домене не создаёт права отвечать на чужие CAESTHETIC/Oxford цепочки как RAIM.

## Прогрев и DNS

Семь reply-only aliases включаются в уже существующий native warmup, с фактической датой начала, native ramp и окном пн–пт 09:00–18:00 Europe/Paris. Primary остаётся общим monitored inbox, без дополнительного собственного прогревочного потока: квота не умножается ещё на восьмой адрес. Никакого нового daemon/cron/покупки сервиса нет.

Доменные проверки выявили: MX и Google DKIM 2048 есть, SPF и DMARC отсутствуют. Provisioner добавляет только отсутствующие Google SPF и DMARC `p=none` в действующей авторитетной Cloudflare zone RAIM, сохраняя другие TXT/MX. Конфликтующее существующее SPF/права/владелец alias требуют reconcile, а не перезаписи. DNS API readback и публичный DNS preflight — разные проверки.

Брендовые адреса RAIM предназначены для ответов/прогрева, `cold=false`; native cold-block проекта закрепляет этот запрет. Состояние cold-домена CAESTHETIC этим не снимается. Возраст старого Workspace user не выдаётся за историю нового прогрева: aliases получают `warmup_started_on` фактического подключения. «Включён прогрев» не означает, что письма уже ушли; реальный объём берётся из native ledger/receipt.

## Развёртывание и обратимость

Канон: `services/email-engine/config/raim_mail_pairs.json`, `src/raim_reply_route.py`, scoped изменения shared Gmail/CRM/poll/warmup. Проверки на отдельном исходном worktree до live. `scripts/raimov/deploy-mail-pairs.py --source-sha <merged-main> --base-sha <task-base>` накладывает только проверенные hooks на текущий runtime, не копирует поверх весь mail service; отвергает изменившийся контекст и сохраняет частные backups/hashes.

Затем штатный SDK provisioner сверяет owner каждого alias, accepted SendAs и Gmail DWD; только после полного readback меняет native accounts, mail registry и policy. Credentials остаются в штатном host env. Новые лицензии/пароли не создаются и не выводятся. При неизвестном результате перечитать ресурс по тому же адресу, не создавать новую сущность. DNS credential выбирается после проверки доступа к DNS, а не только списка зон; readonly token не останавливает проверку остальных штатных credentials. Снимок перед изменением native metadata связан с хэшем текущих файлов, чтобы поздний повтор не возвращал старое состояние других проектов. Private receipts: `/var/lib/email-engine/raim-pairs-provision-v1/`; кодовые backups: `/root/raim-mail-pairs-deploy-*`.

При проблеме останавливается активация, а не снимаются чужие guards. Для rollback использовать точный backup изменённых файлов и сверить текущие хэши, сохранить новые чужие изменения; после проверки вернуть сервис и выполнить health. Подготовленные aliases/DNS не удаляются автоматически: их принадлежность и текущее использование сначала сверяются. В финальном release receipt — фактические созданные адреса, принятые Google настройки, active warmup membership, DNS, native reply/cold guards, service state и число реальных отправок.
