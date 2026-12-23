# Mistgate documentation · Документация Mistgate · Mistgate 文档

<img alt="A demo of the Mistgate admin: a new node is added, checked and comes online, and it appears on the person's page at once" src="https://raw.githubusercontent.com/Mistgate/mistgate/main/docs/images/video/hero-en.webp" width="100%">

**Mistgate** is a self-hosted panel for your own VPN fleet: one binary for the panel, one for the node agent, Hysteria2 and AmneziaWG in one subscription.

**Mistgate** — панель для собственного VPN-флота: один бинарь для панели, один для агента ноды, Hysteria2 и AmneziaWG в одной подписке.

**Mistgate** 是用于自建 VPN 集群的自托管面板：面板和节点 Agent 各一个二进制文件，一份订阅同时提供 Hysteria2 和 AmneziaWG。

**English:** [Start page](Mistgate-documentation) · **Русский:** [Начальная страница](Документация-Mistgate) · **简体中文:** [起始页](Mistgate-文档)

Website: [mistgate.app](https://mistgate.app) · Repository: [Mistgate/mistgate](https://github.com/Mistgate/mistgate) · Русский: [mistgate.app/ru/](https://mistgate.app/ru/) · 简体中文: [mistgate.app/zh/](https://mistgate.app/zh/)

## English

- [Mistgate documentation](Mistgate-documentation): What is in the documentation, where to find it, and the order to read it in.

### Getting started

- [Overview](Overview): What Mistgate is and is not, who it is for, and how its parts fit together.
- [Requirements](Requirements): What the panel server, the node servers and the build machine need, and what the agent changes on a node.
- [Install the panel](Install-the-panel): Download or build Mistgate, prepare the panel with mistgate setup, run it under systemd and sign in for the first time.
- [Install the Cloudflare edition](Install-the-Cloudflare-edition): Run the panel on Cloudflare Workers instead of a server with mistgate edge deploy: what you need, the API token, the key file you must back up, the first sign-in and what is not available yet. A preview.
- [Add a node](Add-a-node): Choose between the SSH installation and the manual install, enroll a server with a one-time command, watch it come online, and remove it cleanly later.
- [Install a node over SSH](Install-a-node-over-SSH): Let the panel install the node agent on a fresh server over SSH with its own key or a password, follow, cancel and retry install jobs, and manage the saved SSH access.
- [AI agent guide](AI-agent-guide): Three ready prompts; install the panel with a shell-capable agent, add nodes and run the fleet through MCP, and contribute to the code with a coding agent.
- [First users](First-users): The shortest path from a panel with one connected node to a person with a working connection.

### Guide

- [Nodes](Nodes): What the Nodes list and a node's page show, what each status means, and how to change, restart or retire a node.
- [List and bulk actions](List-and-bulk-actions): What the Nodes list shows, how to act on several nodes at once and how to read the Load view.
- [A node's page](A-node's-page): Seven tabs, each answering one question. This page covers five of them; Ways in and Server have pages of their own.
- [Ways in](Ways-in): Every way people reach a node: directly, through a CDN, through another node and over IPv6.
- [Server and measuring](Server-and-measuring): What this machine is: the node's fields, measuring the capacity and the channel, renaming and retiring from the fleet.
- [Agent version and drift](Agent-version-and-drift): When a node is marked outdated agent or Needs attention because it differs from the panel.
- [Profiles](Profiles): What a profile is, how the editor works, how a profile is put on nodes with its port and certificate, and which changes break existing users.
- [Hysteria2](Hysteria2): Every Hysteria2 setting in the profile editor, how the node handles the traffic, and what the apps receive and need.
- [VLESS REALITY](VLESS-REALITY): The VLESS profile: REALITY on TCP and XHTTP, or TLS with XHTTP and WebSocket, direct or behind a CDN. When to choose it over Hysteria2, every setting, the REALITY target, ports, and what the apps receive and need.
- [VLESS and Hysteria2 on one node](VLESS-and-Hysteria2-on-one-node): Where Hysteria2 and VLESS listen on a shared node, what happens when both want TCP 443, how Let's Encrypt renewal depends on it, and how to try VLESS with a few people first.
- [One 443 for everyone](One-443-for-everyone): How VLESS, TrustTunnel and MTProto share TCP 443 of one node by the name the client asks for, what the others cannot share, what a stranger sees, the DNS records and the setup in the admin and through MCP, the card of the shared port, and the limits.
- [MTProto (Telegram proxy)](MTProto-%28Telegram-proxy%29): The MTProto profile: a proxy for the Telegram app only, behind Fake TLS. When it helps and where it does not, the two choices of the name in the handshake, adding a profile, giving a person the link, re-issuing and revoking the key, relays, what the health check proves, and what is not built yet.
- [TrustTunnel](TrustTunnel): The TrustTunnel profile: a VPN over ordinary HTTPS with a real certificate, with official apps on every platform. What it does and does not give against blocking, what it needs (a domain, a port), the settings, the self-signed case, giving a person a tt:// key, revoking it, and what is not built yet.
- [DNS tunnel](DNS-tunnel): The DNS tunnel profile: an emergency channel for networks where only DNS gets out, such as a mobile network in allow-list mode. What it is and is not, what it needs (a domain of its own, port 53), the two records to add at the registrar, the check, the settings, who receives it, and what is not built yet.
- [AmneziaWG](AmneziaWG): AmneziaWG 3.1 and 2.0 profiles, their parameters and mimicry looks, the userspace and kernel backends of a node, and the per-device keys people import into AmneziaVPN.
- [WARP](WARP): How to send a profile's traffic out through Cloudflare WARP, how to get an account for a node, what fail-closed means, and how to read and fix the WARP link.
- [Relays through an entry node](Relays-through-an-entry-node): When a relay helps people whose network blocks a node abroad, what it does not solve, what the entry node can see, how to add and check one, one entry carrying several exits, the second server it adds to subscriptions, and its limits.
- [Users and groups](Users-and-groups): How to create and manage users (limits, term, traffic, devices, access), what a group gives, and how to move people between groups.
- [Subscriptions](Subscriptions): One link per person for every app: which format each app gets and how the panel decides, how servers are named, what the apps show, and the settings of the subscription.
- [The link and formats](The-link-and-formats): What the link looks like, which formats the answer comes in and by what rules the panel picks the format for an app.
- [What the apps receive](What-the-apps-receive): The headers and server names in the answer, the device limit, app versions and what an app shows when a subscription does not work.
- [Templates and headers](Templates-and-headers): Your own response headers, your own Mihomo profile for chosen groups and your own routing profile for Happ and INCY.
- [Client apps](Client-apps): Which app to recommend on each platform, what each one receives from the subscription, the one-tap add links and their fallbacks, and how to set the apps up in the admin and through MCP. kl!ck is the desktop app Mistgate recommends.
- [User page](User-page): What a person sees when they open their link in a browser, how the page password works, and how the admin previews the page.
- [Notifications to people](Notifications-to-people): What the panel tells the people who use it in a Telegram bot of its own: linking a chat, the kinds of notice and their modes (off, ask, auto), drafts the owner approves, incidents when access is down, and the settings.
- [DNS](DNS): What a DNS preset is, how split DNS works, which preset applies to a person, the DNS a person picks for the apps on the link and per server, how each app receives it, and when a change reaches people.
- [Torrent protection](Torrent-protection): The per-node BitTorrent blocker, what it recognises, how it blocks on AmneziaWG and Hysteria2, what its events show and what it cannot catch.
- [Your own decoy site](Your-own-decoy-site): Why to replace the built-in decoy page with a small site of your own, what a good one looks like, how to install it with --decoy-dir, and a ready prompt that has an AI agent invent a unique site.
- [Panel at home behind NAT (subscription host)](Panel-at-home-behind-NAT-%28subscription-host%29): Run the panel without a public address: one node serves the subscription address and the agents' link on a subdomain, over a bridge the panel opens to it.
- [Assistant](Assistant): A cloud model in the admin that answers about your nodes, people and errors and prepares changes you apply. Providers, where the data goes, memory, limits and safety.

### Operations

- [Health](Health): The panel checks every profile as a real client, the agent of each node checks its own host, and alerts are built from both and from the state of the nodes.
- [Client-eye checks](Client-eye-checks): For every profile on a node the panel opens a tunnel with a built-in client and asks two pages through it.
- [Node doctor](Node-doctor): The agent of every node runs 26 checks of its own host (25 in v0.2.3, without the node resolver). They only read; any change is a separate confirmed step.
- [Alerts](Alerts): An alert is a function of the current state: it opens for a new condition and closes when the condition is gone.
- [Reachability](Reachability): Whether the nodes open from inside a country, Russia by default; the Reachability section, its five sources (Globalping, the block lists, the TSPU probe, cheburcheck, bsbord), how they join into one verdict per node with its week, and the alert.
- [Own probes](Own-probes): A router or a server you control inside a country checks your nodes from its own network; what a Keenetic needs, one-line install, check, update, remove and revoke, what the probe does and does not do on a router, and what its provider sees.
- [Telegram alerts](Telegram-alerts): Send the panel's alerts to Telegram. Set up the bot with BotFather, link your chat, what is sent and to whom, and use the panel watcher for outage alerts.
- [Panel watcher](Panel-watcher): Use a Cloudflare Worker to check the panel once a minute and send Telegram alerts when it stops answering and recovers.
- [Updates](Updates): Node agents update themselves, but only to a build signed with the release key. The panel carries the bundle; you decide when.
- [Trust and the bundle](Trust-and-the-bundle): One key pair, two signed manifests and a check on the node itself: the panel only delivers.
- [Updating nodes](Updating-nodes): A rollout with a canary, one node now or on a schedule, a check after the update and a rollback.
- [Updating the panel](Updating-the-panel): A panel on a VPS installs a newer official release by itself when the signature verifies, and returns by itself if it did not start.
- [Channels and old agents](Channels-and-old-agents): Which releases the panel sees, and what to do with a node that cannot update itself.
- [Server operating system](Server-operating-system): Which servers wait for a new kernel, a reboot or security updates, without a login to each of them.
- [Releases and signing](Releases-and-signing): For maintainers and for anyone who builds Mistgate with a key of their own; the release key, reproducible builds, signing and publishing a release, a bundle of your own, and rotating the key.
- [Encrypted panel backups](Encrypted-panel-backups): Configure Cloudflare R2 backups, keep the recovery identity offline, and restore a panel into a fresh data directory.
- [Security](Security): Who can do what in the admin, how sign-in, step-up and sessions work, how the panel hides behind a decoy site, what the data directory holds and how to get back in.
- [Troubleshooting](Troubleshooting): Common problems by symptom, how each one shows in the panel, and what to do about it.

### Roadmap

- [Status and roadmap](Status-and-roadmap): What Mistgate releases already do, what is being tested now, what comes next and what 1.0 needs, and the known limits of the current release.

### Reference

- [Command line](Command-line): Every command of mistgate and mistgate-node with its flags, environment variables, defaults and examples.
- [Panel commands](Panel-commands): Every command of mistgate with its flags, environment variables, defaults and examples.
- [Node agent commands](Node-agent-commands): Every command of mistgate-node with its flags, environment variables and defaults.
- [Configuration](Configuration): Every flag of mistgate serve and mistgate setup with its environment variable and default, the other configurable commands, the node agent's flags, and the data directory layout.
- [Admin API](Admin-API): The Connect-RPC API behind the admin, how to call it with curl or a generated client, API tokens and their profiles, and what a token may and may not do.
- [MCP server](MCP-server): The panel's built-in MCP server: an AI agent reads the fleet and makes day-to-day changes with the same API tokens and procedures as the admin API.
- [Read tools](Read-tools): The tools that change nothing: what each returns and which profile sees it.
- [Change tools](Change-tools): Every change is a pair, `<tool>_plan` and `<tool>_apply`: the arguments and where the owner is needed.
- [Plan and apply](Plan-and-apply): The plan, then apply scheme and the changes that wait for the owner.
- [Node check tools](Node-check-tools): The read tools of the node checks and of the integrations status: IP region, sites, reach from Russia.
- [Architecture](Architecture): The components of Mistgate, how the panel and the node agents talk, where the data lives, and what each part can and cannot do if it falls into the wrong hands.
- [FAQ](FAQ): Short answers to common questions about Mistgate: Docker, memory, apps, size, IPv6, Cloudflare, migration, the license and where to report problems.
- [Comparison with other panels](Comparison-with-other-panels): How Mistgate compares with 3x-ui, Marzban, PasarGuard, Remnawave, Hiddify Manager and s-ui, where the others are ahead, and the sources, as checked on 2026-10-09 and in part on 2026-11-24.
- [Benchmarks](Benchmarks): Memory, CPU, disk, start time and subscription load of Mistgate, 3x-ui, Remnawave and PasarGuard on the same small server, with the method, versions and limits.
- [Results](Results): The tables of the measurements: one panel on 1 vCPU and 1 GB, and one server with the panel, the VPN core and Hysteria2 traffic.
- [Method and profiling](Method-and-profiling): The profiling of Mistgate, the method of the measurements and the engine benchmark suite.

## Русский

- [Документация Mistgate](Документация-Mistgate): Что есть в документации, где это искать и в каком порядке читать.

### Начало работы

- [Обзор](Обзор): Что такое Mistgate и чем он не является, для кого он и как связаны его части.
- [Требования](Требования): Что нужно серверу панели, серверам нод и машине для сборки, и что агент меняет на ноде.
- [Установка панели](Установка-панели): Как скачать или собрать Mistgate, подготовить панель командой mistgate setup, запустить её под systemd и войти в первый раз.
- [Установка Cloudflare-версии](Установка-Cloudflare-версии): Как запустить панель на Cloudflare Workers вместо сервера командой mistgate edge deploy: что нужно, API-токен, файл с ключами, который обязательно сохранить, первый вход и что пока недоступно. Предварительная версия.
- [Добавление ноды](Добавление-ноды): Как выбрать между установкой по SSH и ручной установкой, подключить сервер одноразовой командой, дождаться, пока он выйдет на связь, и потом аккуратно его убрать.
- [Установка ноды по SSH](Установка-ноды-по-SSH): Как панель сама ставит агента ноды на новый сервер по SSH своим ключом или паролем, как следить за заданиями установки, отменять и повторять их и как устроен сохранённый SSH-доступ.
- [Инструкция для AI-агента](Инструкция-для-AI-агента): Три готовых промпта; установить панель с агентом, который умеет выполнять команды, подключать ноды и вести флот через MCP и дорабатывать код с coding-агентом.
- [Первые пользователи](Первые-пользователи): Самый короткий путь от панели с одной подключённой нодой до человека с рабочим подключением.

### Руководство

- [Ноды](Ноды): Что показывают список нод и страница ноды, что значит каждый статус и как изменить, перезапустить или вывести ноду из флота.
- [Список и массовые действия](Список-и-массовые-действия): Что показывает список нод, как сделать что-то сразу с несколькими и как читать вид «Нагрузка».
- [Страница ноды](Страница-ноды): Семь вкладок, каждая отвечает на свой вопрос. Здесь пять из них, у «Входов» и «Сервера» свои страницы.
- [Входы](Входы): Все пути, которыми люди попадают на ноду: напрямую, через CDN, через другую ноду и по IPv6.
- [Сервер и измерения](Сервер-и-измерения): Что это за машина: поля ноды, измерение пропускной способности и канала, переименование и вывод из флота.
- [Версия агента и расхождения](Версия-агента-и-расхождения): Когда нода помечена «устаревший агент» или «Нужно внимание» из-за расхождения с панелью.
- [Профили](Профили): Что такое профиль, как устроен редактор, как профиль ставится на ноды со своим портом и сертификатом и какие изменения ломают уже выданное.
- [Hysteria2](Hysteria2-%28RU%29): Все настройки Hysteria2 в редакторе профиля, как нода обращается с трафиком и что получают и что требуют приложения.
- [VLESS REALITY](VLESS-REALITY-%28RU%29): Профиль VLESS: REALITY поверх TCP и XHTTP или TLS с XHTTP и WebSocket, напрямую или за CDN. Когда выбирать его вместо Hysteria2, все настройки, цель REALITY, порты и что получают и что требуют приложения.
- [VLESS и Hysteria2 на одной ноде](VLESS-и-Hysteria2-на-одной-ноде): Где слушают Hysteria2 и VLESS на общей ноде, что происходит, когда обоим нужен TCP 443, как от этого зависит продление Let's Encrypt и как сначала попробовать VLESS на нескольких людях.
- [Один 443 для всех](Один-443-для-всех): Как VLESS, TrustTunnel и MTProto делят TCP 443 одной ноды по имени, которое просит клиент; что делиться не может; что видит посторонний; какие нужны DNS-записи; как поставить сервис рядом в админке и через MCP; карточка общего порта и ограничения.
- [MTProto (прокси для Telegram)](MTProto-%28прокси-для-Telegram%29): Профиль MTProto: прокси только для приложения Telegram за Fake TLS. Когда он выручает и где бессилен, два варианта имени в рукопожатии, добавление профиля, как дать человеку ссылку, перевыпуск и отзыв ключа, ретрансляции, что доказывает проверка здоровья и что ещё не сделано.
- [TrustTunnel](TrustTunnel-%28RU%29): Профиль TrustTunnel: VPN поверх обычного HTTPS с настоящим сертификатом и официальными приложениями на всех платформах. Что он даёт и чего не даёт против блокировок, что ему нужно (домен, порт), настройки, самоподписанный случай, выдача ключа tt:// человеку, отзыв и что ещё не сделано.
- [DNS-туннель](DNS-туннель): Профиль DNS-туннеля: аварийный канал для сетей, где наружу выходит только DNS, например мобильной сети в режиме белого списка. Что это и чем он не является, что ему нужно (свой домен, порт 53), две записи у регистратора, их проверка, настройки, кто его получает и что ещё не сделано.
- [AmneziaWG](AmneziaWG-%28RU%29): Профили AmneziaWG 3.1 и 2.0, их параметры и виды маскировки, бэкенды ноды (userspace и модуль ядра) и ключи на каждое устройство, которые люди импортируют в AmneziaVPN.
- [WARP](WARP-%28RU%29): Как выпустить трафик профиля через Cloudflare WARP, как получить аккаунт для ноды, что значит «закрыто при сбое» и как читать и чинить связь WARP.
- [Ретрансляция через ноду входа](Ретрансляция-через-ноду-входа): Когда ретрансляция помогает тем, у кого сеть блокирует ноду за границей, чего она не решает, что видит нода входа, как добавить и проверить ретрансляцию, один вход с несколькими выходами, второй сервер в подписках и ограничения.
- [Пользователи и группы](Пользователи-и-группы): Как создавать пользователей и управлять ими (лимиты, срок, трафик, устройства, доступ), что даёт группа и как переводить людей между группами.
- [Подписки](Подписки): Одна ссылка на человека для всех приложений: какой формат получает каждое приложение и как панель это решает, как называются серверы, что показывают приложения и какие у подписки настройки.
- [Ссылка и форматы](Ссылка-и-форматы): Как выглядит ссылка, какие бывают форматы ответа и по каким правилам панель выбирает формат для приложения.
- [Что получают приложения](Что-получают-приложения): Заголовки и названия серверов в ответе, лимит устройств, версии приложений и что приложение показывает, когда подписка не работает.
- [Шаблоны и заголовки](Шаблоны-и-заголовки): Свои заголовки ответа, свой профиль Mihomo для выбранных групп и свой профиль маршрутизации для Happ и INCY.
- [Приложения-клиенты](Приложения-клиенты): Какое приложение рекомендовать на какой платформе, что получает каждое из подписки, ссылки «добавить в одно касание» и что делать, если они не сработали, как настроить приложения в админке и через MCP. kl!ck — десктопное приложение, которое рекомендует Mistgate.
- [Страница пользователя](Страница-пользователя): Что видит человек, когда открывает свою ссылку в браузере, как работает пароль страницы и как админ смотрит предпросмотр страницы.
- [Уведомления людям](Уведомления-людям): О чём панель сообщает людям, которые ею пользуются, в отдельном Telegram-боте: привязка чата, виды уведомлений и их режимы (off, ask, auto), черновики, которые одобряет владелец, инциденты при сбое доступа и настройки.
- [DNS](DNS-%28RU%29): Что такое DNS-пресет, как работает раздельный DNS (сплит), какой пресет действует у человека, какой DNS человек выбирает для приложений по ссылке и по серверам, как его получает каждое приложение и когда изменения доходят до людей.
- [Защита от торрентов](Защита-от-торрентов): Блокировка BitTorrent на отдельной ноде — что она распознаёт, как блокирует на AmneziaWG и Hysteria2, что показывают её события и чего она поймать не может.
- [Свой сайт-ширма](Свой-сайт-ширма): Зачем заменить встроенную страницу-ширму своим небольшим сайтом, каким он должен быть, как подключить его через --decoy-dir и готовый промпт, по которому AI-агент придумает уникальный сайт.
- [Панель дома за NAT (хост подписок)](Панель-дома-за-NAT-%28хост-подписок%29): Панель без публичного адреса: одна нода держит адрес подписок и связь агентов на поддомене, через мост, который панель сама к ней открывает.
- [Ассистент](Ассистент): Облачная модель в админке, которая отвечает про ваши ноды, людей и ошибки и готовит изменения, а применяете их вы. Провайдеры, куда уходят данные, память, лимиты и безопасность.

### Эксплуатация

- [Здоровье](Здоровье): Панель проверяет каждый профиль как приложение пользователя, а агент на каждой ноде проверяет собственный хост. Из этого и из состояния нод складываются алерты.
- [Проверки глазами клиента](Проверки-глазами-клиента): Для каждого профиля на ноде панель поднимает туннель встроенным клиентом и через него запрашивает две страницы.
- [Доктор ноды](Доктор-ноды): Агент каждой ноды прогоняет 26 проверок своего хоста (в v0.2.3 — 25, без резолвера ноды). Они только читают, а любое изменение — отдельный подтверждаемый шаг.
- [Алерты](Алерты): Алерт — функция текущего состояния: для нового условия он открывается, без условия закрывается.
- [Доступность](Доступность): Открываются ли ноды изнутри страны, по умолчанию России; раздел «Доступность», пять его источников (Globalping, списки блокировок, ТСПУ-зонд, cheburcheck, bsbord), как они складываются в вердикт каждой ноды с её неделей, и алерт.
- [Свои зонды](Свои-зонды): Роутер или сервер под вашим контролем внутри страны проверяет ваши ноды из своей сети; что нужно Keenetic, установка одной командой, проверка, обновление, удаление и отзыв, что зонд делает и чего не делает на роутере и что видит провайдер.
- [Алерты в Telegram](Алерты-в-Telegram): Как отправлять алерты панели в Telegram. Бот через BotFather, привязка чата, что и кому приходит, и наблюдатель панели для уведомлений о сбое.
- [Наблюдатель панели](Наблюдатель-панели): Настройте Cloudflare Worker, который проверяет панель раз в минуту и присылает уведомления о сбое и восстановлении в Telegram.
- [Обновления](Обновления): Агенты нод обновляют себя сами, но только до сборки, подписанной ключом релиза. Панель доставляет пакет, а вы решаете когда.
- [Доверие и пакет](Доверие-и-пакет): Одна пара ключей, два подписанных манифеста и проверка на самой ноде: панель только доставляет.
- [Обновление нод](Обновление-нод): Раскатка с канарейкой, одна нода сейчас или по расписанию, проверка после обновления и откат.
- [Обновление панели](Обновление-панели): Панель на VPS сама ставит более новый официальный релиз, если подпись сходится, и сама возвращается назад, если он не запустился.
- [Каналы и старые агенты](Каналы-и-старые-агенты): Какие релизы видит панель и что делать с нодой, которая не умеет обновляться сама.
- [Система серверов](Система-серверов): Какие серверы ждут нового ядра, перезагрузки или обновлений безопасности — без входа на каждый из них.
- [Релизы и подпись](Релизы-и-подпись): Для мейнтейнеров и для тех, кто собирает Mistgate со своим ключом; ключ релиза, воспроизводимая сборка, подпись и публикация релиза, свой пакет и смена ключа.
- [Зашифрованные резервные копии панели](Зашифрованные-резервные-копии-панели): Настройка бэкапов в Cloudflare R2, хранение ключа восстановления офлайн и восстановление панели в чистый каталог данных.
- [Безопасность](Безопасность): Кто что может в админке, как устроены вход, повторное подтверждение и сессии, как панель прячется за сайтом-ширмой, что лежит в каталоге данных и как вернуть доступ.
- [Решение проблем](Решение-проблем): Частые проблемы по симптомам, как каждая из них выглядит в панели и что с ней делать.

### План развития

- [Статус и план развития](Статус-и-план-развития): Что уже есть в релизах Mistgate, что проверяется сейчас, что будет дальше и что нужно для 1.0, а также известные ограничения текущего релиза.

### Справочник

- [Командная строка](Командная-строка): Все команды mistgate и mistgate-node с флагами, переменными окружения, значениями по умолчанию и примерами.
- [Команды панели](Команды-панели): Все команды mistgate с флагами, переменными окружения, значениями по умолчанию и примерами.
- [Команды агента ноды](Команды-агента-ноды): Все команды mistgate-node с флагами, переменными окружения и значениями по умолчанию.
- [Конфигурация](Конфигурация): Все флаги mistgate serve и mistgate setup с переменными окружения и значениями по умолчанию, другие настраиваемые команды, флаги агента ноды и устройство каталогов данных.
- [API админки](API-админки): Connect-RPC API, на котором работает админка, как звать его через curl и сгенерированный клиент, API-токены и их профили и что токену можно, а что нельзя.
- [MCP-сервер](MCP-сервер): Встроенный MCP-сервер панели: ИИ-агент смотрит на флот и делает повседневные изменения с теми же API-токенами и процедурами, что и API админки.
- [Инструменты чтения](Инструменты-чтения): Инструменты, которые ничего не меняют: что возвращает каждый и какому профилю он виден.
- [Инструменты изменений](Инструменты-изменений): Каждое изменение — пара `<tool>_plan` и `<tool>_apply`: аргументы и где нужен владелец.
- [План и применение](План-и-применение): Схема «план → применить» и изменения, которые ждут владельца.
- [Инструменты проверок ноды](Инструменты-проверок-ноды): Инструменты чтения для проверок ноды и статуса интеграций: регион IP, сайты, доступность из России.
- [Архитектура](Архитектура): Из каких частей состоит Mistgate, как панель общается с агентами нод, где хранятся данные и что может и чего не может каждая часть, если попадёт в чужие руки.
- [Частые вопросы](Частые-вопросы): Короткие ответы на частые вопросы о Mistgate: Docker, память, приложения, размер флота, IPv6, Cloudflare, переезд, лицензия и куда сообщать о проблемах.
- [Сравнение с другими панелями](Сравнение-с-другими-панелями): Чем Mistgate отличается от 3x-ui, Marzban, PasarGuard, Remnawave, Hiddify Manager и s-ui, в чём другие впереди и откуда данные; проверено 9 октября 2026 года и частично 24 ноября 2026 года.
- [Бенчмарки](Бенчмарки): Память, процессор, диск, время старта и нагрузка на подписки у Mistgate, 3x-ui, Remnawave и PasarGuard на одном небольшом сервере, с методикой, версиями и ограничениями.
- [Результаты](Результаты): Таблицы замеров: одна панель на 1 vCPU и 1 ГБ и один сервер с панелью, ядром VPN и трафиком Hysteria2.
- [Методика и профилирование](Методика-и-профилирование): Профилирование Mistgate, методика замеров и набор бенчмарков движков.

## 简体中文

- [Mistgate 文档](Mistgate-文档): 文档包含哪些内容、在哪里查找，以及阅读顺序。

### 入门

- [概览](概览): Mistgate 是什么、不是什么、适合谁使用，以及各部分如何配合。
- [系统要求](系统要求): 面板服务器、节点服务器和构建机器的要求，以及 Agent 对节点所做的更改。
- [安装面板](安装面板): 下载或构建 Mistgate，使用 mistgate setup 准备面板，通过 systemd 运行，并首次登录。
- [安装 Cloudflare 版](安装-Cloudflare-版): 使用 mistgate edge deploy 在 Cloudflare 上运行面板，无需服务器；介绍所需条件、API 令牌、必须备份的密钥文件、首次登录和当前不可用的功能。这是预览版。
- [添加节点](添加节点): 选择 SSH 安装或手动安装，使用一次性命令注册服务器，查看节点上线情况，并在之后彻底移除节点。
- [通过 SSH 安装节点](通过-SSH-安装节点): 让面板通过 SSH，使用自己的密钥或密码在新服务器上安装节点 Agent，跟踪、取消和重试安装任务，并管理已保存的 SSH 凭据。
- [AI 智能体指南](AI-智能体指南): 三段现成提示词：使用可运行 shell 命令的智能体安装面板，通过 MCP 添加节点并管理集群，以及使用编码智能体参与代码开发。
- [首批用户](首批用户): 从已有一台已连接节点的面板开始，尽快让用户建立可用连接。

### 使用指南

- [节点](节点): 了解节点列表和节点页面中的信息、各状态的含义，以及如何更改、重启或退役节点。
- [列表与批量操作](列表与批量操作): 节点列表显示什么、如何同时操作多个节点，以及如何阅读「负载」视图。
- [节点页面](节点页面): 七个标签页，每个回答一个问题。本页介绍其中五个，「入口」和「服务器」各有单独的页面。
- [入口](入口): 用户到达节点的所有路径：直连、经 CDN、经其他节点和经 IPv6。
- [服务器与测量](服务器与测量): 这台机器是什么：节点的字段、测量带宽和通道、重命名以及退役节点。
- [Agent 版本与状态漂移](Agent-版本与状态漂移): 节点因与面板不一致而被标记为「Agent 已过时」或「需要关注」时。
- [协议配置](协议配置): 了解协议配置的含义、编辑器的使用方法、如何设置协议配置在节点上的端口和证书，以及哪些更改会影响现有用户。
- [Hysteria2](Hysteria2-%28ZH%29): 了解 Hysteria2 协议配置编辑器中的所有设置、节点如何处理流量，以及应用会收到和需要什么。
- [VLESS REALITY](VLESS-REALITY-%28ZH%29): VLESS 协议配置：通过 TCP 和 XHTTP 使用 REALITY，或通过 XHTTP 和 WebSocket 使用 TLS，可直连或经 CDN 连接。了解何时选择它而不是 Hysteria2、各项设置、REALITY 目标、端口，以及应用会收到和需要什么。
- [在同一节点上运行 VLESS 和 Hysteria2](在同一节点上运行-VLESS-和-Hysteria2): 了解 Hysteria2 和 VLESS 在同一节点上使用哪些端口、两者同时需要 TCP 443 时会发生什么、Let’s Encrypt 续期与端口的关系，以及如何先让少数用户试用 VLESS。
- [一个 443，多个服务共用](一个-443，多个服务共用): VLESS、TrustTunnel 和 MTProto 如何按客户端请求的名称共用同一节点的 TCP 443；哪些服务不能共用；陌生访问者会看到什么；需要哪些 DNS 记录；如何在管理后台和通过 MCP 并排放置服务；共用端口的卡片与限制。
- [MTProto（Telegram 代理）](MTProto（Telegram-代理）): MTProto 协议配置：只供 Telegram 应用使用、位于 Fake TLS 之后的代理。何时有用、哪里无效，握手中名称的两种选择，添加协议配置，把链接交给用户，重新签发和吊销密钥，中转，运行状况检测能证明什么，以及哪些功能尚未实现。
- [TrustTunnel](TrustTunnel-%28ZH%29): TrustTunnel 协议配置：运行在普通 HTTPS 之上、使用真实证书的 VPN，各平台都有官方应用。它对封锁能做什么、不能做什么，需要什么（域名、端口），各项设置，自签名的情形，向用户签发 tt:// 密钥、撤销，以及尚未实现的部分。
- [DNS 隧道](DNS-隧道): DNS 隧道协议配置：给只有 DNS 能出网的网络（例如处于白名单模式的移动网络）准备的应急通道。它是什么、不是什么，需要什么（自己的域名、53 端口），要在注册商处添加的两条记录及其检查，各项设置，谁会收到它，以及尚未实现的部分。
- [AmneziaWG](AmneziaWG-%28ZH%29): 了解 AmneziaWG 3.1 和 2.0 协议配置、参数和伪装样式、节点的用户态与内核后端，以及用户导入 AmneziaVPN 的设备密钥。
- [WARP](WARP-%28ZH%29): 了解如何让协议配置的流量经 Cloudflare WARP 出口、如何为节点获取账户、「停止转发（不回退直连）」的含义，以及如何查看和修复 WARP 连接。
- [经入口节点中转](经入口节点中转): 中转在什么情况下能帮到网络封锁了境外节点的用户、它解决不了什么、入口节点能看到什么、如何添加和检测中转、一个入口承载多个出口、订阅里多出的第二个服务器，以及它的限制。
- [用户与分组](用户与分组): 如何创建和管理用户（配额、有效期、流量、设备和访问权限）、分组的作用，以及如何在分组间移动用户。
- [订阅](订阅): 每位用户使用一个链接访问所有应用：每个应用会获取哪种格式、面板如何决定、服务器如何命名、应用会显示什么，以及订阅的各项设置。
- [链接与格式](链接与格式): 链接的样子、响应有哪些格式，以及面板按什么规则为应用选择格式。
- [应用会收到什么](应用会收到什么): 响应中的头和服务器名称、设备上限、应用版本，以及订阅无法使用时应用会显示什么。
- [模板与响应头](模板与响应头): 自定义响应头、为所选分组定制的 Mihomo 配置，以及为 Happ 和 INCY 定制的路由配置。
- [客户端应用](客户端应用): 各个平台适合推荐哪些应用、每个应用从订阅中获取什么内容、一键添加链接及其备用方式，以及如何在管理后台和通过 MCP 配置应用。Mistgate 推荐的桌面应用是 kl!ck。
- [用户页面](用户页面): 用户在浏览器中打开订阅链接时会看到什么、页面密码如何工作，以及管理员如何预览页面。
- [面向用户的通知](面向用户的通知): 面板通过专用的 Telegram 机器人向使用者发送哪些通知：关联聊天、通知类型及其模式（off、ask、auto）、由所有者批准的草稿、访问中断时的事件，以及相关设置。
- [DNS](DNS-%28ZH%29): DNS 预设是什么、DNS 分流如何工作、用户适用哪个预设、用户为订阅类应用和每台服务器选择的 DNS、各应用如何获取 DNS，以及更改何时会生效。
- [BT 下载拦截](BT-下载拦截): 按节点启用的 BitTorrent 拦截功能、可识别的流量、它如何拦截 AmneziaWG 和 Hysteria2 流量、事件显示的内容，以及它无法拦截的情况。
- [自有伪装站点](自有伪装站点): 为什么要用自有小型站点替换内置伪装页面、怎样的站点比较合适、如何通过 --decoy-dir 安装，以及可供 AI 智能体创建独特站点的现成提示词。
- [在家中 NAT 后运行面板（订阅主机）](在家中-NAT-后运行面板（订阅主机）): 无需公网地址运行面板：由一个节点在子域名上提供订阅地址和 agent 链接，面板主动向它建立桥接。
- [助手](助手): 管理后台中的云端模型，回答有关节点、用户和错误的问题，并准备更改供你应用。提供商、数据去向、记忆、限制与安全。

### 运维

- [运行状况](运行状况): 面板像客户端应用一样检查每个协议配置，每个节点上的 Agent 检查自身主机；告警根据这两类检测结果和节点状态生成。
- [客户端视角检测](客户端视角检测): 面板为节点上的每个协议配置用内置客户端建立隧道，并通过隧道请求两个页面。
- [节点诊断](节点诊断): 每个节点的 Agent 对自身主机运行 26 项检查（v0.2.3 为 25 项，不含节点解析器）。检查只读取内容，任何更改都是单独确认的步骤。
- [告警](告警): 告警是当前状态的函数：出现新条件时打开，条件消失时关闭。
- [可达性](可达性): 能否从某个国家境内（默认俄罗斯）访问节点；「可达性」部分、它的五个来源（Globalping、封锁名单、TSPU 探测、cheburcheck、bsbord）、它们如何并入每个节点的结论及其最近一周，以及告警。
- [自有探测点](自有探测点): 在某国境内由你控制的路由器或服务器，从它自己的网络检查你的节点；Keenetic 需要什么、一行命令安装、检查、更新、删除和吊销，探测点在路由器上做什么和不做什么，以及它的网络服务商能看到什么。
- [Telegram 告警](Telegram-告警): 将面板告警发送到 Telegram。使用 BotFather 设置机器人、关联聊天，了解会发送哪些内容及接收对象，并使用面板监视器接收停机告警。
- [面板监视器](面板监视器): 使用 Cloudflare Worker 每分钟检查一次面板，并在面板停止响应和恢复时发送 Telegram 告警。
- [更新](更新): 节点 Agent 会自我更新，但只更新到使用发布密钥签名的版本。面板负责分发发布包，何时更新由你决定。
- [信任与发布包](信任与发布包): 一对密钥、两份已签名的清单，以及在节点自身上完成的验证：面板只负责分发。
- [更新节点](更新节点): 带金丝雀节点的滚动更新、立即或定时更新单个节点、更新后的检查与回滚。
- [更新面板](更新面板): VPS 上的面板在签名验证通过时会自行安装较新的正式版本，若未能启动则自行回退。
- [渠道与旧 Agent](渠道与旧-Agent): 面板能看到哪些发布版本，以及无法自我更新的节点该怎么办。
- [服务器操作系统](服务器操作系统): 无需登录每台服务器，就能看出哪些服务器在等待新内核、重启或安全更新。
- [发布版本和签名](发布版本和签名): 面向维护者和使用自有密钥构建 Mistgate 的用户：发布密钥、可复现构建、发布版本的签名与发布、自有发布包以及密钥轮换。
- [面板加密备份](面板加密备份): 配置 Cloudflare R2 备份，将恢复私钥（identity）保存在离线位置，并将面板恢复到新的数据目录。
- [安全](安全): 了解管理后台的权限、登录、重新验证和会话机制，面板如何通过伪装站点隐藏管理后台，数据目录包含哪些内容，以及如何从面板服务器恢复访问权限。
- [故障排查](故障排查): 按症状查找常见问题，了解它们在面板中的显示方式以及处理方法。

### 路线图

- [状态和路线图](状态和路线图): 了解 Mistgate 已发布版本的功能、当前测试内容、后续计划、1.0 发布条件，以及当前版本的已知限制。

### 参考

- [命令行](命令行): mistgate 和 mistgate-node 的所有命令及其标志、环境变量、默认值和示例。
- [面板命令](面板命令): mistgate 的所有命令及其标志、环境变量、默认值和示例。
- [节点 Agent 命令](节点-Agent-命令): mistgate-node 的所有命令及其标志、环境变量和默认值。
- [配置](配置): mistgate serve 和 mistgate setup 的所有标志、对应的环境变量和默认值、其他可配置命令、节点 Agent 的标志，以及数据目录布局。
- [管理 API](管理-API): 管理后台使用的 Connect-RPC API、如何通过 curl 或生成的客户端调用、API 令牌及其权限级别，以及令牌可以和不可以执行的操作。
- [MCP 服务器](MCP-服务器): 面板内置的 MCP 服务器：AI 智能体读取集群并执行日常变更，使用与管理 API 相同的 API 令牌和方法。
- [读取工具](读取工具): 不做任何修改的工具：各自返回什么，哪个权限级别能看到。
- [变更工具](变更工具): 每个变更都是一对 `<tool>_plan` 和 `<tool>_apply`：参数，以及何处需要所有者。
- [制定计划并执行](制定计划并执行): “计划 → 执行”流程，以及需要等待所有者的变更。
- [节点检测工具](节点检测工具): 节点检测与集成状态的读取工具：IP 地区、网站、从俄罗斯的可达性。
- [架构](架构): Mistgate 的组件、面板与节点 Agent 如何通信、数据存放位置，以及各部分落入不当人员手中时能做什么、不能做什么。
- [常见问题](常见问题): 关于 Mistgate 常见问题的简短回答：Docker、内存、应用、规模、IPv6、Cloudflare、迁移、许可证以及问题反馈渠道。
- [与其他面板对比](与其他面板对比): Mistgate 与 3x-ui、Marzban、PasarGuard、Remnawave、Hiddify Manager 和 s-ui 的对比、其他项目领先之处，以及截至 2026-10-09 核对过的来源（2026-10-09，部分于 2026-11-24）。
- [基准测试](基准测试): 在同一台小型服务器上测得的 Mistgate、3x-ui、Remnawave 和 PasarGuard 的内存、CPU、磁盘、启动时间和订阅负载，附方法、版本和限制。
- [结果](结果): 测量数据表：1 vCPU、1 GB 上的单个面板，以及同时运行面板、VPN 核心和 Hysteria2 流量的单服务器。
- [方法与性能剖析](方法与性能剖析): Mistgate 的性能剖析、测量方法和引擎基准测试套件。
