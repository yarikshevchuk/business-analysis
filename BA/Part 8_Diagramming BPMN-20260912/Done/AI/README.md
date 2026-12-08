# Частина 8. BPMN-діаграма процесу «Питання до AI-помічника» (AI)

**Проєкт:** «VNS» · **Команда:** «20/80» · **Мова діаграми:** англійська, як в артефактах Частин 5–6
**Процес:** UC-1 «Ask the AI assistant a question about a lecture» з відхиленнями EXT-1, EXT-2, EXT-3 (Частина 5, AI).

> Тексту завдання до Частини 8 нема. У `Diagramming BPMN/BPMN diagram - samples  templates.docx` є два зразки, постер BPMN 2.0 і перелік інструментів. Діаграму зроблено за ними. Зміст узято з UC-1 Частини 5 (AI) і з діаграм Частини 6 (AI).

## Артефакт (`Artifacts/`)

| Файл | Що це |
|---|---|
| `1. BPMN Diagram_VNS.drawio` | редагований файл для draw.io (`app.diagrams.net` з переліку інструментів) |
| `1. BPMN Diagram_VNS.png` | рендер цього самого `.drawio` у diagrams.net (масштаб 1.5, 5208×1143), тому PNG і файл збігаються |

Звіт: `Report/ШІ-23_БА_Part8.docx` (титульна сторінка + діаграма).

## Учасник і система

| На діаграмі | Що це |
|---|---|
| пул **Student** | єдиний актор (за правкою викладача) |
| завдання з **іконкою людини** (user task) | дії студента: `Choose “Ask a question”…`, `Type the question…`, `Read the answer…` |
| завдання з **шестернею** (service task) | кроки, які автоматично виконує система **VNS**; вони записані в той самий бізнес-потік |
| текстова анотація в лівому верхньому куті | пояснює ці позначки просто на діаграмі |

Окремих пулів чи доріжок для VNS і LLM API немає. VNS — це система, у якій іде процес, а не учасник. LLM API — зовнішній сервіс, до якого VNS звертається в завданні `Request the answer from the external LLM API`. Тому на діаграмі немає й message flow: усі кроки з'єднані sequence flow.

## Як читати діаграму

| Що на діаграмі | UC-1 (Частина 5, AI) | Пояснення |
|---|---|---|
| `Lecture page is open` → 👤 `Choose “Ask a question” in the AI panel` → 👤 `Type the question and press “Ask”` | кроки 1–2 | дії студента |
| ⚙ `Look up today’s AI requests of the student` + сховище `Daily usage` | перед кроком 3 | читає ліміт |
| XOR `Requests left?`: **no** → ⚙ `Show “Daily AI limit reached”` → кінець `No answer (EXT-3)` | **EXT-3** | запит до LLM не надсилається |
| parallel `+` (fork) | кроки 3 і 4 | дві незалежні перевірки одночасно |
| верхня гілка ⚙ `Find the slides…` + сховище `Course slides (pgvector)` | крок 4 | пошук слайдів; стрілка асоціації даних іде від сховища до завдання, бо слайди лише читаються |
| XOR `Slides found?`: **no** → ⚙ `Show “Not found in the course materials”` → **terminate end** `No answer (EXT-1)` | **EXT-1** | без слайдів відповіді немає, тому зупиняється **весь** процес, також паралельна гілка |
| нижня гілка ⚙ `Check whether the question asks for a graded lab` + сховище `AI settings and graded labs` | крок 3 | правило: AI не пише готових розв'язків оцінюваних лаб |
| XOR `Graded lab?`: **yes** → ⚙ `Allow only hints in the answer` → XOR merge | **EXT-2** | процес **продовжується**, лише з підказками |
| parallel `+` (join) | — | чекає обидві гілки |
| XOR merge → ⚙ `Request the answer from the external LLM API` | крок 5 | XOR merge стоїть, бо сюди повертається повтор |
| граничні події на завданні: помилка `LLM API unavailable` і таймер `30 s without an answer` | крок 5 | обидві перериваючі (суцільна подвійна межа): зупиняють завдання і ведуть у потік винятку |
| XOR merge → XOR `Attempts left?`: **yes** → знову `Request the answer…` (**retry**) | припущення | повтор, коли до LLM API не вдалося достукатися |
| `Attempts left?` **no** → ⚙ `Show “The assistant did not answer, try again later”` → кінець `No answer, request not counted` | припущення | спроби вичерпано; запит у ліміт не рахується |
| ⚙ `Create the answer with links to the slides` | кроки 5–6 (UC-2) | |
| ⚙ `Count the request in the daily usage` + запис у `Daily usage` | — | рахується лише створена відповідь |
| XOR `Requests left today?` → ⚙ `Add “N requests left today”` / ⚙ `Add “Daily limit reached, new questions tomorrow”` → XOR merge | — | те саме рішення, що й у діаграмі діяльності Частини 6 (AI) |
| ⚙ `Show the answer with slide links, marked “AI-generated”` → 👤 `Read the answer and open the linked slides` → кінець `Answer read` | кроки 6–7 | |

