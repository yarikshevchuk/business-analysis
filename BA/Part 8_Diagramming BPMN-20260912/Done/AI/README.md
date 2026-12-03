# Частина 8. BPMN-діаграма процесу «Питання до AI-помічника» (AI)

**Проєкт:** «VNS» · **Команда:** «20/80» · **Мова діаграми:** англійська, як в артефактах Частин 5–6
**Процес:** UC-1 «Ask the AI assistant a question about a lecture» з відхиленнями EXT-1, EXT-2, EXT-3 (Частина 5, AI).

> Тексту завдання до Частини 8 нема. У `Diagramming BPMN/BPMN diagram - samples  templates.docx` є два зразки, постер BPMN 2.0 і перелік інструментів. Діаграму зроблено за ними. Зміст узято з UC-1 Частини 5 (AI) і з діаграм Частини 6 (AI).

## Артефакт (`Artifacts/`)

| Файл | Що це |
|---|---|
| `1. BPMN Diagram_VNS.drawio` | редагований файл для draw.io (`app.diagrams.net` з переліку інструментів) |
| `1. BPMN Diagram_VNS.png` | рендер цього самого `.drawio` у diagrams.net (масштаб 1.5, 5193×1758), тому PNG і файл збігаються |

## Учасники (pools)

| Pool | Звідки |
|---|---|
| **Student** | актор Student, UC-1 |
| **VNS platform (AI assistant)** | система; всередині один суцільний потік, без доріжок по сервісах (як у діаграмі діяльності Частини 6, AI) |
| **LLM API** | актор External LLM API; чорна скринька: видно лише два повідомлення |

## Як читати діаграму

### Student
1. `Lecture page is open` → `Choose “Ask a question” in the AI panel` → XOR-злиття → send task `Type the question and press “Ask”`. Від нього message flow іде до платформи. XOR-злиття стоїть тут, бо в це місце повертається цикл `Ask again?`: так у завдання входить один потік, а не два (у специфікації це «uncontrolled flow»).
2. **Event-based gateway**: студент чекає на те повідомлення, яке прийде першим:
   - `Answer received` → `Read the answer and open the linked slides` → кінець;
   - `“Try again” message received` → XOR `Ask again?`: **yes** повертає до XOR-злиття перед введенням питання (цикл), **no** закінчує процес;
   - `“Not found” message received` → кінець `No answer (EXT-1)`;
   - `“Limit reached” message received` → кінець `No answer (EXT-3)`.

### VNS platform
| Що на діаграмі | UC-1 (Частина 5, AI) | Пояснення |
|---|---|---|
| message start `Question received` | крок 2 | процес стартує з повідомлення студента |
| `Look up today’s AI requests of the student` + сховище `Daily usage` | перед кроком 3 | читає ліміт |
| XOR `Requests left?`: **no** → send `“Daily AI limit reached”` → кінець | **EXT-3** | запит до LLM не надсилається |
| parallel `+` (fork) | кроки 3 і 4 | дві незалежні перевірки одночасно |
| верхня гілка `Find the slides…` + сховище `Course slides (pgvector)` | крок 4 | пошук слайдів; стрілка асоціації даних іде від сховища до завдання, бо завдання слайди лише читає |
| XOR `Slides found?`: **no** → send `“Not found in the course materials”` → **terminate end** `Search failed` | **EXT-1** | без слайдів відповіді немає, тому зупиняється **весь** процес, також паралельна гілка |
| нижня гілка `Check whether the question asks for a graded lab` + сховище `AI settings and graded labs` | крок 3 | правило: AI не пише готових розв'язків оцінюваних лаб |
| XOR `Graded lab?`: **yes** → `Allow only hints in the answer` | **EXT-2** | процес **продовжується**, лише з підказками |
| parallel `+` (join) | — | чекає обидві гілки |
| send `Send the question and the found slides to the LLM API` | крок 5 | message flow до pool `LLM API` |
| event-based gateway: `LLM answer received` або таймер `30 s without an answer` | крок 5 | що станеться першим |
| таймер → send `“The assistant did not answer, try again”` → кінець `No answer, request not counted` | припущення | у студента вмикається цикл `Ask again?` |
| `Create the answer with links to the slides` | кроки 5–6 (UC-2) | |
| `Count the request in the daily usage` + запис у `Daily usage` | — | рахується лише створена відповідь |
| XOR `Requests left today?` → `Add “N requests left today”` / `Add “Daily limit reached, new questions tomorrow”` → XOR merge | — | те саме рішення, що й у діаграмі діяльності Частини 6 (AI) |
| send `Send the answer with slide links, marked “AI-generated”` → кінець `Answer shown` | кроки 6–7 | message flow до `Answer received` у студента |

