# Campus SV — builds

## ⬇️ Download / Завантажити

### **[→ Latest release: all files / Останній реліз: усі файли](https://github.com/simplaerai-sv/campus-sv-releases/releases/latest)**

Open the link and pick the file under **Assets** / Відкрий посилання й вибери файл у розділі **Assets**:

| | File / Файл |
|---|---|
| 🍎 macOS (Apple Silicon) | `Campus-SV-<version>-arm64.zip` |
| 🤖 Android | `Campus-SV-<date>-arm64.apk` |

Older versions / Попередні версії: [all releases / усі релізи](https://github.com/simplaerai-sv/campus-sv-releases/releases)

Ready-to-install builds of **Campus SV** (macOS Apple Silicon and Android). This repository holds releases only; it contains no source code.

Campus SV is an **unofficial fork based on the T3 Code source code**. It is not affiliated with, endorsed by, or maintained by T3 Tools, Inc. The original source code is MIT-licensed; see [LICENSE](LICENSE).

**English** · [Українська](#українська)

## Why this fork exists

We use T3 Code every day to run many long-lived coding agents at the same time: some chats live for weeks, some agents start their own subagents, some work on a schedule while nobody is at the computer. The original app is excellent, but for this kind of work several things we needed were missing.

So we took the original T3 Code as the base and **add our own features on top of its code**. Everything else stays as in the original, and we regularly bring in its updates. Most of our additions show up in our own views of the chat list and in the app settings; the original views remain available.

## What we added

1. [Organizing many chats](#1-organizing-many-chats)
2. [Seeing what agents are doing](#2-seeing-what-agents-are-doing)
3. [Long chats and memory](#3-long-chats-and-memory)
4. [Scheduled tasks](#4-scheduled-tasks)
5. [Claude plugins and MCP servers](#5-claude-plugins-and-mcp-servers)
6. [Android app](#6-android-app)
7. [Updates](#7-updates)
8. [Ukrainian interface](#8-ukrainian-interface)
9. [Name and icon](#9-name-and-icon)

### 1. Organizing many chats

In the original, chats are listed by project folder. With dozens of long-lived chats that becomes hard to navigate, so we added our own ways to organize them.

**Your own groups**
- Create groups of chats that do not depend on project folders: a group can hold chats from different projects.
- Order chats and groups by hand. While you drag, a line shows exactly where the item will land; dropping on a group header moves the chat to the end of that group.
- Deleting a group never deletes its chats.
- Answering, reading or finishing a chat never moves it: the order you set stays.

**Five ways to view the list**
- Classic (as in the original), groups, folders, all chats in one list, and by time.
- Filter by period and choose the sort order.

**Subagents and side chats**
- Chats that an agent started for itself (subagents) and side chats are shown under the chat that started them, not mixed into the main list.

**Unread and the chat menu**
- "Mark as unread" puts a chat back to unread on purpose, as a reminder to return to it.
- The full standard chat menu (rename, pin, snooze, archive, delete and so on) is available in all our views.

**Windows and folders**
- On macOS any chat can be opened in its own window.
- When you start a new chat, you pick the working folder right there. A "base folder" setting keeps your projects in one place: its projects are listed first, and new projects are created inside it.

### 2. Seeing what agents are doing

When many agents work in parallel, you need to see at a glance which of them need you.

**A status on every chat**
- Working, needs you (an approval or an answer), error or limit, done, stopped.
- "sub.a: N" shows that the chat has finished its turn but its subagents or background tasks are still running, with their number.

**Colors from your theme**
- Each status has a color that you can change in the theme. The phone uses the same colors as the Mac.

**Status inside the chat**
- The current action at the bottom of the chat ("Running…", "Thinking…") shimmers in the "working" color.
- Next to the message box: the current state and a timer for the running turn (on the phone, only while it is working).

**Context at a glance**
- How full the chat's context is, as a percentage, both in the chat list and next to the model name.

### 3. Long chats and memory

Long chats eventually run out of context. The original compacts them automatically, which can lose important details. We added a controlled memory cycle.

**Prompts per chat and templates**
- Each chat can have its own prompts for saving and restoring its memory; reusable templates make setting up new chats quick.

**The full memory cycle**
1. Before compacting, the agent writes a snapshot of its current state to a file.
2. The snapshot is checked.
3. Only then is the context compacted.
4. After compacting, the agent reads the snapshot back and continues where it stopped.
- Runs automatically when the context reaches a threshold you set (per app or per chat), or step by step by hand, with pause and resume. It works for Claude and Codex chats.
- A step never starts before the previous one has succeeded, and one click never starts the cycle twice.

**Shared memory profile**
- One profile for all chats, with placeholders such as the snapshot path and the memory folder.

**The model you pick is the chat's model**
- The model chosen in the message box becomes the chat's model on the server, so messages that arrive from other chats, scheduled tasks or devices use it too.

### 4. Scheduled tasks

In the original, scheduled tasks live deep in the settings. We gave them their own page.

- **"Scheduled"** page on the Mac and a tab on the phone: every scheduled task from every connected Mac, in the order they will run, grouped into Today, Tomorrow, Later, Off and finished, Archive.
- Each row shows the time and date, a countdown ("in 2h 10m"), a repeat mark for recurring tasks, and the chat the task posts to.
- Switch a task on or off right in the list; change the time or repeat, run it now, open its chat, archive or delete it from the row menu.
- Archive (turn off and hide) is shared between the Mac and the phone.

### 5. Claude plugins and MCP servers

Claude sessions normally pick up every plugin and connector synced to your claude.ai account. That is not always what you want inside the app.

- A mode in the Claude settings: take plugins from the account (as before) or manage them in the app.
- In "manage in the app" mode: turn off synced plugins and claude.ai connectors, turn on only the ones you choose, block specific MCP servers.
- Your own servers configured in Claude Code are not affected. Organization policies, if any, still win.
- Applies to new Claude sessions in the app only; Claude Code in the terminal and your claude.ai account stay unchanged.

### 6. Android app

**The same organization as on the Mac**
- Groups, filters, unread marks, context and status colors work on the phone too.

**Notifications without any cloud service**
- The phone keeps its own connection to your Mac and shows local notifications when a chat is done, needs you or fails, with the start of the reply. No third-party push service is involved.
- A quiet ongoing notification shows how many chats are being watched while agents work.
- Turn notifications on or off for each group.

**Compact usage**
- One card per provider, one line per limit (weekly, 5-hour, per-model): percent left, time to reset and pace.

**New chat in any folder on your Mac**
- Choose a project from your base folder, create a new project there, browse any folder on the Mac, or start a temporary chat without a project.

**Comfort**
- Choose which tabs appear at the bottom.
- Drafts are saved the moment you leave the app; the message box always clears after sending.

### 7. Updates

- Both apps update from this repository: the Mac through its standard "Check for updates", the phone through Settings → Campus SV updates.
- No account or key is needed.

### 8. Ukrainian interface

- The whole interface is available in Ukrainian on the Mac and the phone: Settings → General → Language.
- Common IT terms (branch, commit, merge, pull request, skill, prompt, token…) stay in English, as people actually say them.

### 9. Name and icon

- The original's trademark rules do not allow forks to use the T3 name or logo, so the fork has its own name and icon. Internal app identifiers stay the same so that existing installs and data keep working.

## Install

- **macOS:** download `Campus-SV-<version>-arm64.zip` from the latest release, unzip, move `Campus SV.app` to Applications. The app is signed with a local certificate (not notarized): the first time, right-click → Open.
- **Android:** download `Campus-SV-<date>-arm64.apk` and open it; allow installing from this source once.

Installed apps check this repository for updates.

---

## Українська

### Навіщо цей форк

Ми щодня працюємо в T3 Code з багатьма довгими агентами одночасно: деякі чати живуть тижнями, деякі агенти запускають власних субагентів, деякі працюють за розкладом, коли за комп’ютером нікого немає. Оригінальна програма чудова, але для такої роботи в ній бракувало кількох потрібних нам речей.

Тож ми взяли оригінальний T3 Code за основу й **додаємо поверх його коду власні функції**. Решта лишається як в оригіналі, і ми регулярно переносимо його оновлення. Більшість наших доробок видно в наших режимах списку чатів і в налаштуваннях програми; режими оригіналу лишаються доступними.

### Що ми додали

1. [Організація багатьох чатів](#1-організація-багатьох-чатів)
2. [Видно, що роблять агенти](#2-видно-що-роблять-агенти)
3. [Довгі чати й пам’ять](#3-довгі-чати-й-память)
4. [Заплановані задачі](#4-заплановані-задачі)
5. [Плагіни й MCP-сервери Claude](#5-плагіни-й-mcp-сервери-claude)
6. [Застосунок для Android](#6-застосунок-для-android)
7. [Оновлення](#7-оновлення)
8. [Українська мова інтерфейсу](#8-українська-мова-інтерфейсу)
9. [Назва й іконка](#9-назва-й-іконка)

#### 1. Організація багатьох чатів

В оригіналі чати впорядковані за папками проєктів. Коли довгих чатів десятки, орієнтуватися стає важко, тому ми додали власні способи організації.

**Власні групи**
- Групи чатів, незалежні від папок проєктів: в одній групі можуть бути чати з різних проєктів.
- Ручний порядок чатів і груп. Під час перетягування лінія показує, куди саме встане елемент; кидок на заголовок групи переносить чат у її кінець.
- Видалення групи ніколи не видаляє її чати.
- Відповідь агента, прочитання чи завершення чату не переставляють його: порядок лишається твоїм.

**П’ять способів показу списку**
- Класичний (як в оригіналі), групи, папки, усі чати одним списком і за часом.
- Фільтр за періодом і вибір сортування.

**Субагенти й бічні чати**
- Чати, які агент запустив сам (субагенти), і бічні чати показуються під чатом, що їх запустив, а не змішуються з основним списком.

**Непрочитане й меню чату**
- «Позначити непрочитаним» навмисно повертає чат у непрочитані — як нагадування повернутися до нього.
- Повне стандартне меню чату (перейменувати, закріпити, відкласти, архівувати, видалити тощо) доступне в усіх наших режимах.

**Вікна й папки**
- На macOS будь-який чат можна відкрити в окремому вікні.
- Робочу папку для нового чату вибираєш одразу при його створенні. Налаштування «основна папка» тримає проєкти в одному місці: її проєкти показуються першими, і нові проєкти створюються в ній.

#### 2. Видно, що роблять агенти

Коли багато агентів працюють паралельно, треба одним поглядом бачити, кому з них потрібен ти.

**Статус на кожному чаті**
- Працює, потрібна відповідь (дозвіл або відповідь), помилка чи ліміт, готово, зупинено.
- «sub.a: N» означає, що чат свій хід завершив, а його субагенти чи фонові задачі ще працюють, і скільки їх.

**Кольори з теми**
- Кожен статус має колір, який можна змінити в темі. Телефон бере ті самі кольори, що й Mac.

**Статус у самому чаті**
- Поточна дія внизу чату («Виконується…», «Думає…») переливається кольором «Працює».
- Біля поля вводу — поточний стан і таймер ходу (на телефоні — лише поки агент працює).

**Контекст одним поглядом**
- Заповненість контексту чату у відсотках — і в списку чатів, і біля назви моделі.

#### 3. Довгі чати й пам’ять

Довгі чати рано чи пізно вичерпують контекст. Оригінал стискає їх автоматично, і при цьому можуть губитися важливі деталі. Ми додали керований цикл пам’яті.

**Промпти чату й шаблони**
- Кожен чат може мати власні промпти для збереження й відновлення пам’яті; шаблони пришвидшують налаштування нових чатів.

**Повний цикл пам’яті**
1. Перед стисненням агент записує знімок поточного стану у файл.
2. Знімок перевіряється.
3. Лише після цього контекст стискається.
4. Після стиснення агент читає знімок і продовжує з того місця, де зупинився.
- Запускається автоматично, коли контекст досягає заданого порогу (для всієї програми або окремого чату), або вручну покроково, з паузою й продовженням. Працює для чатів Claude і Codex.
- Наступний крок не починається, доки попередній не вдався, а один натиск ніколи не запускає цикл двічі.

**Спільний профіль пам’яті**
- Один профіль для всіх чатів, з підстановками на кшталт шляху до знімка й теки пам’яті.

**Вибрана модель — модель чату**
- Модель, вибрана в полі вводу, стає моделлю чату на сервері, тож нею користуються й повідомлення з інших чатів, запланованих задач і пристроїв.

#### 4. Заплановані задачі

В оригіналі заплановані задачі заховані глибоко в налаштуваннях. Ми дали їм окрему сторінку.

- Сторінка **«Заплановані»** на Mac і вкладка на телефоні: усі задачі за розкладом з усіх підключених Mac у порядку спрацювання, розділи «Сьогодні», «Завтра», «Пізніше», «Вимкнені й завершені», «Архів».
- У кожному рядку — час і дата, відлік («чер. 2г 10хв»), позначка повтору для повторюваних задач і чат, куди піде задача.
- Увімкнути чи вимкнути задачу просто в списку; змінити час чи повторення, запустити зараз, відкрити чат, архівувати чи видалити — з меню рядка.
- Архів (вимкнути й сховати) спільний для Mac і телефона.

#### 5. Плагіни й MCP-сервери Claude

Сесії Claude зазвичай підхоплюють усі плагіни й конектори, синхронізовані з акаунтом claude.ai. У програмі це не завжди потрібно.

- Режим у налаштуваннях Claude: брати плагіни з акаунта (як раніше) або керувати ними в програмі.
- У режимі «керувати в програмі»: вимкнути синхронізовані плагіни й конектори claude.ai, увімкнути лише вибрані, заблокувати окремі MCP-сервери.
- Власні сервери, налаштовані в Claude Code, не зачіпаються. Політики організації, якщо вони є, лишаються сильнішими.
- Діє лише в нових сесіях Claude у програмі; Claude Code у терміналі й акаунт claude.ai не змінюються.

#### 6. Застосунок для Android

**Та сама організація, що й на Mac**
- Групи, фільтри, непрочитане, контекст і кольори статусів працюють і на телефоні.

**Сповіщення без хмарних сервісів**
- Телефон тримає власне з’єднання з Mac і показує локальні сповіщення, коли чат готовий, чекає на тебе або завершився помилкою, з початком відповіді. Сторонні push-сервіси не використовуються.
- Тихе постійне сповіщення показує, за скількома чатами стежить застосунок, поки агенти працюють.
- Сповіщення можна вмикати й вимикати для кожної групи.

**Компактне використання**
- Одна картка на провайдера, один рядок на кожен ліміт (тижневий, 5-годинний, окремої моделі): скільки лишилось, коли скидання й темп.

**Новий чат у будь-якій папці на Mac**
- Вибрати проєкт з основної папки, створити там новий проєкт, перейти в будь-яку папку на Mac або почати тимчасовий чат без проєкту.

**Зручність**
- Вибір, які вкладки показувати внизу.
- Чернетки зберігаються, щойно виходиш із застосунку; поле вводу завжди очищується після надсилання.

#### 7. Оновлення

- Обидва застосунки оновлюються з цього репозиторію: Mac — через стандартне «Перевірити оновлення», телефон — через Налаштування → Оновлення Campus SV.
- Акаунт чи ключ не потрібні.

#### 8. Українська мова інтерфейсу

- Увесь інтерфейс доступний українською на Mac і телефоні: Налаштування → Загальні → Мова.
- Сталі ІТ-терміни (branch, commit, merge, pull request, skill, prompt, token…) лишаються англійською — так, як їх справді кажуть.

#### 9. Назва й іконка

- Правила торговельної марки оригіналу не дозволяють форкам використовувати назву й логотип T3, тому форк має власні назву й іконку. Внутрішні ідентифікатори застосунків лишаються тими самими, щоб наявні встановлення й дані працювали далі.

### Встановлення

- **macOS:** завантаж `Campus-SV-<версія>-arm64.zip` з останнього релізу, розпакуй, перенеси `Campus SV.app` у «Програми». Застосунок підписаний локальним сертифікатом (без нотаризації): уперше — правий клік → «Відкрити».
- **Android:** завантаж `Campus-SV-<дата>-arm64.apk` і відкрий; один раз дозволь встановлення з цього джерела.

Встановлені застосунки самі перевіряють оновлення в цьому репозиторії.