👤 — user task, ⚙ — service task.

## Правки

| Зауваження | Як було | Як стало |
|---|---|---|
| (до версії Manual, застосовано й тут) прибрати event-based gateway | студент чекав одне з 4 повідомлень; платформа — відповідь LLM або таймер | event-based шлюзів немає; таймаут — гранична подія на завданні |
| (до версії Manual, застосовано й тут) додати retry, коли до зовнішнього сервісу не достукатися | таймаут → «try again» → студент сам питає знову | `LLM API unavailable` / `30 s without an answer` → `Attempts left?` → автоматичний повтор |
| **викладач:** залишити лише студента як актора, а VNS — це система, яку треба прописати в бізнес-флоу | пул `VNS` з доріжками `Student` і `VNS platform`, окремий пул `LLM API` з message flow | один пул `Student`; кроки VNS — service tasks у тому самому потоці; LLM API — лише назва в завданні, без пулу |

## Чим відрізняється від версії Manual

| Тема | Manual | AI-версія |
|---|---|---|
| Прецедент | UC-04 | UC-1 (Частина 5, AI) |
| Паралельність | fork: повідомлення «answer is being prepared» і перевірки; без join | fork + join: пошук слайдів і перевірка оцінюваної лаби, як у діаграмі діяльності Частини 6 (AI) |
| «Слайдів немає» | звичайний кінець | **terminate end event**: зупиняє і паралельну гілку |
| Ліміт | лог запитів записується в кінці | підрахунок після створення відповіді і рішення `Requests left today?` |
| Персональні дані | окрема дія `Remove personal data (BR-03)` | нема: в UC-1 (AI) такого правила немає |
| Сховища | `AI usage records`, `Slide index` | `Daily usage`, `Course slides (pgvector)`, `AI settings and graded labs` |

## Що з чого узято

| Взято | Звідки |
|---|---|
| процес, кроки, EXT-1, EXT-2, EXT-3 | `Part 5 / AI / 2. Use Case Scenarios_VNS`, UC-1 |
| «Ask a question» серед AI-інструментів, рішення `Requests left today?` | `Part 6 / AI / 4. Activity Diagram_VNS` |
| 30 с до таймауту | `Part 6 / AI / README.md`, припущення 1 |
| сховища | класи `DailyUsage`, `Slide`, `AiSettings`, `Lab` (Частина 5, AI) і таблиці `daily_usage`, `slide`, `ai_settings`, `lab` (компонентна діаграма Частини 6, AI); pgvector з `Ідея_проекту.md`, 7.1 |
| актор | Student з UC-діаграми Частини 5 (AI) |
| нотація | зразки й постер BPMN 2.0 з шаблону; фігури BPMN з draw.io |

## Перевірка за методичними матеріалами

Діаграму перевірено за специфікацією OMG BPMN 2.0.2 і за «BPMN 2.0 by Example» (OMG, 2010).

| Правило | Де в специфікації | Як виконано |
|---|---|---|
| пул — це учасник; процес одного учасника малюють в одному пулі, без message flow | с. 40–41, 111 | один пул `Student`; усі зв'язки — sequence flow |
| user task виконує людина в системі, service task — сам сервіс (система) | с. 156, 160 | 3 user tasks студента, 14 service tasks VNS |
| текстова анотація пояснює діаграму і не впливає на потік | с. 69 | анотація про позначки завдань |
| перериваюча гранична подія (суцільна межа) зупиняє завдання і веде в потік винятку | с. 253–254 | `LLM API unavailable` (error) і `30 s without an answer` (timer) |
| кілька вхідних потоків в одне завдання — «uncontrolled flow»; щоб злити потоки, спершу ставлять шлюз | с. 151 | потоки зливаються лише в шлюзах; кожен шлюз або розгалужує, або зливає |
| стрілка асоціації даних показує, куди йдуть дані: читання — від сховища, запис — до сховища | с. 220 | 3 читання, 1 запис (`Count the request…` → `Daily usage`) |
| terminate end event зупиняє всі активні гілки процесу | с. 279 | `No answer (EXT-1)`: без нього parallel join чекав би вічно |

За прикладами з «BPMN by Example» (розд. 5) завдання названо «дієслово + об'єкт», а події — станом.

## Припущення (їх треба підтвердити в команді)

1. **30 с** на відповідь LLM, **3 спроби** загалом і текст «The assistant did not answer, try again later»: у вимогах їх нема.
2. **Тексти повідомлень про ліміт** («N requests left today», «Daily limit reached, new questions tomorrow») узгоджено з діаграмою діяльності Частини 6 (AI), але в Частині 5 їх нема.
3. Процес починається зі сторінки лекції: вхід (UC-7) і ввімкнення AI викладачем (UC-8) — передумови UC-1, їх не показано.
4. У діаграмі діяльності Частини 6 (AI) після таймауту студент сам вирішує, чи питати знову. Тут повтор автоматичний; цикл студента прибрано.
5. `.drawio` згенеровано скриптом і відрендерено в diagrams.net (viewer), у редакторі draw.io вручну не відкривався.
