<!--
CO_OP_TRANSLATOR_METADATA:
{
  "original_hash": "c688385d15dd3645e924ea0ffee8967f",
  "translation_date": "2025-10-30T23:54:41+00:00",
  "source_file": "2-js-basics/3-making-decisions/README.md",
  "language_code": "uk"
}
-->
# Основи JavaScript: Прийняття рішень

![Основи JavaScript - Прийняття рішень](../../../../translated_images/webdev101-js-decisions.69e1b20f272dd1f0b1cb2f8adaff3ed2a77c4f91db96d8a0594132a353fa189a.uk.png)

> Скетчнот від [Tomomi Imura](https://twitter.com/girlie_mac)

```mermaid
journey
    title Your JavaScript Decision-Making Adventure
    section Foundation
      Boolean Values: 5: You
      Comparison Operators: 4: You
      Logical Thinking: 5: You
    section Basic Decisions
      If Statements: 4: You
      If-Else Logic: 5: You
      Switch Statements: 4: You
    section Advanced Logic
      Logical Operators: 5: You
      Complex Conditions: 4: You
      Ternary Expressions: 5: You
```

Чи замислювалися ви коли-небудь, як програми приймають розумні рішення? Наприклад, як навігаційна система обирає найшвидший маршрут або як термостат вирішує, коли увімкнути опалення? Це основна концепція прийняття рішень у програмуванні.

Так само, як Аналітична машина Чарльза Беббіджа була створена для виконання різних послідовностей операцій залежно від умов, сучасні програми на JavaScript повинні приймати рішення, виходячи з різних обставин. Ця здатність розгалужуватися і приймати рішення перетворює статичний код на чутливі, інтелектуальні програми.

У цьому уроці ви навчитеся реалізовувати умовну логіку у своїх програмах. Ми розглянемо умовні оператори, оператори порівняння та логічні вирази, які дозволяють вашому коду оцінювати ситуації та відповідно реагувати.

## Тест перед лекцією

[Тест перед лекцією](https://ff-quizzes.netlify.app/web/quiz/11)

Здатність приймати рішення та контролювати потік програми є фундаментальним аспектом програмування. У цьому розділі ми розглянемо, як контролювати шлях виконання ваших програм на JavaScript за допомогою булевих значень та умовної логіки.

[![Прийняття рішень](https://img.youtube.com/vi/SxTp8j-fMMY/0.jpg)](https://youtube.com/watch?v=SxTp8j-fMMY "Прийняття рішень")

> 🎥 Натисніть на зображення вище, щоб переглянути відео про прийняття рішень.

> Ви можете пройти цей урок на [Microsoft Learn](https://docs.microsoft.com/learn/modules/web-development-101-if-else/?WT.mc_id=academic-77807-sagibbon)!

```mermaid
mindmap
  root((Decision Making))
    Boolean Logic
      true/false
      Comparison results
      Logical expressions
    Conditional Statements
      if statements
        Single condition
        Code execution
      if-else
        Two paths
        Alternative actions
      switch
        Multiple options
        Clean structure
    Operators
      Comparison
        === !== < > <= >=
        Value relationships
      Logical
        && || !
        Combine conditions
    Advanced Patterns
      Ternary
        ? : syntax
        Inline decisions
      Complex Logic
        Nested conditions
        Multiple criteria
```

## Короткий огляд булевих значень

Перед тим як розглядати прийняття рішень, давайте повернемося до булевих значень з нашого попереднього уроку. Названі на честь математика Джорджа Буля, ці значення представляють двійкові стани – або `true`, або `false`. Тут немає неоднозначності, немає середнього значення.

Ці двійкові значення є основою всієї обчислювальної логіки. Кожне рішення, яке приймає ваша програма, в кінцевому підсумку зводиться до булевої оцінки.

Створення булевих змінних є простим:

```javascript
let myTrueBool = true;
let myFalseBool = false;
```

Це створює дві змінні з явними булевими значеннями.

✅ Булеві значення названі на честь англійського математика, філософа та логіка Джорджа Буля (1815–1864).

## Оператори порівняння та булеві значення

На практиці ви рідко будете вручну встановлювати булеві значення. Замість цього ви будете генерувати їх, оцінюючи умови: "Чи це число більше за те?" або "Чи ці значення рівні?"

Оператори порівняння дозволяють виконувати ці оцінки. Вони порівнюють значення та повертають булеві результати на основі відношення між операндами.

| Символ | Опис                                                                                                                                                   | Приклад            |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------ |
| `<`    | **Менше ніж**: Порівнює два значення і повертає булеве значення `true`, якщо значення зліва менше за значення справа                                   | `5 < 6 // true`    |
| `<=`   | **Менше або дорівнює**: Порівнює два значення і повертає булеве значення `true`, якщо значення зліва менше або дорівнює значенню справа                | `5 <= 6 // true`   |
| `>`    | **Більше ніж**: Порівнює два значення і повертає булеве значення `true`, якщо значення зліва більше за значення справа                                 | `5 > 6 // false`   |
| `>=`   | **Більше або дорівнює**: Порівнює два значення і повертає булеве значення `true`, якщо значення зліва більше або дорівнює значенню справа              | `5 >= 6 // false`  |
| `===`  | **Строга рівність**: Порівнює два значення і повертає булеве значення `true`, якщо значення справа і зліва рівні І мають однаковий тип даних           | `5 === 6 // false` |
| `!==`  | **Нерівність**: Порівнює два значення і повертає протилежне булеве значення тому, що повернув би оператор строгої рівності                            | `5 !== 6 // true`  |

✅ Перевірте свої знання, написавши кілька порівнянь у консолі браузера. Чи здивували вас якісь отримані дані?

```mermaid
flowchart LR
    A["🔢 Values"] --> B["⚖️ Comparison"]
    B --> C["✅ Boolean Result"]
    
    D["5"] --> E["< 6"]
    E --> F["true"]
    
    G["10"] --> H["=== '10'"]
    H --> I["false"]
    
    J["'hello'"] --> K["!== 'world'"]
    K --> L["true"]
    
    M["📋 Operator Types"] --> M1["Equality: === !=="]
    M --> M2["Relational: < > <= >="]
    M --> M3["Strict vs Loose"]
    
    style A fill:#e3f2fd
    style C fill:#e8f5e8
    style M fill:#fff3e0
```

### 🧠 **Перевірка майстерності порівняння: Розуміння булевої логіки**

**Перевірте своє розуміння порівнянь:**
- Чому, на вашу думку, `===` (строга рівність) зазвичай віддається перевага над `==` (нестрога рівність)?
- Чи можете ви передбачити, що поверне `5 === '5'`? А як щодо `5 == '5'`?
- У чому різниця між `!==` і `!=`?

```mermaid
stateDiagram-v2
    [*] --> Comparison: Two values
    Comparison --> StrictEqual: === or !==
    Comparison --> Relational: < > <= >=
    
    StrictEqual --> TypeCheck: Check type AND value
    Relational --> NumberCompare: Convert to numbers
    
    TypeCheck --> BooleanResult: true or false
    NumberCompare --> BooleanResult
    
    note right of StrictEqual
        Preferred approach
        No type conversion
    end note
    
    note right of Relational
        Useful for ranges
        Numerical comparisons
    end note
```

> **Порада**: Завжди використовуйте `===` і `!==` для перевірки рівності, якщо вам не потрібне явне перетворення типів. Це запобігає несподіваній поведінці!

## Оператор if

Оператор `if` схожий на запитання у вашому коді. "Якщо ця умова істинна, тоді виконай це." Це, мабуть, найважливіший інструмент, який ви будете використовувати для прийняття рішень у JavaScript.

Ось як це працює:

```javascript
if (condition) {
  // Condition is true. Code in this block will run.
}
```

Умова розміщується всередині круглих дужок, і якщо вона `true`, JavaScript виконує код всередині фігурних дужок. Якщо вона `false`, JavaScript просто пропускає цей блок.

Ви часто будете використовувати оператори порівняння для створення цих умов. Давайте розглянемо практичний приклад:

```javascript
let currentMoney = 1000;
let laptopPrice = 800;

if (currentMoney >= laptopPrice) {
  // Condition is true. Code in this block will run.
  console.log("Getting a new laptop!");
}
```

Оскільки `1000 >= 800` оцінюється як `true`, код всередині блоку виконується, і в консолі з'являється "Купую новий ноутбук!"

```mermaid
flowchart TD
    A["🚀 Program Start"] --> B{"💰 currentMoney >= laptopPrice?"}
    B -->|true| C["🎉 'Getting a new laptop!'"]
    B -->|false| D["⏭️ Skip code block"]
    C --> E["📋 Continue program"]
    D --> E
    
    F["📊 If Statement Structure"] --> F1["if (condition) {"]
    F1 --> F2["  // code to run if true"]
    F2 --> F3["}"]
    
    style B fill:#fff3e0
    style C fill:#e8f5e8
    style D fill:#ffebee
    style F fill:#e3f2fd
```

## Оператор if..else

Але що, якщо ви хочете, щоб ваша програма робила щось інше, коли умова є хибною? Ось тут і з'являється `else` – це як запасний план.

Оператор `else` дозволяє вам сказати: "Якщо ця умова не є істинною, зроби щось інше."

```javascript
let currentMoney = 500;
let laptopPrice = 800;

if (currentMoney >= laptopPrice) {
  // Condition is true. Code in this block will run.
  console.log("Getting a new laptop!");
} else {
  // Condition is false. Code in this block will run.
  console.log("Can't afford a new laptop, yet!");
}
```

Тепер, оскільки `500 >= 800` є `false`, JavaScript пропускає перший блок і виконує блок `else`. У консолі ви побачите "Поки що не можу дозволити собі новий ноутбук!"

✅ Перевірте своє розуміння цього коду та наступного, запустивши його в консолі браузера. Змініть значення змінних currentMoney і laptopPrice, щоб змінити результат `console.log()`.

### 🎯 **Перевірка логіки if-else: Розгалуження шляхів**

**Оцініть своє розуміння умовної логіки:**
- Що станеться, якщо `currentMoney` точно дорівнює `laptopPrice`?
- Чи можете ви придумати реальний сценарій, де логіка if-else була б корисною?
- Як ви могли б розширити це для обробки кількох діапазонів цін?

```mermaid
flowchart TD
    A["🔍 Evaluate Condition"] --> B{"Condition True?"}
    B -->|Yes| C["📤 Execute IF block"]
    B -->|No| D["📥 Execute ELSE block"]
    
    C --> E["✅ One path taken"]
    D --> E
    
    F["🌐 Real-world Examples"] --> F1["User login status"]
    F --> F2["Age verification"]
    F --> F3["Form validation"]
    F --> F4["Game state changes"]
    
    style B fill:#fff3e0
    style C fill:#e8f5e8
    style D fill:#e3f2fd
    style F fill:#f3e5f5
```

> **Ключове розуміння**: If-else гарантує, що буде обраний лише один шлях. Це забезпечує, що ваша програма завжди реагує на будь-яку умову!

## Оператор switch

Іноді вам потрібно порівняти одне значення з кількома варіантами. Хоча ви могли б використовувати кілька операторів `if..else`, цей підхід стає громіздким. Оператор `switch` забезпечує більш чисту структуру для обробки кількох дискретних значень.

Концепція нагадує механічні комутаційні системи, які використовувалися в ранніх телефонних станціях – одне вхідне значення визначає, який конкретний шлях буде виконано.

```javascript
switch (expression) {
  case x:
    // code block
    break;
  case y:
    // code block
    break;
  default:
    // code block
}
```

Ось як це структуровано:
- JavaScript оцінює вираз один раз
- Він переглядає кожен `case`, щоб знайти збіг
- Коли знаходить збіг, виконує цей блок коду
- `break` каже JavaScript зупинитися і вийти з switch
- Якщо жоден з випадків не збігається, виконується блок `default` (якщо він є)

```javascript
// Program using switch statement for day of week
let dayNumber = 2;
let dayName;

switch (dayNumber) {
  case 1:
    dayName = "Monday";
    break;
  case 2:
    dayName = "Tuesday";
    break;
  case 3:
    dayName = "Wednesday";
    break;
  default:
    dayName = "Unknown day";
    break;
}
console.log(`Today is ${dayName}`);
```

У цьому прикладі JavaScript бачить, що `dayNumber` дорівнює `2`, знаходить відповідний `case 2`, встановлює `dayName` як "Вівторок" і виходить з switch. Результат? У консолі з'являється "Сьогодні вівторок".

```mermaid
flowchart TD
    A["📥 switch(expression)"] --> B["🔍 Evaluate once"]
    B --> C{"Match case 1?"}
    C -->|Yes| D["📋 Execute case 1"]
    C -->|No| E{"Match case 2?"}
    E -->|Yes| F["📋 Execute case 2"]
    E -->|No| G{"Match case 3?"}
    G -->|Yes| H["📋 Execute case 3"]
    G -->|No| I["📋 Execute default"]
    
    D --> J["🛑 break"]
    F --> K["🛑 break"]
    H --> L["🛑 break"]
    
    J --> M["✅ Exit switch"]
    K --> M
    L --> M
    I --> M
    
    style A fill:#e3f2fd
    style B fill:#fff3e0
    style M fill:#e8f5e8
```

✅ Перевірте своє розуміння цього коду та наступного, запустивши його в консолі браузера. Змініть значення змінної a, щоб змінити результат `console.log()`.

### 🔄 **Перевірка майстерності switch: Багато варіантів**

**Перевірте своє розуміння switch:**
- Що станеться, якщо ви забудете додати оператор `break`?
- Коли ви б використали `switch` замість кількох операторів if-else?
- Чому блок `default` корисний, навіть якщо ви думаєте, що охопили всі можливості?

```mermaid
pie title "When to Use Each Decision Structure"
    "Simple if-else" : 40
    "Complex if-else chains" : 25
    "Switch statements" : 20
    "Ternary operators" : 15
```

> **Найкраща практика**: Використовуйте `switch`, коли порівнюєте одну змінну з кількома конкретними значеннями. Використовуйте `if-else` для перевірки діапазонів або складних умов!

## Логічні оператори та булеві значення

Складні рішення часто вимагають оцінки кількох умов одночасно. Так само, як булева алгебра дозволяє математикам комбінувати логічні вирази, програмування надає логічні оператори для з'єднання кількох булевих умов.

Ці оператори дозволяють створювати складну умовну логіку, комбінуючи прості оцінки true/false.

| Символ | Опис                                                                                     | Приклад                                                                 |
| ------ | ----------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `&&`   | **Логічне І**: Порівнює два булеві вирази. Повертає true **лише**, якщо обидві сторони істинні | `(5 > 3) && (5 < 10) // Обидві сторони істинні. Повертає true` |
| `\|\|` | **Логічне АБО**: Порівнює два булеві вирази. Повертає true, якщо хоча б одна сторона істинна | `(5 > 10) \|\| (5 < 10) // Одна сторона хибна, інша істинна. Повертає true` |
| `!`    | **Логічне НЕ**: Повертає протилежне значення булевого виразу                             | `!(5 > 10) // 5 не більше за 10, тому "!" робить це true`         |

Ці оператори дозволяють комбінувати умови корисними способами:
- І (`&&`) означає, що обидві умови повинні бути істинними
- АБО (`||`) означає, що хоча б одна умова повинна бути істинною  
- НЕ (`!`) перевертає true на false (і навпаки)

```mermaid
flowchart LR
    A["🔗 Logical Operators"] --> B["&& AND"]
    A --> C["|| OR"]
    A --> D["! NOT"]
    
    B --> B1["Both must be true"]
    B --> B2["true && true = true"]
    B --> B3["true && false = false"]
    
    C --> C1["At least one true"]
    C --> C2["true || false = true"]
    C --> C3["false || false = false"]
    
    D --> D1["Flips the value"]
    D --> D2["!true = false"]
    D --> D3["!false = true"]
    
    E["🌍 Real Examples"] --> E1["Age >= 18 && hasLicense"]
    E --> E2["isWeekend || isHoliday"]
    E --> E3["!isLoggedIn"]
    
    style A fill:#e3f2fd
    style B fill:#e8f5e8
    style C fill:#fff3e0
    style D fill:#f3e5f5
    style E fill:#e0f2f1
```

## Умови та рішення з логічними операторами

Давайте подивимося, як ці логічні оператори працюють на практиці:

```javascript
let currentMoney = 600;
let laptopPrice = 800;
let laptopDiscountPrice = laptopPrice - (laptopPrice * 0.2); // Laptop price at 20 percent off

if (currentMoney >= laptopPrice || currentMoney >= laptopDiscountPrice) {
  // Condition is true. Code in this block will run.
  console.log("Getting a new laptop!");
} else {
  // Condition is false. Code in this block will run.
  console.log("Can't afford a new laptop, yet!");
}
```

У цьому прикладі: ми розраховуємо ціну зі знижкою 20% (640), а потім оцінюємо, чи наші доступні кошти покривають повну ціну АБО ціну зі знижкою. Оскільки 600 відповідає порогу ціни зі знижкою 640, умова оцінюється як true.

### 🧮 **Перевірка логічних операторів: Комбінування умов**

**Перевірте своє розуміння логічних операторів:**
- У виразі `A && B`, що станеться, якщо A є хибним? Чи буде B взагалі оцінюватися?
- Чи можете ви придумати ситуацію, де вам знадобляться всі три оператори (&&, ||, !)?
- У чому різниця між `!user.isActive` і `user.isActive !== true`?

```mermaid
stateDiagram-v2
    [*] --> EvaluateA: A && B
    EvaluateA --> CheckB: A is true
    EvaluateA --> ReturnFalse: A is false
    CheckB --> ReturnTrue: B is true
    CheckB --> ReturnFalse: B is false
    
    [*] --> EvaluateC: A || B
    EvaluateC --> ReturnTrue: A is true
    EvaluateC --> CheckD: A is false
    CheckD --> ReturnTrue: B is true
    CheckD --> ReturnFalse: B is false
    
    note right of EvaluateA
        Short-circuit evaluation:
        If A is false, B is never checked
    end note
```

> **Порада щодо продуктивності**: JavaScript використовує "коротке оцінювання" - у `A && B`, якщо A є хибним, B навіть не буде оцінюватися. Використовуйте це на свою користь!

### Оператор заперечення

Іноді легше думати про те, коли щось НЕ є істинним. Наприклад, замість того, щоб запитувати "Чи користувач увійшов у систему?", ви можете запитати "Чи користувач НЕ увійшов у систему?" Оператор оклику (`!`) перевертає логіку для вас.

```javascript
if (!condition) {
  // runs if condition is false
} else {
  // runs if condition is true
}
```

Оператор `!` схожий на вислів "протилежність до..." – якщо щось є `true`, `!` робить це `false`, і навпаки.

### Тернарні вирази

Для простих умовних присвоєнь JavaScript надає **тернарний оператор**. Цей лаконічний синтаксис дозволяє написати умовний вираз в одному рядку, що корисно, коли вам потрібно призначити одне з двох значень на основі умови.

```javascript
let variable = condition ? returnThisIfTrue : returnThisIfFalse;
```

Це читається як запитання: "Чи ця умова істинна? Якщо так, використай це значення. Якщо ні, використай те значення."

Нижче наведено більш наочний приклад:

```javascript
let firstNumber = 20;
let secondNumber = 10;
let biggestNumber = firstNumber > secondNumber ? firstNumber : secondNumber;
```

✅ Приділіть хвилину, щоб кілька разів прочитати цей код. Чи розумієте ви, як працюють ці оператори?

Ось що говорить цей рядок: "Чи `firstNumber` більше за `secondNumber`? Якщо так, помістіть `firstNumber` у `biggestNumber`. Якщо ні, помістіть `secondNumber` у `biggestNumber`."

Тернарний оператор – це просто коротший спосіб написати традиційний оператор `if..else`:

```javascript
let biggestNumber;
if (firstNumber > secondNumber) {
  biggestNumber = firstNumber;
} else {
  biggestNumber = secondNumber;
}
```

Обидва підходи дають однакові результати. Тернарний оператор пропонує лаконічність, тоді як традиційна структура if-else може бути більш читабельною для складних умов.

```mermaid
flowchart LR
    A["🤔 Ternary Operator"] --> B["condition ?"]
    B --> C["valueIfTrue :"]
    C --> D["valueIfFalse"]
    
    E["📝 Traditional If-Else"] --> F["if (condition) {"]
    F --> G["  return valueIfTrue"]
    G --> H["} else {"]
    H --> I["  return valueIfFalse"]
    I --> J["}"]
    
    K["⚡ When to Use"] --> K1["Simple assignments"]
    K --> K2["Short conditions"]
    K --> K3["Inline decisions"]
    K --> K4["Return statements"]
    
    style A fill:#e3f2fd
    style E fill:#fff3e0
    style K fill:#e8f5e8
```

---



## 🚀 Виклик

Створіть програму, яка спочатку написана з використанням логічних операторів, а потім перепишіть її, використовуючи тернарний вираз. Який синтаксис вам більше подобається?

---

## Виклик GitHub Copilot Agent 🚀

Використовуйте режим Agent, щоб виконати наступний виклик:

**Опис:** Створіть комплексний калькулятор оцінок, який демонструє кілька концепцій прийняття рішень з цього уроку, включаючи оператори if-else, switch, логічні оператори та тернарні вирази.

**Завдання:** Напишіть програму на JavaScript, яка приймає числовий бал студента (0-100) і визначає його літерну оцінку за такими критеріями:
- A: 90-100
- B: 80-89  
- C: 70-79
- D: 60-69
- F: Менше 60

Вимоги:
1. Використовуйте оператор if-else для визначення літерної оцінки
2. Використовуйте логічні оператори, щоб перевірити, чи студент склав іспит (оцінка >= 60) І має відзнаку (оцінка >= 90)
3. Використовуйте оператор switch, щоб надати конкретний відгук для кожної літерної оцінки
4. Використовуйте тернарний оператор, щоб визначити, чи студент має право на наступний курс (оцінка >= 70)
5. Включіть перевірку введення, щоб переконатися, що оцінка знаходиться в межах від 0 до 100

Протестуйте вашу програму з різними оцінками, включаючи крайні випадки, такі як 59, 60, 89, 90, та недійсні введення.

Дізнайтеся більше про [режим агента](https://code.visualstudio.com/blogs/2025/02/24/introducing-copilot-agent-mode) тут.


## Тест після лекції

[Тест після лекції](https://ff-quizzes.netlify.app/web/quiz/12)

## Огляд і самостійне навчання

Дізнайтеся більше про різноманітні оператори, доступні користувачеві, [на MDN](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators).

Перегляньте чудовий [довідник операторів](https://joshwcomeau.com/operator-lookup/) від Джоша Комо!

## Завдання

[Оператори](assignment.md)

---

## 🧠 **Резюме вашого інструментарію для прийняття рішень**

```mermaid
graph TD
    A["🎯 JavaScript Decisions"] --> B["🔍 Boolean Logic"]
    A --> C["📊 Conditional Statements"]
    A --> D["🔗 Logical Operators"]
    A --> E["⚡ Advanced Patterns"]
    
    B --> B1["true/false values"]
    B --> B2["Comparison operators"]
    B --> B3["Truthiness concepts"]
    
    C --> C1["if statements"]
    C --> C2["if-else chains"]
    C --> C3["switch statements"]
    
    D --> D1["&& (AND)"]
    D --> D2["|| (OR)"]
    D --> D3["! (NOT)"]
    
    E --> E1["Ternary operator"]
    E --> E2["Short-circuit evaluation"]
    E --> E3["Complex conditions"]
    
    F["💡 Key Principles"] --> F1["Clear readable conditions"]
    F --> F2["Consistent comparison style"]
    F --> F3["Proper operator precedence"]
    F --> F4["Efficient evaluation order"]
    
    style A fill:#e3f2fd
    style B fill:#e8f5e8
    style C fill:#fff3e0
    style D fill:#f3e5f5
    style E fill:#e0f2f1
    style F fill:#fce4ec
```

---

## 🚀 Хронологія вашого оволодіння прийняттям рішень у JavaScript

### ⚡ **Що ви можете зробити за наступні 5 хвилин**
- [ ] Попрактикуйте оператори порівняння в консолі вашого браузера
- [ ] Напишіть простий if-else оператор, який перевіряє ваш вік
- [ ] Спробуйте виклик: перепишіть if-else, використовуючи тернарний оператор
- [ ] Перевірте, що відбувається з різними "truthy" та "falsy" значеннями

### 🎯 **Що ви можете досягти за цю годину**
- [ ] Завершіть тест після уроку та перегляньте будь-які незрозумілі концепції
- [ ] Побудуйте комплексний калькулятор оцінок із виклику GitHub Copilot
- [ ] Створіть просте дерево рішень для реального сценарію (наприклад, вибір одягу)
- [ ] Попрактикуйте комбінування кількох умов за допомогою логічних операторів
- [ ] Експериментуйте з операторами switch для різних випадків використання

### 📅 **Ваше тижневе оволодіння логікою**
- [ ] Завершіть завдання з операторами, використовуючи творчі приклади
- [ ] Створіть міні-додаток для тестів, використовуючи різні умовні структури
- [ ] Створіть валідатор форми, який перевіряє кілька умов введення
- [ ] Попрактикуйте вправи з [довідника операторів](https://joshwcomeau.com/operator-lookup/) Джоша Комо
- [ ] Рефакторизуйте існуючий код, використовуючи більш відповідні умовні структури
- [ ] Вивчіть коротке замикання та його вплив на продуктивність

### 🌟 **Ваше місячне перетворення**
- [ ] Оволодійте складними вкладеними умовами та підтримуйте читабельність коду
- [ ] Створіть додаток із складною логікою прийняття рішень
- [ ] Внесіть свій внесок у відкритий код, покращуючи умовну логіку в існуючих проєктах
- [ ] Навчіть когось іншого різним умовним структурам та коли їх використовувати
- [ ] Досліджуйте підходи функціонального програмування до умовної логіки
- [ ] Створіть особистий довідник найкращих практик умовної логіки

### 🏆 **Фінальна перевірка чемпіона з прийняття рішень**

**Відсвяткуйте ваше оволодіння логічним мисленням:**
- Яка найскладніша логіка прийняття рішень, яку ви успішно реалізували?
- Яка умовна структура здається вам найбільш природною і чому?
- Як навчання про логічні оператори змінило ваш підхід до вирішення проблем?
- Яке реальне застосування виграло б від складної логіки прийняття рішень?

```mermaid
journey
    title Your Logical Thinking Evolution
    section Today
      Boolean Confusion: 3: You
      If-Else Understanding: 4: You
      Operator Recognition: 5: You
    section This Week
      Complex Conditions: 4: You
      Switch Mastery: 5: You
      Logical Combinations: 5: You
    section Next Month
      Advanced Patterns: 5: You
      Performance Awareness: 5: You
      Teaching Others: 5: You
```

> 🧠 **Ви оволоділи мистецтвом цифрового прийняття рішень!** Кожен інтерактивний додаток покладається на умовну логіку, щоб розумно реагувати на дії користувача та змінні умови. Тепер ви розумієте, як змусити ваші програми думати, оцінювати та вибирати відповідні відповіді. Цей логічний фундамент стане основою кожного динамічного додатка, який ви створите! 🎉

---

**Відмова від відповідальності**:  
Цей документ був перекладений за допомогою сервісу автоматичного перекладу [Co-op Translator](https://github.com/Azure/co-op-translator). Хоча ми прагнемо до точності, будь ласка, майте на увазі, що автоматичні переклади можуть містити помилки або неточності. Оригінальний документ на його рідній мові слід вважати авторитетним джерелом. Для критичної інформації рекомендується професійний людський переклад. Ми не несемо відповідальності за будь-які непорозуміння або неправильні тлумачення, що виникають внаслідок використання цього перекладу.