## Чим відрізняється від версії Manual

| Тема | Manual | AI-версія |
|---|---|---|
| Прецедент | UC-04 | UC-1 (Частина 5, AI) |
| Паралельність | fork: повідомлення «answer is being prepared» і перевірки; без join | fork + join: пошук слайдів і перевірка оцінюваної лаби, як у діаграмі діяльності Частини 6 (AI) |
| «Слайдів немає» | звичайний кінець | **terminate end event**: зупиняє і паралельну гілку |
| Повідомлення студенту | лише відповідь; помилки — кінцеві події без повідомлень | кожен результат має message flow; студент чекає через event-based gateway |
| Таймаут LLM | кінець «not available» | повідомлення «try again» і цикл `Ask again?` у студента |
| Ліміт | лог запитів записується в кінці | підрахунок після створення відповіді і рішення `Requests left today?` |
| Персональні дані | окрема дія `Remove personal data (BR-03)` | нема: в UC-1 (AI) такого правила немає |
| Сховища | `AI usage records`, `Slide index` | `Daily usage`, `Course slides (pgvector)`, `AI settings and graded labs` |

## Що з чого узято

| Взято | Звідки |
|---|---|
| процес, кроки, EXT-1, EXT-2, EXT-3 | `Part 5 / AI / 2. Use Case Scenarios_VNS`, UC-1 |
| «Ask a question» серед AI-інструментів, цикл «try again», рішення `Requests left today?` | `Part 6 / AI / 4. Activity Diagram_VNS` |
| 30 с до таймауту | `Part 6 / AI / README.md`, припущення 1 |
| сховища | класи `DailyUsage`, `Slide`, `AiSettings`, `Lab` (Частина 5, AI) і таблиці `daily_usage`, `slide`, `ai_settings`, `lab` (компонентна діаграма Частини 6, AI); pgvector з `Ідея_проекту.md`, 7.1 |
| учасники | актори UC-діаграми Частини 5 (AI) |
| нотація | зразки й постер BPMN 2.0 з шаблону; фігури BPMN з draw.io |

## Перевірка за методичними матеріалами

Діаграму перевірено за специфікацією OMG BPMN 2.0.2 і за «BPMN 2.0 by Example» (OMG, 2010).

| Правило | Де в специфікації | Як виконано |
|---|---|---|
| message flow з'єднує лише різні пули; sequence flow не перетинає межу пулу | с. 40–41, 245 | 7 message flow, кожен між різними пулами |
| чорна скринька (`LLM API`) не має sequence flow; message flow приєднуються до її межі | с. 111 | так |
| message start event може бути лише ціллю message flow; end event не може бути ціллю | с. 245, 248 | `Question received` — ціль; кожне повідомлення надсилає send task |
| event-based gateway: ≥2 виходи без умов; виходи ведуть на проміжні події Message або Timer; ці події не мають інших вхідних потоків | с. 296–297 | обидва шлюзи (Student, після запиту до LLM) |
| у message intermediate event входить не більше одного message flow | с. 258 | так |
| кілька вхідних потоків в одне завдання — «uncontrolled flow»; щоб злити потоки, спершу ставлять шлюз | с. 151 | потоки зливаються лише в шлюзах |
| стрілка асоціації даних показує, куди йдуть дані: читання — від сховища, запис — до сховища | с. 220 | 3 читання, 1 запис (`Count the request…` → `Daily usage`) |
| terminate end event зупиняє всі активні гілки процесу | с. 279 | `Search failed`: без нього parallel join чекав би вічно |

Структура така сама, як у прикладі «Pizza Collaboration» з «BPMN by Example» (с. 4):
- клієнт після send task чекає через event-based gateway;
- постачальник стартує з message start event;
- завдання названо «дієслово + об'єкт», а події — станом.

## Припущення (їх треба підтвердити в команді)

1. **30 с** на відповідь LLM і текст «The assistant did not answer, try again»: у вимогах їх нема.
2. **Тексти повідомлень про ліміт** («N requests left today», «Daily limit reached, new questions tomorrow») узгоджено з діаграмою діяльності Частини 6 (AI), але в Частині 5 їх нема.
3. Процес починається зі сторінки лекції: вхід (UC-7) і ввімкнення AI викладачем (UC-8) — передумови UC-1, їх не показано.
4. `.drawio` згенеровано скриптом і відрендерено в diagrams.net (viewer), у редакторі draw.io вручну не відкривався.
