# Mistgate documentation · Документация Mistgate

**Mistgate** is a self-hosted panel for your own VPN fleet: one binary for the panel, one for the node agent, Hysteria2 and AmneziaWG in one subscription.

**Mistgate** — панель для собственного VPN-флота: один бинарь для панели, один для агента ноды, Hysteria2 и AmneziaWG в одной подписке.

**English:** [Start page](Mistgate-documentation) · **Русский:** [Начальная страница](Документация-Mistgate)

Website: [mistgate.app](https://mistgate.app) · Repository: [Mistgate/mistgate](https://github.com/Mistgate/mistgate) · Сайт: [mistgate.app/ru/](https://mistgate.app/ru/)

## English

- [Mistgate documentation](Mistgate-documentation): What is in the documentation, where to find it, and the order to read it in.

### Getting started

- [Overview](Overview): What Mistgate is and is not, who it is for, and how its parts fit together.
- [Requirements](Requirements): What the panel server, the node servers and the build machine need, and what the agent changes on a node.
- [Install the panel](Install-the-panel): Build Mistgate, prepare the panel with mistgate setup, run it under systemd and sign in for the first time.
- [Add a node](Add-a-node): Enroll a Linux server with the node agent, watch it come online, and remove it cleanly later.
- [Install Mistgate with an AI agent](Install-Mistgate-with-an-AI-agent): Give a coding or MCP agent a short, safe path to install the panel, enroll new nodes, and rotate SSH passwords.
- [First users](First-users): The shortest path from a panel with one connected node to a person with a working connection.

### Guide

- [Nodes](Nodes): What the Nodes list and a node's page show, what each status means, and how to change, restart or retire a node.
- [Profiles](Profiles): What a profile is, how the editor works, how a profile is put on nodes with its port and certificate, and which changes break existing users.
- [Hysteria2](Hysteria2): Every Hysteria2 setting in the profile editor, how the node handles the traffic, and what the apps receive and need.
- [AmneziaWG](AmneziaWG): AmneziaWG 3.1 and 2.0 profiles, their parameters and mimicry looks, the userspace and kernel backends of a node, and the per-device keys people import into AmneziaVPN.
- [WARP](WARP): How to send a profile's traffic out through Cloudflare WARP, how to get an account for a node, what fail-closed means, and how to read and fix the WARP link.
- [Users and groups](Users-and-groups): How to create and manage users (limits, term, traffic, devices, access), what a group gives, and how to move people between groups.
- [Subscriptions](Subscriptions): One link per person for every app: which format each app gets and how the panel decides, how servers are named, what the apps show, and the settings of the subscription.
- [User page](User-page): What a person sees when they open their link in a browser, how the page password works, and how the admin previews the page.
- [DNS](DNS): What a DNS preset is, how split DNS works, which preset applies to a person, how each app receives it, and when a change reaches people.

### Operations

- [Health](Health): How the panel checks every profile as a real client, what the node doctor looks at and can fix, and how alerts open, close and stay quiet.
- [Updates](Updates): How node agents update themselves from bundles you sign, how to update or schedule each node, and how the panel installs GitHub releases.
- [Encrypted panel backups](Encrypted-panel-backups): Configure Cloudflare R2 backups, keep the recovery identity offline, and restore a panel into a fresh data directory.
- [Security](Security): Who can do what in the admin, how sign-in, step-up and sessions work, how the panel hides behind a decoy site, what the data directory holds and how to get back in.
- [Troubleshooting](Troubleshooting): Common problems by symptom, how each one shows in the panel, and what to do about it.

### Roadmap

- [M2: SSH installation and recovery](M2-SSH-installation-and-recovery): M2 status and design for node installation over SSH, saved access, cancellation, and encrypted panel backups.

### Reference

- [Command line](Command-line): Every command of mistgate and mistgate-node, with its flags, environment variables, defaults and examples.
- [Configuration](Configuration): Every flag of mistgate serve and mistgate setup with its environment variable and default, the other configurable commands, the node agent's flags, and the data directory layout.
- [Admin API](Admin-API): The Connect-RPC API behind the admin, how to call it with curl or a generated client, API tokens and their profiles, and what a token may and may not do.
- [MCP server](MCP-server): The panel's built-in MCP server for AI agents, how to connect a client, every tool, the plan and apply flow, and which changes wait for the owner.
- [Architecture](Architecture): The components of Mistgate, how the panel and the node agents talk, where the data lives, and what each part can and cannot do if it falls into the wrong hands.
- [FAQ](FAQ): Short answers to common questions about Mistgate: Docker, memory, apps, size, IPv6, Cloudflare, migration, the license and where to report problems.

## Русский

- [Документация Mistgate](Документация-Mistgate): Что есть в документации, где это искать и в каком порядке читать.

### Начало работы

- [Обзор](Обзор): Что такое Mistgate и чем он не является, для кого он и как связаны его части.
- [Требования](Требования): Что нужно серверу панели, серверам нод и машине для сборки, и что агент меняет на ноде.
- [Установка панели](Установка-панели): Как собрать Mistgate, подготовить панель командой mistgate setup, запустить её под systemd и войти в первый раз.
- [Добавление ноды](Добавление-ноды): Как подключить Linux-сервер с агентом ноды, дождаться, пока он выйдет на связь, и потом аккуратно его убрать.
- [Установка Mistgate с AI-агентом](Установка-Mistgate-с-AI-агентом): Короткий и безопасный путь для coding- и MCP-агентов: установить панель, подключить ноду и сменить SSH-пароль.
- [Первые пользователи](Первые-пользователи): Самый короткий путь от панели с одной подключённой нодой до человека с рабочим подключением.

### Руководство

- [Ноды](Ноды): Что показывают список нод и страница ноды, что значит каждый статус и как изменить, перезапустить или вывести ноду из флота.
- [Профили](Профили): Что такое профиль, как устроен редактор, как профиль ставится на ноды со своим портом и сертификатом и какие изменения ломают уже выданное.
- [Hysteria2](Hysteria2-%28RU%29): Все настройки Hysteria2 в редакторе профиля, как нода обращается с трафиком и что получают и что требуют приложения.
- [AmneziaWG](AmneziaWG-%28RU%29): Профили AmneziaWG 3.1 и 2.0, их параметры и виды маскировки, бэкенды ноды (userspace и модуль ядра) и ключи на каждое устройство, которые люди импортируют в AmneziaVPN.
- [WARP](WARP-%28RU%29): Как выпустить трафик профиля через Cloudflare WARP, как получить аккаунт для ноды, что значит «закрыто при сбое» и как читать и чинить связь WARP.
- [Пользователи и группы](Пользователи-и-группы): Как создавать пользователей и управлять ими (лимиты, срок, трафик, устройства, доступ), что даёт группа и как переводить людей между группами.
- [Подписки](Подписки): Одна ссылка на человека для всех приложений: какой формат получает каждое приложение и как панель это решает, как называются серверы, что показывают приложения и какие у подписки настройки.
- [Страница пользователя](Страница-пользователя): Что видит человек, когда открывает свою ссылку в браузере, как работает пароль страницы и как админ смотрит предпросмотр страницы.
- [DNS](DNS-%28RU%29): Что такое DNS-пресет, как работает раздельный DNS (сплит), какой пресет действует у человека, как его получает каждое приложение и когда изменения доходят до людей.

### Эксплуатация

- [Здоровье](Здоровье): Как панель проверяет каждый профиль как настоящий клиент, что смотрит и что умеет исправлять доктор ноды и как алерты открываются, закрываются и глушатся.
- [Обновления](Обновления): Как агенты нод обновляются из подписанных пакетов, как обновить или запланировать обновление каждой ноды и как панель устанавливает GitHub-релизы.
- [Зашифрованные резервные копии панели](Зашифрованные-резервные-копии-панели): Настройка бэкапов в Cloudflare R2, хранение ключа восстановления офлайн и восстановление панели в чистый каталог данных.
- [Безопасность](Безопасность): Кто что может в админке, как устроены вход, повторное подтверждение и сессии, как панель прячется за сайтом-ширмой, что лежит в каталоге данных и как вернуть доступ.
- [Решение проблем](Решение-проблем): Частые проблемы по симптомам, как каждая из них выглядит в панели и что с ней делать.

### План развития

- [M2: установка по SSH и восстановление](M2-установка-по-SSH-и-восстановление): Статус M2 и устройство установки нод по SSH, хранения доступа, отмены заданий и зашифрованных бэкапов панели.

### Справочник

- [Командная строка](Командная-строка): Все команды mistgate и mistgate-node с флагами, переменными окружения, значениями по умолчанию и примерами.
- [Конфигурация](Конфигурация): Все флаги mistgate serve и mistgate setup с переменными окружения и значениями по умолчанию, другие настраиваемые команды, флаги агента ноды и устройство каталогов данных.
- [API админки](API-админки): Connect-RPC API, на котором работает админка, как звать его через curl и сгенерированный клиент, API-токены и их профили и что токену можно, а что нельзя.
- [MCP-сервер](MCP-сервер): Встроенный MCP-сервер панели для ИИ-агентов, как подключить клиент, все инструменты, схема «план → применить» и какие изменения ждут владельца.
- [Архитектура](Архитектура): Из каких частей состоит Mistgate, как панель общается с агентами нод, где хранятся данные и что может и чего не может каждая часть, если попадёт в чужие руки.
- [Частые вопросы](Частые-вопросы): Короткие ответы на частые вопросы о Mistgate: Docker, память, приложения, размер флота, IPv6, Cloudflare, переезд, лицензия и куда сообщать о проблемах.
