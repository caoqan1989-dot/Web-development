<!--
CO_OP_TRANSLATOR_METADATA:
{
  "original_hash": "1710a50a519a6e4a1b40a5638783018d",
  "translation_date": "2025-10-31T00:42:26+00:00",
  "source_file": "2-js-basics/4-arrays-loops/README.md",
  "language_code": "my"
}
-->
# JavaScript အခြေခံ: Arrays နှင့် Loops

![JavaScript Basics - Arrays](../../../../translated_images/webdev101-js-arrays.439d7528b8a294558d0e4302e448d193f8ad7495cc407539cc81f1afe904b470.my.png)
> Sketchnote by [Tomomi Imura](https://twitter.com/girlie_mac)

```mermaid
journey
    title Your Arrays & Loops Adventure
    section Array Fundamentals
      Creating Arrays: 5: You
      Accessing Elements: 4: You
      Array Methods: 5: You
    section Loop Mastery
      For Loops: 4: You
      While Loops: 5: You
      Modern Syntax: 4: You
    section Data Processing
      Array + Loops: 5: You
      Real-world Applications: 4: You
      Performance Optimization: 5: You
```

## သင်ခန်းစာမတိုင်မီ စမ်းမေးခွန်း
[Pre-lecture quiz](https://ff-quizzes.netlify.app/web/quiz/13)

ဝက်ဘ်ဆိုက်တွေက ဘယ်လို Shopping Cart ထဲမှာ ပစ္စည်းတွေကို သိမ်းဆည်းထားနိုင်သလဲ၊ ဒါမှမဟုတ် မိတ်ဆွေစာရင်းကို ပြသနိုင်သလဲဆိုတာကို စဉ်းစားဖူးပါသလား။ ဒါတွေကို Arrays နဲ့ Loops က အကူအညီပေးပါတယ်။ Arrays ဆိုတာကတော့ အချက်အလက်တွေကို စုစည်းထားတဲ့ ဒစ်ဂျစ်တယ်ကွန်တိန်နာတွေဖြစ်ပြီး Loops ကတော့ အဲဒီအချက်အလက်တွေကို ထပ်တလဲလဲ ကုဒ်ရေးစရာမလိုဘဲ ထိရောက်စွာ အလုပ်လုပ်နိုင်စေပါတယ်။

ဒီနှစ်ခုစီက သင့်ရဲ့ပရိုဂရမ်တွေမှာ အချက်အလက်တွေကို စီမံခန့်ခွဲဖို့ အခြေခံအဆောက်အအုံဖြစ်ပါတယ်။ သင့်ရဲ့ကုဒ်တွေကို တစ်ဆင့်ချင်းရေးရတာကနေ ရှိသမျှအချက်အလက်တွေကို အလွယ်တကူ အလုပ်လုပ်နိုင်တဲ့ စမတ်ကုဒ်တွေကို ရေးနိုင်ဖို့ သင်လေ့လာရမှာပါ။

ဒီသင်ခန်းစာအဆုံးမှာတော့ သင့်ရဲ့ကုဒ်တွေကို အလွယ်တကူ ရှုပ်ထွေးတဲ့ အချက်အလက်အလုပ်တွေကို လုပ်ဆောင်နိုင်ဖို့ နားလည်သွားမှာပါ။ ဒီအခြေခံပရိုဂရမ်မင်းဆိုင်ရာအကြောင်းအရာတွေကို ရှာဖွေကြရအောင်။

[![Arrays](https://img.youtube.com/vi/1U4qTyq02Xw/0.jpg)](https://youtube.com/watch?v=1U4qTyq02Xw "Arrays")

[![Loops](https://img.youtube.com/vi/Eeh7pxtTZ3k/0.jpg)](https://www.youtube.com/watch?v=Eeh7pxtTZ3k "Loops")

> 🎥 အပေါ်ကပုံတွေကိုနှိပ်ပြီး Arrays နဲ့ Loops အကြောင်း ဗီဒီယိုတွေကို ကြည့်ပါ။

> ဒီသင်ခန်းစာကို [Microsoft Learn](https://docs.microsoft.com/learn/modules/web-development-101-arrays/?WT.mc_id=academic-77807-sagibbon) မှာလည်း လေ့လာနိုင်ပါတယ်!

```mermaid
mindmap
  root((Data Processing))
    Arrays
      Structure
        Square brackets syntax
        Zero-based indexing
        Dynamic sizing
      Operations
        push/pop
        shift/unshift
        indexOf/includes
      Types
        Numbers array
        Strings array
        Mixed types
    Loops
      For Loops
        Counting iterations
        Array processing
        Predictable flow
      While Loops
        Condition-based
        Unknown iterations
        User input
      Modern Syntax
        for...of
        forEach
        Functional methods
    Applications
      Data Analysis
        Statistics
        Filtering
        Transformations
      User Interfaces
        Lists
        Menus
        Galleries
```

## Arrays

Arrays ကို ဒစ်ဂျစ်တယ်ဖိုင်လှောင်အိမ်လိုပဲ စဉ်းစားပါ - တစ်ခန်းထဲမှာ တစ်ခုတည်းသောစာရွက်ကို သိမ်းဆည်းတာမဟုတ်ဘဲ ဆက်စပ်နေတဲ့ အရာတွေကို တစ်ခန်းထဲမှာ စနစ်တကျ စီစဉ်ထားနိုင်ပါတယ်။ ပရိုဂရမ်မင်းအရင်မှာတော့ Arrays က အချက်အလက်တွေကို တစ်ခုတည်းသော အထုပ်ထဲမှာ စနစ်တကျ သိမ်းဆည်းနိုင်စေပါတယ်။

ဓာတ်ပုံပြခန်းတစ်ခုတည်ဆောက်တာဖြစ်စေ၊ To-do List ကို စီမံခန့်ခွဲတာဖြစ်စေ၊ ဂိမ်းထဲမှာ အမြင့်ဆုံးအမှတ်တွေကို သိမ်းဆည်းတာဖြစ်စေ၊ Arrays က အချက်အလက်စီမံခန့်ခွဲမှုအတွက် အခြေခံအဆောက်အအုံပေးပါတယ်။ ဒါတွေ ဘယ်လိုအလုပ်လုပ်သလဲဆိုတာ ကြည့်ကြရအောင်။

✅ Arrays က သင့်အနီးမှာရှိနေပါတယ်! Solar Panel Array လို အမှန်တကယ်ရှိတဲ့ Array နမူနာတစ်ခုကို စဉ်းစားနိုင်ပါသလား?

### Arrays ဖန်တီးခြင်း

Array တစ်ခုဖန်တီးတာက အလွန်လွယ်ကူပါတယ် - Square Brackets ကို သုံးပါ!

```javascript
// Empty array - like an empty shopping cart waiting for items
const myArray = [];
```

**ဒီမှာ ဘာဖြစ်နေလဲ?**
Square Brackets `[]` တွေကို သုံးပြီး အလွတ်ကွန်တိန်နာတစ်ခုကို ဖန်တီးလိုက်ပါပြီ။ ဒါကို အလွတ်စာကြည့်တိုက်စင်လိုပဲ စဉ်းစားပါ - သင့်ရဲ့ စီစဉ်လိုတဲ့ စာအုပ်တွေကို သိမ်းဆည်းဖို့ အဆင်သင့်ဖြစ်နေပါပြီ။

Array ကို စတင်ဖန်တီးချိန်မှာ အချက်အလက်တွေကို ထည့်သွင်းထားနိုင်ပါတယ်။

```javascript
// Your ice cream shop's flavor menu
const iceCreamFlavors = ["Chocolate", "Strawberry", "Vanilla", "Pistachio", "Rocky Road"];

// A user's profile info (mixing different types of data)
const userData = ["John", 25, true, "developer"];

// Test scores for your favorite class
const scores = [95, 87, 92, 78, 85];
```

**သတိထားစရာအချက်တွေ:**
- Text, Numbers, ဒါမှမဟုတ် True/False Values တွေကို တစ်ခုတည်းသော Array ထဲမှာ သိမ်းဆည်းနိုင်ပါတယ်
- Item တစ်ခုချင်းစီကို Comma နဲ့ ခွဲထားရုံပါပဲ - လွယ်ကူပါတယ်!
- Arrays က ဆက်စပ်နေတဲ့ အချက်အလက်တွေကို စုစည်းထားဖို့ အထူးသင့်တော်ပါတယ်

```mermaid
flowchart LR
    A["📦 Arrays"] --> B["Create [ ]"]
    A --> C["Store Multiple Items"]
    A --> D["Access by Index"]
    
    B --> B1["const arr = []"]
    B --> B2["const arr = [1,2,3]"]
    
    C --> C1["Numbers"]
    C --> C2["Strings"]
    C --> C3["Booleans"]
    C --> C4["Mixed Types"]
    
    D --> D1["arr[0] = first"]
    D --> D2["arr[1] = second"]
    D --> D3["arr[2] = third"]
    
    E["📊 Array Index"] --> E1["Index 0: First"]
    E --> E2["Index 1: Second"]
    E --> E3["Index 2: Third"]
    E --> E4["Index n-1: Last"]
    
    style A fill:#e3f2fd
    style B fill:#e8f5e8
    style C fill:#fff3e0
    style D fill:#f3e5f5
    style E fill:#e0f2f1
```

### Array Indexing

ဒီမှာ အစမှာ အဆန်းထင်နိုင်ပါတယ် - Arrays က သူ့ရဲ့ Item တွေကို 0 ကနေ စတင်နံပါတ်ပေးပါတယ်၊ 1 မဟုတ်ပါဘူး။ ဒီ Zero-based Indexing က Computer Memory အလုပ်လုပ်ပုံနဲ့ ဆက်စပ်ပြီး Programming Language တွေဖြစ်တဲ့ C ကစတင်ခဲ့တဲ့ အဆင့်တစ်ခုဖြစ်ပါတယ်။ Array ထဲမှာရှိတဲ့ Item တစ်ခုချင်းစီက သူ့ရဲ့ **Index** လို့ခေါ်တဲ့ နံပါတ်ကို ရရှိပါတယ်။

| Index | Value | Description |
|-------|-------|-------------|
| 0 | "Chocolate" | ပထမ Item |
| 1 | "Strawberry" | ဒုတိယ Item |
| 2 | "Vanilla" | တတိယ Item |
| 3 | "Pistachio" | စတုတ္ထ Item |
| 4 | "Rocky Road" | ပဉ္စမ Item |

✅ Arrays က 0 Index ကနေ စတင်တာကို သင့်ကို အံ့ဩစေပါသလား? Programming Language တချို့မှာ Index တွေကို 1 ကနေ စတင်ပါတယ်။ ဒီအကြောင်းရင်းကို [Wikipedia](https://en.wikipedia.org/wiki/Zero-based_numbering) မှာ ဖတ်ရှုနိုင်ပါတယ်။

**Array Element တွေကို Access လုပ်ခြင်း:**

```javascript
const iceCreamFlavors = ["Chocolate", "Strawberry", "Vanilla", "Pistachio", "Rocky Road"];

// Access individual elements using bracket notation
console.log(iceCreamFlavors[0]); // "Chocolate" - first element
console.log(iceCreamFlavors[2]); // "Vanilla" - third element
console.log(iceCreamFlavors[4]); // "Rocky Road" - last element
```

**ဒီမှာ ဘာဖြစ်နေလဲဆိုတာ ခွဲခြမ်းစိတ်ဖြာကြည့်ရအောင်:**
- **Square Bracket Notation** ကို Index နံပါတ်နဲ့ သုံးပြီး Element တွေကို Access လုပ်ပါတယ်
- **Value** ကို Array ထဲမှာရှိတဲ့ အတိအကျနေရာကနေ ပြန်ပေးပါတယ်
- **0 ကနေ စတင်** နေတဲ့အတွက် ပထမ Element က Index 0 ဖြစ်ပါတယ်

**Array Element တွေကို ပြင်ဆင်ခြင်း:**

```javascript
// Change an existing value
iceCreamFlavors[4] = "Butter Pecan";
console.log(iceCreamFlavors[4]); // "Butter Pecan"

// Add a new element at the end
iceCreamFlavors[5] = "Cookie Dough";
console.log(iceCreamFlavors[5]); // "Cookie Dough"
```

**အထက်မှာ ဘာတွေပြုလုပ်ထားသလဲဆိုရင်:**
- **Index 4** မှာရှိတဲ့ Element ကို "Rocky Road" ကနေ "Butter Pecan" သို့ ပြောင်းလဲထားပါတယ်
- **Index 5** မှာ "Cookie Dough" ဆိုတဲ့ Element အသစ်ကို ထည့်သွင်းထားပါတယ်
- **Array Length** ကို အလိုအလျောက် တိုးချဲ့ထားပါတယ်

### Array Length နှင့် Common Methods

Arrays တွေမှာ အချက်အလက်တွေကို အလုပ်လုပ်ဖို့ အလွယ်ကူစေတဲ့ Built-in Properties နဲ့ Methods တွေပါရှိပါတယ်။

**Array Length ရှာဖွေခြင်း:**

```javascript
const iceCreamFlavors = ["Chocolate", "Strawberry", "Vanilla", "Pistachio", "Rocky Road"];
console.log(iceCreamFlavors.length); // 5

// Length updates automatically as array changes
iceCreamFlavors.push("Mint Chip");
console.log(iceCreamFlavors.length); // 6
```

**သတိထားစရာအချက်တွေ:**
- **Array ထဲမှာရှိတဲ့ Element အရေအတွက်** ကို ပြန်ပေးပါတယ်
- **Element တွေကို ထည့်သွင်းခြင်း၊ ဖယ်ရှားခြင်း** လုပ်တဲ့အခါမှာ အလိုအလျောက် Update လုပ်ပါတယ်
- **Loops နဲ့ Validation** အတွက် Dynamic Count ကို ပေးပါတယ်

**Array Methods အရေးကြီးတွေ:**

```javascript
const fruits = ["apple", "banana", "orange"];

// Add elements
fruits.push("grape");           // Adds to end: ["apple", "banana", "orange", "grape"]
fruits.unshift("strawberry");   // Adds to beginning: ["strawberry", "apple", "banana", "orange", "grape"]

// Remove elements
const lastFruit = fruits.pop();        // Removes and returns "grape"
const firstFruit = fruits.shift();     // Removes and returns "strawberry"

// Find elements
const index = fruits.indexOf("banana"); // Returns 1 (position of "banana")
const hasApple = fruits.includes("apple"); // Returns true
```

**ဒီ Methods တွေကို နားလည်ပါ:**
- `push()` (အဆုံး) နဲ့ `unshift()` (အစ) ကို သုံးပြီး Element တွေကို ထည့်သွင်းပါတယ်
- `pop()` (အဆုံး) နဲ့ `shift()` (အစ) ကို သုံးပြီး Element တွေကို ဖယ်ရှားပါတယ်
- `indexOf()` နဲ့ `includes()` ကို သုံးပြီး Element တွေကို ရှာဖွေပါတယ်
- ဖယ်ရှားထားတဲ့ Element တွေ ဒါမှမဟုတ် နေရာ Index တွေလို အသုံးဝင်တဲ့ Value တွေကို ပြန်ပေးပါတယ်

✅ Browser Console မှာ သင့်ကိုယ်ပိုင် Array တစ်ခုကို ဖန်တီးပြီး Manipulate လုပ်ကြည့်ပါ။

### 🧠 **Array အခြေခံအချက်များ စစ်ဆေးခြင်း: သင့်ရဲ့ အချက်အလက်တွေကို စီစဉ်ခြင်း**

**Array နားလည်မှုကို စမ်းသပ်ပါ:**
- Arrays တွေက 0 ကနေ စတင်တာ ဘာကြောင့်လဲလို့ သင်ထင်ပါသလဲ?
- Array ထဲမှာ မရှိတဲ့ Index ကို Access လုပ်ရင် (ဥပမာ `arr[100]` ကို 5-element Array မှာ) ဘာဖြစ်မလဲ?
- Arrays တွေကို အသုံးပြုဖို့ သင့်တော်တဲ့ အမှန်တကယ်ရှိတဲ့ အခြေအနေ ၃ ခုကို စဉ်းစားနိုင်ပါသလား?

```mermaid
stateDiagram-v2
    [*] --> EmptyArray: const arr = []
    EmptyArray --> WithItems: Add elements
    WithItems --> Accessing: Use indexes
    Accessing --> Modifying: Change values
    Modifying --> Processing: Use methods
    
    WithItems --> WithItems: push(), unshift()
    Processing --> Processing: pop(), shift()
    
    note right of Accessing
        Zero-based indexing
        arr[0] = first element
    end note
    
    note right of Processing
        Built-in methods
        Dynamic operations
    end note
```

> **အမှန်တကယ်သုံးစွဲမှု**: Arrays တွေက Programming မှာ အားလုံးနီးပါးမှာရှိပါတယ်! Social Media Feeds, Shopping Carts, Photo Galleries, Playlist Songs - အဲဒီအရာတွေဟာ Arrays တွေကို အခြေခံထားပါတယ်!

## Loops

Charles Dickens ရဲ့ ဝတ္ထုတွေမှာ ကျောင်းသားတွေက စာကြောင်းတွေကို ထပ်တလဲလဲ Slate ပေါ်မှာ ရေးရတဲ့ အပြစ်ဒဏ်ကို စဉ်းစားပါ။ "ဒီစာကြောင်းကို ၁၀၀ ကြိမ် ရေးပါ" လို့ တစ်ယောက်ယောက်ကို အလိုအလျောက် ပြုလုပ်စေဖို့ အမိန့်ပေးနိုင်ရင် ဘယ်လိုဖြစ်မလဲ။ Loops က သင့်ရဲ့ကုဒ်အတွက် အဲဒီလိုအလုပ်ကို လုပ်ဆောင်ပေးပါတယ်။

Loops တွေက အလုပ်မပျက်တဲ့ အကူအညီတစ်ခုလိုပဲ ဖြစ်ပါတယ်။ Shopping Cart ထဲမှာရှိတဲ့ Item တစ်ခုချင်းစီကို စစ်ဆေးဖို့ ဒါမှမဟုတ် Album ထဲမှာရှိတဲ့ ဓာတ်ပုံအားလုံးကို ပြသဖို့လိုတဲ့အခါမှာ Loops တွေက ထိရောက်စွာ အလုပ်လုပ်ပေးပါတယ်။

JavaScript မှာ Loops အမျိုးအစားအများကြီး ရွေးချယ်နိုင်ပါတယ်။ တစ်ခုချင်းစီကို လေ့လာပြီး ဘယ်အခါမှာ သုံးရမလဲဆိုတာ နားလည်ကြရအောင်။

```mermaid
flowchart TD
    A["🔄 Loop Types"] --> B["For Loop"]
    A --> C["While Loop"]
    A --> D["For...of Loop"]
    A --> E["forEach Method"]
    
    B --> B1["Known iterations"]
    B --> B2["Counter-based"]
    B --> B3["for(init; condition; increment)"]
    
    C --> C1["Unknown iterations"]
    C --> C2["Condition-based"]
    C --> C3["while(condition)"]
    
    D --> D1["Modern ES6+"]
    D --> D2["Array iteration"]
    D --> D3["for(item of array)"]
    
    E --> E1["Functional style"]
    E --> E2["Array method"]
    E --> E3["array.forEach(callback)"]
    
    F["⏰ When to Use"] --> F1["For: Counting, indexes"]
    F --> F2["While: User input, searching"]
    F --> F3["For...of: Simple iteration"]
    F --> F4["forEach: Functional programming"]
    
    style A fill:#e3f2fd
    style B fill:#e8f5e8
    style C fill:#fff3e0
    style D fill:#f3e5f5
    style E fill:#e0f2f1
    style F fill:#fce4ec
```

### For Loop

`for` loop က Timer တစ်ခုလိုပဲ - သင့်အနေနဲ့ ဘာကို ဘယ်နှစ်ကြိမ်လုပ်ချင်တယ်ဆိုတာ အတိအကျသိပါတယ်။ အလွန်စနစ်တကျနဲ့ အတိအကျဖြစ်တဲ့အတွက် Arrays တွေကို အလုပ်လုပ်ဖို့ ဒါမှမဟုတ် အရေအတွက်ကို ရေတွက်ဖို့ အထူးသင့်တော်ပါတယ်။

**For Loop Structure:**

| Component | Purpose | Example |
|-----------|---------|----------|
| **Initialization** | စတင်နေရာကို သတ်မှတ် | `let i = 0` |
| **Condition** | ဘယ်အချိန်မှာ ဆက်လုပ်မလဲ | `i < 10` |
| **Increment** | ဘယ်လို Update လုပ်မလဲ | `i++` |

```javascript
// Counting from 0 to 9
for (let i = 0; i < 10; i++) {
  console.log(`Count: ${i}`);
}

// More practical example: processing scores
const testScores = [85, 92, 78, 96, 88];
for (let i = 0; i < testScores.length; i++) {
  console.log(`Student ${i + 1}: ${testScores[i]}%`);
}
```

**အဆင့်ဆင့် ဘာဖြစ်နေလဲဆိုတာ:**
- **Counter Variable `i`** ကို 0 အဖြစ် စတင်သတ်မှတ်ပါတယ်
- **Condition `i < 10`** ကို Iteration တစ်ခုစီမလုပ်ခင် စစ်ဆေးပါတယ်
- **Code Block** ကို Condition မှန်တဲ့အခါမှာ အလုပ်လုပ်ပါတယ်
- **Increment `i++`** ကို Iteration တစ်ခုပြီးတိုင်း Update လုပ်ပါတယ်
- **Condition မမှန်တော့တဲ့အခါ** (ဥပမာ `i` 10 ရောက်တဲ့အခါ) Loop ရပ်တန့်ပါတယ်

✅ ဒီကုဒ်ကို Browser Console မှာ Run လုပ်ကြည့်ပါ။ Counter, Condition, Iteration Expression တွေကို အနည်းငယ်ပြောင်းလဲတဲ့အခါ ဘာဖြစ်မလဲ? Loop ကို နောက်ပြန်လည်လုပ်ပြီး Countdown တစ်ခုဖန်တီးနိုင်ပါသလား?

### 🗓️ **For Loop Mastery Check: Controlled Repetition**

**For Loop နားလည်မှုကို စမ်းသပ်ပါ:**
- For Loop ရဲ့ အစိတ်အပိုင်း ၃ ခုက ဘာတွေဖြစ်ပြီး တစ်ခုချင်းစီက ဘာလုပ်ပေးသလဲ?
- Array ကို နောက်ပြန် Loop လုပ်ဖို့ ဘယ်လိုလုပ်ရမလဲ?
- Increment (`i++`) ကို မထည့်မိရင် ဘာဖြစ်မလဲ?

```mermaid
flowchart TD
    A["🚀 Start For Loop"] --> B["Initialize: let i = 0"]
    B --> C{"Condition: i < array.length?"}
    C -->|true| D["Execute code block"]
    D --> E["Increment: i++"]
    E --> C
    C -->|false| F["✅ Exit loop"]
    
    G["📋 Common Patterns"] --> G1["for(let i=0; i<n; i++)"]
    G --> G2["for(let i=n-1; i>=0; i--)"]
    G --> G3["for(let i=0; i<arr.length; i+=2)"]
    
    style A fill:#e3f2fd
    style F fill:#e8f5e8
    style G fill:#fff3e0
```

> **Loop နောက်ခံအမြင်**: For Loops တွေက သင့်အနေနဲ့ ဘယ်နှစ်ကြိမ်လုပ်ရမလဲဆိုတာ အတိအကျသိတဲ့အခါမှာ အထူးသင့်တော်ပါတယ်။ Array ကို အလုပ်လုပ်ဖို့ အများဆုံးရွေးချယ်မှုဖြစ်ပါတယ်!

### While Loop

`while` loop က "ဒီအရာကို ဆက်လုပ်ပါ၊ အထိ..." လို့ ပြောတာလိုပဲ - ဘယ်နှစ်ကြိမ် Run လုပ်မလဲဆိုတာ မသိနိုင်ပေမယ့် ဘယ်အချိန်မှာ ရပ်မလဲဆိုတာ သိပါတယ်။ User က သင့်လိုအပ်ချက်ကို မပေးမချင်း Input တောင်းတဲ့အခါမှာ ဒါမှမဟုတ် အချက်အလက်တွေကို ရှာဖွေတဲ့အခါမှာ အထူးသင့်တော်ပါတယ်။

**While Loop Characteristics:**
- **Condition မှန်နေတဲ့အချိန်** အလုပ်လုပ်ဆောင်ပါတယ်
- **Counter Variable** ကို Manual စီမံခန့်ခွဲဖို့ လိုအပ်ပါတယ်
- **Iteration တစ်ခုစီမလုပ်ခင်** Condition ကို စစ်ဆေးပါတယ်
- **Condition မမှန်တော့တဲ့အချိန်** Loop ရပ်တန့်ပါတယ်

```javascript
// Basic counting example
let i = 0;
while (i < 10) {
  console.log(`While count: ${i}`);
  i++; // Don't forget to increment!
}

// More practical example: processing user input
let userInput = "";
let attempts = 0;
const maxAttempts = 3;

while (userInput !== "quit" && attempts < maxAttempts) {
  userInput = prompt(`Enter 'quit' to exit (attempt ${attempts + 1}):`);
  attempts++;
}

if (attempts >= maxAttempts) {
  console.log("Maximum attempts reached!");
}
```

**ဒီနမူနာတွေကို နားလည်ပါ:**
- **Counter Variable `i`** ကို Loop Body ထဲမှာ Manual စီမံခန့်ခွဲပါတယ်
- **Counter ကို Increment** လုပ်ပြီး Infinite Loop ဖြစ်တာကို ကာကွယ်ပါတယ်
- **User Input နဲ့ Attempt Limiting** ကို Practical Use Case အနေနဲ့ ပြသပါတယ်
- **Endless Execution** ဖြစ်တာကို ကာကွယ်ဖို့ Safety Mechanisms ပါရှိပါတယ်

### ♾️ **While Loop Wisdom Check: Condition-Based Repetition**

**While Loop နားလည်မှုကို စမ်းသပ်ပါ:**
- While Loop တွေကို သုံးတဲ့အခါမှာ အဓိကအန္တရာယ်က ဘာလဲ?
- For Loop ထက် While Loop ကို ရွေးချယ်ရတဲ့အခါ ဘယ်အခြေအနေမှာဖြစ်မလဲ?
- Infinite Loop ဖြစ်တာကို ဘယ်လိုကာကွယ်နိုင်မလဲ?

```mermaid
flowchart LR
    A["🔄 While vs For"] --> B["While Loop"]
    A --> C["For Loop"]
    
    B --> B1["Unknown iterations"]
    B --> B2["Condition-driven"]
    B --> B3["User input, searching"]
    B --> B4["⚠️ Risk: infinite loops"]
    
    C --> C1["Known iterations"]
    C --> C2["Counter-driven"]
    C --> C3["Array processing"]
    C --> C4["✅ Safe: predictable end"]
    
    D["🛡️ Safety Tips"] --> D1["Always modify condition variable"]
    D --> D2["Include escape conditions"]
    D --> D3["Set maximum iteration limits"]
    
    style A fill:#e3f2fd
    style B fill:#fff3e0
    style C fill:#e8f5e8
    style D fill:#ffebee
```

> **Safety First**: While Loops တွေက အလွန်အစွမ်းထက်ပေမယ့် Condition Management ကို သေချာစီမံခန့်ခွဲဖို့ လိုအပ်ပါတယ်။ Loop Condition က အနောက်ဆုံးမှာ False ဖြစ်သွားမယ်ဆိုတာ အမြဲသေချာစေပါ!

### Modern Loop Alternatives

JavaScript မှာ Loop Syntax အသစ်တွေရှိပြီး သင့်ရဲ့ကုဒ်ကို ပိုမိုဖတ်ရှုရလွယ်ကူစေပြီး အမှားဖြစ်နိုင်မှုကို လျော့ချစေပါတယ်။

**For...of Loop (ES6+):**

```javascript
const colors = ["red", "green", "blue", "yellow"];

// Modern approach - cleaner and safer
for (const color of colors) {
  console.log(`Color: ${color}`);
}

// Compare with traditional for loop
for (let i = 0; i < colors.length; i++) {
  console.log(`Color: ${colors[i]}`);
}
```

**For...of ရဲ့ အားသာချက်များ:**
- **Index Management** နဲ့ Potential Off-by-One Errors ကို ဖယ်ရှားပေးပါတယ်
- **Array Element တွေကို Direct Access** လုပ်နိုင်ပါတယ်
- **Code Readability** ကို တိုးတက်စေပြီး Syntax ကို လျှော့ချပါတယ်

**forEach Method:**

```javascript
const prices = [9.99, 15.50, 22.75, 8.25];

// Using forEach for functional programming style
prices.forEach((price, index) => {
  console.log(`Item ${index + 1}: $${price.toFixed(2)}`);
});

// forEach with arrow functions for simple operations
prices.forEach(price => console.log(`Price: $${price}`));
```

**forEach အကြောင်း သိထားရမယ့်အချက်များ:**
- **Array Element တစ်ခုချင်းစီအတွက် Function ကို Execute** လုပ်ပါတယ်
- **Element Value နဲ့ Index** ကို Parameter အနေနဲ့
JavaScript သည် အချို့သောခေတ်မီ Array နည်းလမ်းများကို ပေးထားပြီး အထူးလုပ်ဆောင်ချက်များအတွက် ရိုးရာ loop များကို အစားထိုးနိုင်သည်။ [forEach](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach), [for-of](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/for...of), [map](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/map), [filter](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/filter), နှင့် [reduce](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce) ကို လေ့လာပါ။

**သင်၏စိန်ခေါ်မှု:** Student grades ဥပမာကို Array နည်းလမ်း သုံးခုအနည်းဆုံး အသုံးပြု၍ Refactor လုပ်ပါ။ ခေတ်မီ JavaScript syntax သုံးပြီး ကုဒ်ကို ဘယ်လောက်သန့်ရှင်းပြီး ဖတ်ရလွယ်ကူလာသလဲ သတိထားပါ။

## Post-Lecture Quiz
[Post-lecture quiz](https://ff-quizzes.netlify.app/web/quiz/14)

## Review & Self Study

JavaScript တွင် Array များသည် အလွန်အသုံးဝင်သော Data Manipulation အတွက် နည်းလမ်းများစွာ ပါရှိသည်။ [ဒီနည်းလမ်းများကို](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) ဖတ်ရှုပြီး push, pop, slice, splice စသည်တို့ကို သင်ဖန်တီးထားသော Array တွင် စမ်းကြည့်ပါ။

## Assignment

[Loop an Array](assignment.md)

---

## 📊 **သင်၏ Arrays & Loops Toolkit အကျဉ်းချုပ်**

```mermaid
graph TD
    A["🎯 Arrays & Loops Mastery"] --> B["📦 Array Fundamentals"]
    A --> C["🔄 Loop Types"]
    A --> D["🔗 Data Processing"]
    A --> E["🎨 Modern Techniques"]
    
    B --> B1["Creation: [ ]"]
    B --> B2["Indexing: arr[0]"]
    B --> B3["Methods: push, pop"]
    B --> B4["Properties: length"]
    
    C --> C1["For: Known iterations"]
    C --> C2["While: Condition-based"]
    C --> C3["For...of: Direct access"]
    C --> C4["forEach: Functional"]
    
    D --> D1["Statistics calculation"]
    D --> D2["Data transformation"]
    D --> D3["Filtering & searching"]
    D --> D4["Real-time processing"]
    
    E --> E1["Arrow functions"]
    E --> E2["Method chaining"]
    E --> E3["Destructuring"]
    E --> E4["Template literals"]
    
    F["💡 Key Benefits"] --> F1["Efficient data handling"]
    F --> F2["Reduced code repetition"]
    F --> F3["Scalable solutions"]
    F --> F4["Cleaner syntax"]
    
    style A fill:#e3f2fd
    style B fill:#e8f5e8
    style C fill:#fff3e0
    style D fill:#f3e5f5
    style E fill:#e0f2f1
    style F fill:#fce4ec
```

---

## 🚀 သင်၏ Arrays & Loops ကျွမ်းကျင်မှု အချိန်ဇယား

### ⚡ **နောက် ၅ မိနစ်အတွင်း လုပ်နိုင်သောအရာများ**
- [ ] သင်နှစ်သက်သော ရုပ်ရှင်များ Array တစ်ခု ဖန်တီးပြီး အထူး Element များကို Access လုပ်ပါ
- [ ] 1 မှ 10 အထိ ရေတွက်သော for loop ရေးပါ
- [ ] သင်ခန်းစာမှ ခေတ်မီ Array နည်းလမ်း စိန်ခေါ်မှုကို စမ်းကြည့်ပါ
- [ ] Browser console တွင် Array indexing ကို လေ့ကျင့်ပါ

### 🎯 **နာရီတစ်ခုအတွင်း ပြီးမြောက်နိုင်သောအရာများ**
- [ ] သင်ခန်းစာပြီးလျှင် Quiz ကို ပြီးမြောက်ပြီး စိန်ခေါ်မှုများကို ပြန်လည်သုံးသပ်ပါ
- [ ] GitHub Copilot စိန်ခေါ်မှုမှ Comprehensive Grade Analyzer တည်ဆောက်ပါ
- [ ] ရွှေ့ထုတ်နိုင်သော Shopping Cart တစ်ခု ဖန်တီးပါ
- [ ] Loop အမျိုးအစားများကို ပြောင်းလဲရေး လေ့ကျင့်ပါ
- [ ] `push`, `pop`, `slice`, `splice` ကဲ့သို့သော Array နည်းလမ်းများကို စမ်းကြည့်ပါ

### 📅 **သင်၏ တစ်ပတ်တာ Data Processing ခရီး**
- [ ] "Loop an Array" အလုပ်ကို ဖန်တီးမှုများဖြင့် ပြီးမြောက်ပါ
- [ ] Arrays နှင့် Loops အသုံးပြု၍ To-Do List Application တစ်ခု ဖန်တီးပါ
- [ ] ကိန်းဂဏန်းများအတွက် ရိုးရှင်းသော စာရင်းဇယားတွက်ချက်စက် တစ်ခု ဖန်တီးပါ
- [ ] [MDN Array နည်းလမ်းများ](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Array) ကို လေ့လာပါ
- [ ] ဓာတ်ပုံပြခန်း သို့မဟုတ် ဂီတ Playlist Interface တစ်ခု ဖန်တီးပါ
- [ ] `map`, `filter`, `reduce` ဖြင့် Functional Programming ကို လေ့လာပါ

### 🌟 **သင်၏ တစ်လတာ Transformation**
- [ ] ခက်ခဲသော Array လုပ်ဆောင်ချက်များနှင့် Performance Optimization ကို ကျွမ်းကျင်ပါ
- [ ] အပြည့်အစုံသော Data Visualization Dashboard တစ်ခု တည်ဆောက်ပါ
- [ ] Data Processing ပါဝင်သော Open Source Project များတွင် ပါဝင်ပါ
- [ ] အခြေခံ ဥပမာများဖြင့် Arrays နှင့် Loops ကို တစ်စုံတစ်ဦးကို သင်ကြားပါ
- [ ] အသုံးပြုနိုင်သော Data Processing Functions များကို ကိုယ်ပိုင် Library တစ်ခု ဖန်တီးပါ
- [ ] Arrays အပေါ် အခြေခံထားသော Algorithm နှင့် Data Structures ကို လေ့လာပါ

### 🏆 **Data Processing Champion အဖြစ် နောက်ဆုံးအခြေအနေ စစ်ဆေးခြင်း**

**သင်၏ Arrays နှင့် Loops ကျွမ်းကျင်မှုကို ကျေးဇူးတင်ပါ:**
- အမှန်တကယ် အသုံးဝင်သော Array လုပ်ဆောင်ချက်များထဲမှ သင်အကြိုက်ဆုံးက ဘာလဲ?
- သင်အဆင်ပြေဆုံး Loop အမျိုးအစားက ဘာလဲ၊ အဘယ်ကြောင့်လဲ?
- Arrays နှင့် Loops ကို နားလည်မှုက သင်၏ Data စီမံမှုနည်းလမ်းကို ဘယ်လိုပြောင်းလဲစေခဲ့သလဲ?
- နောက်တစ်ဆင့်မှာ ဘယ်လို ခက်ခဲသော Data Processing လုပ်ငန်းကို လုပ်ချင်သလဲ?

```mermaid
journey
    title Your Data Processing Evolution
    section Today
      Array Confusion: 3: You
      Loop Basics: 4: You
      Index Understanding: 5: You
    section This Week
      Method Mastery: 4: You
      Efficient Processing: 5: You
      Modern Syntax: 5: You
    section Next Month
      Complex Algorithms: 5: You
      Performance Optimization: 5: You
      Teaching Others: 5: You
```

> 📦 **သင်သည် Data စီမံမှုနှင့် လုပ်ဆောင်မှု၏ အာဏာကို ဖွင့်လှစ်လိုက်ပါပြီ!** Arrays နှင့် Loops သည် သင်တည်ဆောက်မည့် Application အားလုံး၏ အခြေခံဖြစ်သည်။ ရိုးရှင်းသော စာရင်းများမှ စတင်၍ ခက်ခဲသော Data Analysis အထိ၊ သင်သည် အချက်အလက်များကို ထိရောက်စွာနှင့် လှပစွာ ကိုင်တွယ်နိုင်ရန် Tools များ ရရှိထားပါပြီ။ Dynamic Website, Mobile App, နှင့် Data-Driven Application များအားလုံးသည် ဒီအခြေခံအယူအဆများကို အခြေခံထားသည်။ Scalable Data Processing ၏ ကမ္ဘာသို့ ကြိုဆိုပါသည်! 🎉

---

**အကြောင်းကြားချက်**:  
ဤစာရွက်စာတမ်းကို AI ဘာသာပြန်ဝန်ဆောင်မှု [Co-op Translator](https://github.com/Azure/co-op-translator) ကို အသုံးပြု၍ ဘာသာပြန်ထားပါသည်။ ကျွန်ုပ်တို့သည် တိကျမှုအတွက် ကြိုးစားနေသော်လည်း အလိုအလျောက် ဘာသာပြန်မှုများတွင် အမှားများ သို့မဟုတ် မမှန်ကန်မှုများ ပါဝင်နိုင်သည်ကို သတိပြုပါ။ မူရင်းဘာသာစကားဖြင့် ရေးသားထားသော စာရွက်စာတမ်းကို အာဏာတရားရှိသော အရင်းအမြစ်အဖြစ် သတ်မှတ်သင့်ပါသည်။ အရေးကြီးသော အချက်အလက်များအတွက် လူက ဘာသာပြန်မှုကို အကြံပြုပါသည်။ ဤဘာသာပြန်မှုကို အသုံးပြုခြင်းမှ ဖြစ်ပေါ်လာသော အလွဲအမှားများ သို့မဟုတ် အနားလွဲမှုများအတွက် ကျွန်ုပ်တို့သည် တာဝန်မယူပါ။