<!--
CO_OP_TRANSLATOR_METADATA:
{
  "original_hash": "c688385d15dd3645e924ea0ffee8967f",
  "translation_date": "2025-10-31T00:44:02+00:00",
  "source_file": "2-js-basics/3-making-decisions/README.md",
  "language_code": "my"
}
-->
# JavaScript အခြေခံ: ဆုံးဖြတ်ချက်များလုပ်ခြင်း

![JavaScript အခြေခံ - ဆုံးဖြတ်ချက်များလုပ်ခြင်း](../../../../translated_images/webdev101-js-decisions.69e1b20f272dd1f0b1cb2f8adaff3ed2a77c4f91db96d8a0594132a353fa189a.my.png)

> Sketchnote by [Tomomi Imura](https://twitter.com/girlie_mac)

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

အက်ပလီကေးရှင်းတွေ ဘယ်လိုအတော်ဆုံးဆုံးဖြတ်ချက်တွေကိုလုပ်နိုင်သလဲဆိုတာကို သင်ဘယ်တော့မှ စဉ်းစားဖူးပါသလား။ ဥပမာအားဖြင့် လမ်းကြောင်းရှာဖွေစနစ်က အမြန်ဆုံးလမ်းကြောင်းကို ဘယ်လိုရွေးချယ်သလဲ၊ ဒါမှမဟုတ် အပူပေးစက်က အပူပေးဖို့ ဘယ်အချိန်မှာဆုံးဖြတ်သလဲ။ ဒါကတော့ programming မှာ အခြေခံဆုံးဖြတ်ချက်လုပ်ခြင်းဆိုင်ရာ အယူအဆပဲဖြစ်ပါတယ်။

Charles Babbage ရဲ့ Analytical Engine က အခြေအနေအခြေအနေအရ လုပ်ဆောင်မှုအမျိုးမျိုးကို လိုက်နာဖို့ ဒီဇိုင်းထုတ်ထားသလိုပဲ၊ ယနေ့ခေတ် JavaScript အစီအစဉ်တွေကလည်း အခြေအနေအမျိုးမျိုးအရ ရွေးချယ်မှုတွေကို လုပ်ဖို့လိုအပ်ပါတယ်။ ဒီလို branch လုပ်ပြီးဆုံးဖြတ်နိုင်စွမ်းက static code ကို တုံ့ပြန်မှုရှိတဲ့၊ ဉာဏ်ရည်ရှိတဲ့ အက်ပလီကေးရှင်းတွေဖြစ်လာစေပါတယ်။

ဒီသင်ခန်းစာမှာ သင်ရဲ့အစီအစဉ်တွေမှာ conditional logic ကို ဘယ်လိုအသုံးပြုရမလဲဆိုတာကို သင်ယူပါမယ်။ Conditional statements, comparison operators, နဲ့ logical expressions တွေကို လေ့လာပြီး သင်ရဲ့ code က အခြေအနေတွေကို အကဲဖြတ်ပြီး သင့်တော်တဲ့အဖြေကို ပြန်လည်တုံ့ပြန်နိုင်အောင် လုပ်ဆောင်ပါမယ်။

## သင်ခန်းစာမတိုင်မီ စမ်းမေးခွန်း

[Pre-lecture quiz](https://ff-quizzes.netlify.app/web/quiz/11)

အစီအစဉ်တစ်ခုရဲ့ လုပ်ဆောင်မှုလမ်းကြောင်းကို ထိန်းချုပ်နိုင်စွမ်းက programming ရဲ့ အခြေခံအပိုင်းတစ်ခုဖြစ်ပါတယ်။ ဒီအပိုင်းမှာ Boolean values နဲ့ conditional logic ကို အသုံးပြုပြီး သင့် JavaScript အစီအစဉ်ရဲ့ လုပ်ဆောင်မှုလမ်းကြောင်းကို ဘယ်လိုထိန်းချုပ်ရမလဲဆိုတာကို လေ့လာပါမယ်။

[![Making Decisions](https://img.youtube.com/vi/SxTp8j-fMMY/0.jpg)](https://youtube.com/watch?v=SxTp8j-fMMY "Making Decisions")

> 🎥 အပေါ်ကပုံကိုနှိပ်ပြီး ဆုံးဖြတ်ချက်များလုပ်ခြင်းအကြောင်း ဗီဒီယိုကို ကြည့်ပါ။

> ဒီသင်ခန်းစာကို [Microsoft Learn](https://docs.microsoft.com/learn/modules/web-development-101-if-else/?WT.mc_id=academic-77807-sagibbon) မှာလည်း လေ့လာနိုင်ပါတယ်!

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

## Booleans အကြောင်းအကျဉ်းချုပ်

ဆုံးဖြတ်ချက်လုပ်ခြင်းကို လေ့လာမယ့်အခါမှာ Boolean values ကို ပြန်လည်သုံးသပ်ကြည့်ရမယ်။ George Boole ဆိုတဲ့ သင်္ချာပညာရှင်ရဲ့နာမည်ကို အခြေခံပြီး အမည်ပေးထားတဲ့ ဒီ values တွေက binary states ကို ကိုယ်စားပြုပါတယ် – `true` ဒါမှမဟုတ် `false` ဖြစ်ပါတယ်။ အဓိပ္ပါယ်မရှုပ်ထွေးဘဲ၊ အလယ်အလတ်အခြေအနေမရှိပါဘူး။

ဒီ binary values တွေက computational logic အားလုံးရဲ့ အခြေခံအဆင့်ဖြစ်ပါတယ်။ သင့်အစီအစဉ်က လုပ်ဆောင်မယ့်ဆုံးဖြတ်ချက်တိုင်းဟာ နောက်ဆုံးမှာ Boolean evaluation အဖြစ်သို့ ဆင်းသက်သွားပါတယ်။

Boolean variables တွေကို ဖန်တီးဖို့ လွယ်ကူပါတယ်။

```javascript
let myTrueBool = true;
let myFalseBool = false;
```

ဒါက explicit Boolean values တွေပါရှိတဲ့ variables နှစ်ခုကို ဖန်တီးပေးပါတယ်။

✅ Booleans တွေကို အင်္ဂလိပ်သင်္ချာပညာရှင်၊ အတွေးအမြင်ပညာရှင်နဲ့ logic ပညာရှင် George Boole (1815–1864) ရဲ့နာမည်ကို အခြေခံပြီး အမည်ပေးထားပါတယ်။

## Comparison Operators နဲ့ Booleans

အမှန်တကယ်မှာ Boolean values တွေကို လက်ဖြင့်သတ်မှတ်တာနည်းပါးပါတယ်။ အစား၊ "ဒီနံပါတ်က အဲဒီနံပါတ်ထက် ကြီးနေလား?" ဒါမှမဟုတ် "ဒီ value တွေတူနေလား?" ဆိုတဲ့ အခြေအနေတွေကို အကဲဖြတ်ပြီး ထုတ်လုပ်ပါတယ်။

Comparison operators တွေက ဒီအကဲဖြတ်မှုတွေကို လုပ်ဆောင်နိုင်စေပါတယ်။ ဒါတွေက value တွေကို နှိုင်းယှဉ်ပြီး operands တွေရဲ့ ဆက်စပ်မှုအပေါ်မူတည်ပြီး Boolean ရလဒ်တွေကို ပြန်ပေးပါတယ်။

| Symbol | ဖော်ပြချက်                                                                                                                                                   | ဥပမာ            |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ |
| `<`    | **Less than**: value နှစ်ခုကို နှိုင်းယှဉ်ပြီး ဘယ်ဘက် value က ညာဘက် value ထက် သေးနေရင် `true` Boolean data type ကို ပြန်ပေး | `5 < 6 // true`    |
| `<=`   | **Less than or equal to**: value နှစ်ခုကို နှိုင်းယှဉ်ပြီး ဘယ်ဘက် value က ညာဘက် value ထက် သေးနေရင် ဒါမှမဟုတ် တူနေရင် `true` Boolean data type ကို ပြန်ပေး | `5 <= 6 // true`   |
| `>`    | **Greater than**: value နှစ်ခုကို နှိုင်းယှဉ်ပြီး ဘယ်ဘက် value က ညာဘက် value ထက် ကြီးနေရင် `true` Boolean data type ကို ပြန်ပေး | `5 > 6 // false`   |
| `>=`   | **Greater than or equal to**: value နှစ်ခုကို နှိုင်းယှဉ်ပြီး ဘယ်ဘက် value က ညာဘက် value ထက် ကြီးနေရင် ဒါမှမဟုတ် တူနေရင် `true` Boolean data type ကို ပြန်ပေး | `5 >= 6 // false`  |
| `===`  | **Strict equality**: value နှစ်ခုကို နှိုင်းယှဉ်ပြီး ဘယ်ဘက်နဲ့ ညာဘက် value တွေ တူပြီး data type လည်း တူနေရင် `true` Boolean data type ကို ပြန်ပေး | `5 === 6 // false` |
| `!==`  | **Inequality**: value နှစ်ခုကို နှိုင်းယှဉ်ပြီး strict equality operator ပြန်ပေးမယ့် Boolean value ရဲ့ ဆန့်ကျင်ဘက်ကို ပြန်ပေး | `5 !== 6 // true`  |

✅ သင့် browser ရဲ့ console မှာ comparison တွေကို ရေးပြီး သင့်ရဲ့အသိပညာကို စမ်းသပ်ပါ။ ပြန်ပေးတဲ့ data တွေထဲမှာ အံ့ဩစရာရှိလား?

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

### 🧠 **Comparison Mastery Check: Boolean Logic ကိုနားလည်မှု**

**သင့်ရဲ့ comparison နားလည်မှုကို စမ်းသပ်ပါ:**
- ဘာကြောင့် `===` (strict equality) ကို `==` (loose equality) ထက် ပိုမိုနှစ်သက်သင့်တယ်လို့ သင်ထင်ပါသလဲ?
- `5 === '5'` က ဘာကို ပြန်ပေးမလဲ? `5 == '5'` ကတော့ ဘာကို ပြန်ပေးမလဲ?
- `!==` နဲ့ `!=` ကြားက ကွာခြားချက်က ဘာလဲ?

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

> **Pro tip**: Equality check တွေအတွက် `===` နဲ့ `!==` ကို အမြဲအသုံးပြုပါ။ Type conversion လိုအပ်တဲ့အခါမှသာ `==` နဲ့ `!=` ကို အသုံးပြုပါ။ ဒါက မမျှော်လင့်ထားတဲ့ အပြုအမူတွေကို ကာကွယ်ပေးနိုင်ပါတယ်!

## If Statement

`if` statement က သင့် code မှာ မေးခွန်းတစ်ခုမေးတာလိုပါပဲ။ "ဒီ condition က true ဖြစ်ရင် ဒီအရာကိုလုပ်ပါ။" JavaScript မှာဆုံးဖြတ်ချက်လုပ်ဖို့ သင်အများဆုံးအသုံးပြုမယ့် tool ဖြစ်ပါတယ်။

ဒါကို ဘယ်လိုအလုပ်လုပ်သလဲဆိုတာကတော့:

```javascript
if (condition) {
  // Condition is true. Code in this block will run.
}
```

Condition ကို parentheses အတွင်းမှာ ထည့်ပြီး၊ true ဖြစ်ရင် JavaScript က curly braces အတွင်းမှာရှိတဲ့ code ကို run လုပ်ပါတယ်။ false ဖြစ်ရင်တော့ JavaScript က အဲဒီ block အားလုံးကို ကျော်သွားပါတယ်။

Comparison operators တွေကို အသုံးပြုပြီး ဒီ conditions တွေကို ဖန်တီးမှာဖြစ်ပါတယ်။ အကဲဖြတ်မှုတစ်ခုကို ကြည့်လိုက်ရအောင်:

```javascript
let currentMoney = 1000;
let laptopPrice = 800;

if (currentMoney >= laptopPrice) {
  // Condition is true. Code in this block will run.
  console.log("Getting a new laptop!");
}
```

`1000 >= 800` က `true` ဖြစ်တဲ့အတွက် block အတွင်းမှာရှိတဲ့ code က run လုပ်ပြီး console မှာ "Getting a new laptop!" ဆိုတဲ့စာကို ပြသပါတယ်။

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

## If..Else Statement

ဒါပေမယ့် condition က false ဖြစ်တဲ့အခါမှာ အခြားအရာတစ်ခုကို လုပ်ချင်တယ်ဆိုရင်တော့ `else` ကို အသုံးပြုနိုင်ပါတယ် – ဒါက backup plan တစ်ခုလိုပါပဲ။

`else` statement က "ဒီ condition true မဟုတ်ရင် အခြားအရာတစ်ခုကို လုပ်ပါ" ဆိုတဲ့နည်းလမ်းကို ပေးပါတယ်။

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

အခုတော့ `500 >= 800` က `false` ဖြစ်တဲ့အတွက် JavaScript က ပထမ block ကို ကျော်ပြီး `else` block ကို run လုပ်ပါတယ်။ Console မှာ "Can't afford a new laptop, yet!" ဆိုတဲ့စာကို တွေ့ရပါမယ်။

✅ ဒီ code နဲ့ အောက်မှာရှိတဲ့ code ကို browser console မှာ run လုပ်ပြီး သင့်နားလည်မှုကို စမ်းသပ်ပါ။ currentMoney နဲ့ laptopPrice variables တွေကို ပြောင်းလဲပြီး `console.log()` ရဲ့ output ကို ပြောင်းလဲပါ။

### 🎯 **If-Else Logic Check: Branching Paths**

**သင့် conditional logic နားလည်မှုကို စမ်းသပ်ပါ:**
- `currentMoney` က `laptopPrice` နဲ့ တိတိတူရင် ဘာဖြစ်မလဲ?
- If-else logic ကို အသုံးပြုဖို့ သင့်အတွက် အမှန်တကယ်အသုံးဝင်တဲ့ အခြေအနေတစ်ခုကို စဉ်းစားနိုင်ပါသလား?
- Price ranges အမျိုးမျိုးကို handle လုပ်ဖို့ ဒီ logic ကို ဘယ်လိုတိုးချဲ့နိုင်မလဲ?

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

> **Key insight**: If-else က တစ်ခုတည်းသော လမ်းကြောင်းကိုသာ လိုက်နာစေပါတယ်။ ဒါက သင့်အစီအစဉ်က အခြေအနေတိုင်းအတွက် အမြဲတုံ့ပြန်မှုရှိစေပါတယ်!

## Switch Statement

တစ်ခါတစ်ရံမှာ value တစ်ခုကို အခွင့်အလမ်းအမျိုးမျိုးနဲ့ နှိုင်းယှဉ်ဖို့လိုအပ်တတ်ပါတယ်။ `if..else` statements အများကြီးကို ချိတ်ဆွဲနိုင်ပေမယ့် ဒီနည်းလမ်းက ရှုပ်ထွေးတတ်ပါတယ်။ `switch` statement ကတော့ discrete values အများကြီးကို handle လုပ်ဖို့ အဆင်ပြေတဲ့ structure ကို ပေးပါတယ်။

ဒီ concept က telephone exchanges ရဲ့ mechanical switching systems တွေလိုပါပဲ – input value တစ်ခုက execution လမ်းကြောင်းကို သတ်မှတ်ပေးပါတယ်။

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

ဒီမှာ structure ကတော့:
- JavaScript က expression ကို တစ်ခါသာ အကဲဖြတ်တယ်
- `case` တစ်ခုချင်းစီကို match ရှာတယ်
- Match တွေ့ရင် အဲဒီ code block ကို run လုပ်တယ်
- `break` က JavaScript ကို switch ထဲကနေ ထွက်ဖို့ ပြောတယ်
- Case တွေမကိုက်ရင် `default` block ကို run လုပ်တယ် (default ရှိရင်)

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

ဒီဥပမာမှာ JavaScript က `dayNumber` ကို `2` ဖြစ်တာကို တွေ့ပြီး၊ `case 2` ကို match လုပ်တယ်၊ `dayName` ကို "Tuesday" အဖြစ်သတ်မှတ်ပြီး switch ထဲကနေ ထွက်သွားတယ်။ ရလဒ်ကတော့ "Today is Tuesday" ကို console မှာ ပြသပါတယ်။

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

✅ ဒီ code နဲ့ အောက်မှာရှိတဲ့ code ကို browser console မှာ run လုပ်ပြီး သင့်နားလည်မှုကို စမ်းသပ်ပါ။ variable a ရဲ့ value ကို ပြောင်းလဲပြီး `console.log()` ရဲ့ output ကို ပြောင်းလဲပါ။

### 🔄 **Switch Statement Mastery: Multiple Options**

**သင့် switch နားလည်မှုကို စမ်းသပ်ပါ:**
- `break` statement ကို မမေ့ရင် ဘာဖြစ်မလဲ?
- Multiple `if-else` statements တွေကို အသုံးပြုမယ့်အစား switch ကို ဘယ်အခါမှာ အသုံးပြုသင့်လဲ?
- `default` case က အားလုံးကို cover လုပ်ထားတယ်လို့ ထင်ရင်တောင် ဘာကြောင့် အသုံးဝင်သေးလဲ?

```mermaid
pie title "When to Use Each Decision Structure"
    "Simple if-else" : 40
    "Complex if-else chains" : 25
    "Switch statements" : 20
    "Ternary operators" : 15
```

> **Best practice**: Variable တစ်ခုကို specific values အများကြီးနဲ့ နှိုင်းယှဉ်ဖို့ switch ကို အသုံးပြုပါ။ Range checks ဒါမှမဟုတ် ရှုပ်ထွေးတဲ့ conditions တွေအတွက် `if-else` ကို အသုံးပြုပါ!

## Logical Operators နဲ့ Booleans

ရှုပ်ထွေးတဲ့ဆုံးဖြတ်ချက်တွေက အခြေအနေများစွာကို တစ်ပြိုင်တည်း အကဲဖြတ်ဖို့လိုအပ်တတ်ပါတယ်။ Boolean algebra က mathematicians တွေကို logical expressions တွေကို ပေါင်းစည်းဖို့ ခွင့်ပြုသလိုပဲ၊ programming ကလည်း logical operators တွေကို ပေးထားပြီး Boolean conditions တွေကို ချိတ်ဆွဲနိုင်စေပါတယ်။

ဒီ operators တွေက simple true/false evaluations တွေကို ပေါင်းစည်းပြီး ရှုပ်ထွေးတဲ့ conditional logic တွေကို ဖန်တီးနိုင်စေပါတယ်။

| Symbol | ဖော်ပြချက်                                                                                     | ဥပမာ                                                                 |
| ------ | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `&&`   | **Logical AND**: Boolean expressions နှစ်ခုကို နှိုင်းယှဉ်တယ်။ နှစ်ဖက်လုံး true ဖြစ်ရင်သာ true ကို ပြန်ပေး | `(5 > 3) && (5 < 10) // နှစ်ဖက်လုံး true ဖြစ်တယ်။ true ကို ပြန်ပေး` |
| `\|\|` | **Logical OR**: Boolean expressions နှစ်ခုကို နှိုင်းယှဉ်တယ်။ တစ်ဖက်လုံး true ဖြစ်ရင် true ကို ပြန်ပေး | `(5 > 10) \|\| (5 < 10) // တစ်ဖက် false, တစ်ဖက် true. true ကို ပြန်ပေး` |
| `!`    | **Logical NOT**: Boolean expression ရဲ့ ဆန့်ကျင်ဘက် value ကို ပြန်ပေး                             | `!(5 > 10) // 5 က 10 ထက်ကြီးမဟုတ်ဘူး၊ ဒါကြောင့် "!" က true ဖြစ်စေတယ်`         |

ဒီ operators တွေက conditions တွေကို အသုံးဝင်တဲ့နည်းလမ်းတွေနဲ့ ပေါင်းစည်းနိုင်စေပါတယ်:
- AND (`&&`) က နှစ်ခုလုံး true ဖြစ်ရမယ်
- OR (`||`) က တစ်ခုခု true ဖြစ်ရမယ်  
- NOT (`!`) က true ကို false (နဲ့ အတိအကျ) ပြောင်းစေတယ်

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

## Logical Operators နဲ့ Conditions နဲ့ Decisions

Logical operators တွေကို အကဲဖြတ်မှုတွေမှာ အသုံးပြုတဲ့ ပိုမိုလက်တွေ့ကျတဲ့ဥပမာကို ကြည့်လိုက်ရအောင်:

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

ဒီဥပမာမှာ: 20% discount price (640) ကိုတွက်ပြီး၊ full price OR discounted price ကို ကျော်နိုင်မလားဆိုတာကို အကဲဖြတ်တယ်။ 600 က discounted price threshold (640) ကို ကျော်နိုင်တဲ့အတွက် condition က true ဖြစ်ပါတယ်။

### 🧮 **Logical Operators Check: Combining Conditions**

**သင့် logical operator နားလည်မှုကို စမ်းသပ်ပါ:**
- Expression `A && B` မှာ A က false ဖြစ်ရင် ဘာဖြစ်မလဲ? B ကို အကဲဖြတ်ပါသလား?
- &&, ||, ! သုံးခုလုံးကို တစ်ခါတည်းအသုံးပြုဖို့လိုအပ်တဲ့ အခြေအနေတ
2. ကျောင်းသားသည် အောင်မြင်မှု (grade >= 60) နှင့် ဂုဏ်ထူး (grade >= 90) ရရှိမည်ကို logical operators အသုံးပြု၍ စစ်ဆေးပါ။
3. letter grade တစ်ခုချင်းစီအတွက် အထူးအကြံပြုချက်ပေးရန် switch statement ကို အသုံးပြုပါ။
4. ကျောင်းသားသည် နောက်တစ်ခုသော သင်တန်းအတွက် အရည်အချင်းပြည့်မီမီရှိမရှိ (grade >= 70) ternary operator ကို အသုံးပြု၍ ဆုံးဖြတ်ပါ။
5. အမှတ်သည် 0 မှ 100 အတွင်းရှိသည်ကို အတည်ပြုရန် input validation ကို ထည့်သွင်းပါ။

59, 60, 89, 90 နှင့် မမှန်ကန်သော input များကဲ့သို့သော edge cases များကို အမျိုးမျိုးသော အမှတ်များဖြင့် သင်၏ program ကို စမ်းသပ်ပါ။

[agent mode](https://code.visualstudio.com/blogs/2025/02/24/introducing-copilot-agent-mode) အကြောင်းပိုမိုလေ့လာရန် ဒီမှာကြည့်ပါ။

## Post-Lecture Quiz

[Post-lecture quiz](https://ff-quizzes.netlify.app/web/quiz/12)

## Review & Self Study

အသုံးပြုသူများအတွက် ရရှိနိုင်သော operator များစွာအကြောင်း [MDN](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Operators) တွင် ပိုမိုဖတ်ရှုပါ။

Josh Comeau ရဲ့ အလွန်အမင်းအံ့ဩစရာကောင်းတဲ့ [operator lookup](https://joshwcomeau.com/operator-lookup/) ကို လေ့လာပါ!

## Assignment

[Operators](assignment.md)

---

## 🧠 **သင့်ရဲ့ ဆုံးဖြတ်ချက်လုပ်နိုင်မှု Toolkit အကျဉ်းချုပ်**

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

## 🚀 **JavaScript ဆုံးဖြတ်ချက်လုပ်နိုင်မှု ကျွမ်းကျင်မှု အချိန်ဇယား**

### ⚡ **နောက် ၅ မိနစ်အတွင်း သင်လုပ်နိုင်သောအရာများ**
- [ ] သင့် browser console တွင် comparison operators ကို လေ့ကျင့်ပါ။
- [ ] သင့်အသက်ကို စစ်ဆေးသော ရိုးရှင်းသော if-else statement တစ်ခုရေးပါ။
- [ ] စိန်ခေါ်မှုကို စမ်းကြည့်ပါ - if-else ကို ternary operator အသုံးပြု၍ ပြန်ရေးပါ။
- [ ] "truthy" နှင့် "falsy" အဖွဲ့အစည်းများကို စမ်းကြည့်ပါ။

### 🎯 **ဒီနာရီအတွင်း သင်အောင်မြင်နိုင်သောအရာများ**
- [ ] သင်ခန်းစာပြီးဆုံးပြီး quiz ကို ပြီးမြောက်စေပြီး မရှင်းလင်းသော အကြောင်းအရာများကို ပြန်လည်သုံးသပ်ပါ။
- [ ] GitHub Copilot challenge မှ comprehensive grade calculator ကို တည်ဆောက်ပါ။
- [ ] အကောင်းဆုံးဝတ်စုံရွေးချယ်မှုကဲ့သို့သော အမှန်တကယ်ဖြစ်ရပ်အခြေအနေတစ်ခုအတွက် ရိုးရှင်းသော decision tree တစ်ခုဖန်တီးပါ။
- [ ] logical operators များနှင့် အခြေအနေများစွာပေါင်းစပ်၍ လေ့ကျင့်ပါ။
- [ ] switch statements ကို အမျိုးမျိုးသော အသုံးပြုမှုများအတွက် စမ်းသပ်ပါ။

### 📅 **Logic ကျွမ်းကျင်မှု အပတ်တစ်လျှောက်**
- [ ] စိတ်ဖန်တီးမှုရှိသော ဥပမာများဖြင့် operators assignment ကို ပြီးမြောက်ပါ။
- [ ] အခြေအနေဆိုင်ရာဖွဲ့စည်းမှုများစွာကို အသုံးပြု၍ mini quiz application တစ်ခုတည်ဆောက်ပါ။
- [ ] အခြေအနေများစွာကို စစ်ဆေးသော form validator တစ်ခုဖန်တီးပါ။
- [ ] Josh Comeau ရဲ့ [operator lookup](https://joshwcomeau.com/operator-lookup/) လေ့ကျင့်မှုများကို လေ့ကျင့်ပါ။
- [ ] ရှိပြီးသား code ကို ပိုမိုသင့်လျော်သော အခြေအနေဆိုင်ရာဖွဲ့စည်းမှုများကို အသုံးပြုရန် ပြန်လည်ပြင်ဆင်ပါ။
- [ ] short-circuit evaluation နှင့် performance implications ကို လေ့လာပါ။

### 🌟 **Logic ကျွမ်းကျင်မှု တစ်လတာ ပြောင်းလဲမှု**
- [ ] ရှုပ်ထွေးသော nested conditions များကို ကျွမ်းကျင်စွာ လုပ်ဆောင်ပြီး code readability ကို ထိန်းသိမ်းပါ။
- [ ] ရှုပ်ထွေးသော ဆုံးဖြတ်ချက်လုပ်နိုင်မှု logic ဖြင့် application တစ်ခုတည်ဆောက်ပါ။
- [ ] ရှိပြီးသား project များတွင် conditional logic ကို တိုးတက်အောင် ပြုပြင်ခြင်းဖြင့် open source တွင် ပါဝင်ပါ။
- [ ] အခြေအနေဆိုင်ရာဖွဲ့စည်းမှုများနှင့် သုံးစွဲရန် အချိန်အခါကို တစ်ဦးတစ်ယောက်ကို သင်ကြားပါ။
- [ ] conditional logic အတွက် functional programming နည်းလမ်းများကို လေ့လာပါ။
- [ ] conditional best practices အတွက် ကိုယ်ပိုင်အညွှန်းစာအုပ်တစ်ခု ဖန်တီးပါ။

### 🏆 **Final Decision-Making Champion Check-in**

**သင့်ရဲ့ logical thinking ကျွမ်းကျင်မှုကို ကျေးဇူးတင်ပါ:**
- သင်အောင်မြင်စွာ အကောင်အထည်ဖော်နိုင်ခဲ့သော ရှုပ်ထွေးသော ဆုံးဖြတ်ချက် logic သည် အဘယ်နည်း။
- သင့်အတွက် သဘာဝကျဆုံးသော အခြေအနေဆိုင်ရာဖွဲ့စည်းမှုက ဘာလဲ၊ အဘယ်ကြောင့်လဲ။
- logical operators အကြောင်းကို လေ့လာခြင်းက သင့်ရဲ့ ပြဿနာဖြေရှင်းမှုနည်းလမ်းကို ဘယ်လိုပြောင်းလဲစေခဲ့သလဲ။
- ရှုပ်ထွေးသော ဆုံးဖြတ်ချက်လုပ်နိုင်မှု logic က အကျိုးရှိမည့် အမှန်တကယ်ဖြစ်ရပ်က ဘာလဲ။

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

> 🧠 **သင်သည် digital ဆုံးဖြတ်ချက်လုပ်နိုင်မှု၏ အနုပညာကို ကျွမ်းကျင်စွာ လေ့လာပြီးပါပြီ!** interactive application တစ်ခုစီသည် user actions နှင့် အခြေအနေများပြောင်းလဲမှုကို ဉာဏ်ရှိစွာ တုံ့ပြန်ရန် conditional logic ကို အခြေခံထားသည်။ သင်သည် သင့် program များကို စဉ်းစားစေခြင်း၊ အကဲဖြတ်ခြင်းနှင့် သင့်လျော်သော တုံ့ပြန်မှုများကို ရွေးချယ်စေခြင်းကို နားလည်ပြီးဖြစ်သည်။ ဒီ logical foundation သည် သင်တည်ဆောက်မည့် dynamic application တစ်ခုစီကို အားပေးမည်! 🎉

---

**အကြောင်းကြားချက်**:  
ဤစာရွက်စာတမ်းကို AI ဘာသာပြန်ဝန်ဆောင်မှု [Co-op Translator](https://github.com/Azure/co-op-translator) ကို အသုံးပြု၍ ဘာသာပြန်ထားပါသည်။ ကျွန်ုပ်တို့သည် တိကျမှန်ကန်မှုအတွက် ကြိုးစားနေသော်လည်း အလိုအလျောက် ဘာသာပြန်မှုများတွင် အမှားများ သို့မဟုတ် မမှန်ကန်မှုများ ပါဝင်နိုင်သည်ကို သတိပြုပါ။ မူရင်းဘာသာစကားဖြင့် ရေးသားထားသော စာရွက်စာတမ်းကို အာဏာတရ အရင်းအမြစ်အဖြစ် သတ်မှတ်သင့်ပါသည်။ အရေးကြီးသော အချက်အလက်များအတွက် လူ့ဘာသာပြန်ပညာရှင်များကို အသုံးပြုရန် အကြံပြုပါသည်။ ဤဘာသာပြန်မှုကို အသုံးပြုခြင်းမှ ဖြစ်ပေါ်လာသော အလွဲအမှားများ သို့မဟုတ် အနားယူမှုများအတွက် ကျွန်ုပ်တို့သည် တာဝန်မယူပါ။