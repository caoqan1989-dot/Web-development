<!--
CO_OP_TRANSLATOR_METADATA:
{
  "original_hash": "672b0bb6e8b431075f3bdb7130590d2d",
  "translation_date": "2025-10-31T00:38:46+00:00",
  "source_file": "2-js-basics/1-data-types/README.md",
  "language_code": "my"
}
-->
# JavaScript အခြေခံများ: ဒေတာအမျိုးအစားများ

![JavaScript အခြေခံများ - ဒေတာအမျိုးအစားများ](../../../../translated_images/webdev101-js-datatypes.4cc470179730702c756480d3ffa46507f746e5975ebf80f99fdaaf1cff09a7f4.my.png)
> Sketchnote by [Tomomi Imura](https://twitter.com/girlie_mac)

```mermaid
journey
    title Your JavaScript Data Types Adventure
    section Foundation
      Variables & Constants: 5: You
      Declaration Syntax: 4: You
      Assignment Concepts: 5: You
    section Core Types
      Numbers & Math: 4: You
      Strings & Text: 5: You
      Booleans & Logic: 4: You
    section Apply Knowledge
      Type Conversion: 4: You
      Real-world Examples: 5: You
      Best Practices: 5: You
```

ဒေတာအမျိုးအစားများသည် JavaScript တွင် အရေးကြီးသော အခြေခံအယူအဆများထဲမှ တစ်ခုဖြစ်ပြီး သင်ရေးသားမည့် အစီအစဉ်တိုင်းတွင် တွေ့ရမည်ဖြစ်သည်။ ဒေတာအမျိုးအစားများကို Alexandria ရှိ အဟောင်းစာကြည့်တိုက်မှ စာရွက်များကို အမျိုးအစားအလိုက် စနစ်တကျ စီစဉ်ထားသည့် နည်းလမ်းနှင့် တူသည်ဟု စဉ်းစားပါ။ JavaScript သည် အချက်အလက်များကို အမျိုးအစားအလိုက် စီစဉ်ထားသည်။

ဒီသင်ခန်းစာတွင် JavaScript ကို အလုပ်လုပ်စေသော အဓိက ဒေတာအမျိုးအစားများကို လေ့လာမည်ဖြစ်သည်။ သင်သည် နံပါတ်များ၊ စာသားများ၊ true/false တန်ဖိုးများကို ကိုင်တွယ်ပုံနှင့် အမျိုးအစားမှန်ကို ရွေးချယ်ခြင်းသည် သင့်အစီအစဉ်များအတွက် အရေးကြီးသောကြောင့် အဓိကဖြစ်ကြောင်းကို နားလည်မည်ဖြစ်သည်။ ဒီအယူအဆများသည် အစပိုင်းတွင် အနည်းငယ် ရှုပ်ထွေးနိုင်သော်လည်း လေ့ကျင့်မှုဖြင့် သဘာဝကျလာမည်ဖြစ်သည်။

ဒေတာအမျိုးအစားများကို နားလည်ခြင်းသည် JavaScript တွင် အခြားအရာအားလုံးကို ပိုမိုရှင်းလင်းစေမည်ဖြစ်သည်။ ဆောက်လုပ်ရေးပညာရှင်များသည် ဘုရားကျောင်းတစ်ခုကို ဆောက်လုပ်ရန်မတိုင်မီ ဆောက်လုပ်ရေးပစ္စည်းအမျိုးအစားများကို နားလည်ရန်လိုအပ်သကဲ့သို့၊ ဒီအခြေခံအချက်များသည် သင်ဆောက်လုပ်မည့် အရာအားလုံးကို ထောက်ပံ့ပေးမည်ဖြစ်သည်။

## သင်ခန်းစာမတိုင်မီ စမ်းမေးခွန်း
[သင်ခန်းစာမတိုင်မီ စမ်းမေးခွန်း](https://ff-quizzes.netlify.app/web/)

ဒီသင်ခန်းစာသည် ဝဘ်ပေါ်တွင် အပြန်အလှန်လုပ်ဆောင်မှုများကို ပေးစွမ်းသော JavaScript ၏ အခြေခံအချက်များကို ဖော်ပြသည်။

> သင်ဤသင်ခန်းစာကို [Microsoft Learn](https://docs.microsoft.com/learn/modules/web-development-101-variables/?WT.mc_id=academic-77807-sagibbon) တွင် လေ့လာနိုင်ပါသည်။

[![Variables](https://img.youtube.com/vi/JNIXfGiDWM8/0.jpg)](https://youtube.com/watch?v=JNIXfGiDWM8 "Variables in JavaScript")

[![Data Types in JavaScript](https://img.youtube.com/vi/AWfA95eLdq8/0.jpg)](https://youtube.com/watch?v=AWfA95eLdq8 "Data Types in JavaScript")

> 🎥 အထက်ပါ ပုံများကို နှိပ်၍ variables နှင့် data types အကြောင်း ဗီဒီယိုများကို ကြည့်ပါ။

အခုတော့ variables နှင့် ဒါကို ဖြည့်စွက်ပေးမည့် ဒေတာအမျိုးအစားများကို စတင်လေ့လာကြပါစို့။

```mermaid
mindmap
  root((JavaScript Data))
    Variables
      let myVar
      const PI = 3.14
      var oldStyle
    Primitive Types
      number
        42
        3.14
        -5
      string
        "Hello"
        'World'
        `Template`
      boolean
        true
        false
      undefined
      null
    Operations
      Arithmetic
        + - * / %
      String Methods
        concatenation
        template literals
      Type Conversion
        implicit
        explicit
```

## Variables

Variables သည် programming တွင် အခြေခံအဆောက်အအုံများဖြစ်သည်။ အလယ်ခေတ်ရှိ ဓာတုဗေဒပညာရှင်များက အမျိုးမျိုးသော ပစ္စည်းများကို သိမ်းဆည်းရန် အသုံးပြုသော အမှတ်အသားပါသော ပုလင်းများကဲ့သို့၊ variables သည် သင့်အချက်အလက်များကို သိမ်းဆည်းပြီး နောက်ပိုင်းတွင် ပြန်လည်ရယူနိုင်ရန် အမည်တစ်ခု ပေးနိုင်စေသည်။ တစ်စုံတစ်ယောက်ရဲ့ အသက်ကို မှတ်ထားချင်ပါသလား? `age` ဟုခေါ်သော variable တွင် သိမ်းဆည်းပါ။ အသုံးပြုသူ၏ အမည်ကို ထိန်းသိမ်းလိုပါသလား? `userName` ဟုခေါ်သော variable တွင် သိမ်းဆည်းပါ။

ဒီမှာ သင်သည် JavaScript တွင် variable များကို ဖန်တီးပုံကို လေ့လာမည်ဖြစ်သည်။ ဒီနည်းလမ်းများသည် programming အသိုင်းအဝိုင်းမှ နှစ်ပေါင်းများစွာအတွင်း ဖွံ့ဖြိုးလာသော အကောင်းဆုံးအလေ့အကျင့်များကို ကိုယ်စားပြုသည်။

Variable တစ်ခုကို **ကြေညာခြင်း** (declaring) သည် **[keyword] [name]** ဟူသော syntax ဖြင့် ပြုလုပ်သည်။ ၎င်းသည် အောက်ပါ အစိတ်အပိုင်းနှစ်ခုဖြင့် ဖွဲ့စည်းထားသည်-

- **Keyword**။ ပြောင်းလဲနိုင်သော variable များအတွက် `let` ကို အသုံးပြုပါ၊ ပြောင်းလဲမရသော တန်ဖိုးများအတွက် `const` ကို အသုံးပြုပါ။
- **Variable အမည်**၊ ၎င်းသည် သင်ကိုယ်တိုင် ရွေးချယ်ထားသော ဖော်ပြချက်အမည်ဖြစ်သည်။

✅ `let` ဟူသော keyword ကို ES6 တွင် မိတ်ဆက်ခဲ့ပြီး variable ကို _block scope_ ဟုခေါ်သော အကျယ်အဝန်းပေးသည်။ `let` သို့မဟုတ် `const` ကို အသုံးပြုရန် အကြံပြုသည်။ `var` ဟူသော keyword ကို အသုံးမပြုရန် အကြံပြုသည်။ block scopes အကြောင်းကို နောက်ပိုင်းတွင် ပိုမိုအသေးစိတ် လေ့လာမည်။

### လုပ်ငန်းစဉ် - variables နှင့် အလုပ်လုပ်ခြင်း

1. **Variable တစ်ခုကို ကြေညာပါ**။ အခုတော့ ပထမဆုံး variable ကို ဖန်တီးကြည့်ရအောင်-

    ```javascript
    let myVariable;
    ```

   **ဒီအရာက ဘာကို ပြုလုပ်သလဲဆိုရင်-**
   - JavaScript ကို `myVariable` ဟုခေါ်သော သိမ်းဆည်းရာတစ်ခု ဖန်တီးရန် ပြောသည်။
   - JavaScript သည် memory တွင် ဤ variable အတွက် နေရာကို သတ်မှတ်ပေးသည်။
   - Variable သည် လက်ရှိတွင် တန်ဖိုးမရှိသေးပါ (undefined)။

2. **တန်ဖိုးတစ်ခု ထည့်ပါ**။ အခုတော့ variable ထဲမှာ တစ်ခုခု ထည့်ကြည့်ရအောင်-

    ```javascript
    myVariable = 123;
    ```

   **တန်ဖိုးပေးခြင်းအလုပ်လုပ်ပုံ-**
   - `=` operator သည် 123 ကို variable ထဲသို့ ထည့်ပေးသည်။
   - Variable သည် undefined ဖြစ်ခြင်းမှ ရပ်တန့်ပြီး ယခုတန်ဖိုးကို ထိန်းသိမ်းထားသည်။
   - သင်၏ code အတွင်းတွင် `myVariable` ကို အသုံးပြု၍ ဤတန်ဖိုးကို ပြန်လည်ရယူနိုင်သည်။

   > မှတ်ချက်- ဒီသင်ခန်းစာတွင် `=` သည် variable တစ်ခုကို တန်ဖိုးတစ်ခု သတ်မှတ်ရန် အသုံးပြုသော "assignment operator" ဖြစ်သည်။ ၎င်းသည် တန်းတူမှုကို မဆိုလိုပါ။

3. **ပိုမိုထိရောက်သော နည်းလမ်းကို အသုံးပြုပါ**။ အမှန်တော့ အဆင့်နှစ်ခုကို ပေါင်းစပ်လိုက်ရအောင်-

    ```javascript
    let myVariable = 123;
    ```

    **ဒီနည်းလမ်းသည် ပိုထိရောက်သည်-**
    - Variable ကို ကြေညာခြင်းနှင့် တန်ဖိုးပေးခြင်းကို တစ်ကြောင်းထဲတွင် ပြုလုပ်သည်။
    - ဒီနည်းလမ်းသည် developer များအကြား စံဖြစ်သည်။
    - Code အရှည်ကို လျှော့ချပြီး ရှင်းလင်းမှုကို ထိန်းသိမ်းထားသည်။

4. **သင်၏အမြင်ကို ပြောင်းလဲပါ**။ နောက်တစ်ခါ နံပါတ်တစ်ခုကို ပြောင်းလဲလိုပါက-

   ```javascript
   myVariable = 321;
   ```

   **Reassignment ကို နားလည်ခြင်း-**
   - Variable သည် ယခင် 123 အစား 321 ကို ထိန်းသိမ်းထားသည်။
   - ယခင်တန်ဖိုးကို အစားထိုးလိုက်သည်- variable များသည် တစ်ကြိမ်တွင် တန်ဖိုးတစ်ခုသာ သိမ်းဆည်းနိုင်သည်။
   - `let` ဖြင့် ကြေညာထားသော variable များ၏ အဓိကလက္ခဏာမှာ ပြောင်းလဲနိုင်မှုဖြစ်သည်။

   ✅ စမ်းကြည့်ပါ! သင်၏ browser တွင် JavaScript ကို တိုက်ရိုက်ရေးနိုင်သည်။ Browser window ကို ဖွင့်ပြီး Developer Tools သို့ သွားပါ။ Console တွင် prompt တစ်ခုကို တွေ့မည်ဖြစ်ပြီး `let myVariable = 123` ဟု ရိုက်ထည့်ပြီး return ကို နှိပ်ပါ၊ ထို့နောက် `myVariable` ကို ရိုက်ထည့်ပါ။ ဘာဖြစ်သလဲ? ဒီအယူအဆများကို နောက်ထပ်သင်ခန်းစာများတွင် ပိုမိုလေ့လာမည်ဖြစ်သည်။

### 🧠 **Variables ကို ကျွမ်းကျင်စွာ နားလည်ခြင်း**

**Variables အကြောင်း သင်ဘယ်လောက် နားလည်သလဲ စမ်းကြည့်ရအောင်-**
- Variable တစ်ခုကို ကြေညာခြင်းနှင့် တန်ဖိုးပေးခြင်း၏ ကွာခြားချက်ကို ရှင်းပြနိုင်ပါသလား?
- Variable တစ်ခုကို ကြေညာမီ အသုံးပြုကြည့်ပါက ဘာဖြစ်မည်နည်း?
- Variable တစ်ခုအတွက် `let` ကို `const` ထက် ဘယ်အချိန်တွင် ရွေးချယ်မည်နည်း?

```mermaid
stateDiagram-v2
    [*] --> Declared: let myVar
    Declared --> Assigned: myVar = 123
    Assigned --> Reassigned: myVar = 456
    Assigned --> [*]: Variable ready!
    Reassigned --> [*]: Updated value
    
    note right of Declared
        Variable exists but
        has no value (undefined)
    end note
    
    note right of Assigned
        Variable contains
        the value 123
    end note
```

> **အမြန်အကြံပြုချက်**: Variables ကို အမှတ်အသားပါသော သိမ်းဆည်းသေတ္တာများအဖြစ် စဉ်းစားပါ။ သေတ္တာကို ဖန်တီး (`let`)၊ အရာတစ်ခုကို ထည့်ထား (`=`)၊ နောက်ပိုင်းတွင် အကြောင်းအရာကို ပြောင်းလဲနိုင်သည်။

## Constants

တစ်ခါတစ်ရံ သင်၏အစီအစဉ်အတွင်း ပြောင်းလဲမရသော အချက်အလက်များကို သိမ်းဆည်းရန် လိုအပ်သည်။ Constants ကို ဂရိနိုင်ငံရှိ Euclid မှ သက်သေပြထားသော သင်္ချာဆိုင်ရာ မူများကဲ့သို့ စဉ်ဆက်မပြတ် တည်ရှိနေသော အချက်အလက်များအဖြစ် စဉ်းစားပါ။

Constants သည် variable များနှင့် တူညီသော်လည်း အရေးကြီးသော ကန့်သတ်ချက်တစ်ခုရှိသည်- တန်ဖိုးတစ်ခုကို သတ်မှတ်ပြီးနောက် ပြောင်းလဲ၍မရပါ။ ၎င်း၏ ပြောင်းလဲမရမှုသည် သင့်အစီအစဉ်အတွင်း အရေးကြီးသော တန်ဖိုးများကို မတော်တဆ ပြောင်းလဲမှုမှ ကာကွယ်ပေးသည်။

Constant တစ်ခုကို ကြေညာခြင်းနှင့် စတင်တန်ဖိုးပေးခြင်းသည် variable တစ်ခုနှင့် အခြေခံအယူအဆတူသည်၊ သို့သော် `const` ဟူသော keyword ကို အသုံးပြုသည်။ Constants များကို 通常 အကြီးစာလုံးများဖြင့် ကြေညာသည်။

```javascript
const MY_VARIABLE = 123;
```

**ဒီ code က ဘာလုပ်သလဲဆိုရင်-**
- **`MY_VARIABLE` ဟုခေါ်သော constant တစ်ခုကို 123 တန်ဖိုးဖြင့် ဖန်တီးသည်**
- **Constants များအတွက် အကြီးစာလုံးများကို အသုံးပြုသည်**
- **ဒီတန်ဖိုးကို နောက်ပိုင်း ပြောင်းလဲခြင်းမှ ကာကွယ်သည်**

Constants တွင် အဓိကစည်းမျဉ်းနှစ်ခုရှိသည်-

- **တန်ဖိုးတစ်ခုကို ချက်ချင်းပေးရမည်**- အလွတ် constants မရှိပါ!
- **တန်ဖိုးကို ပြောင်းလဲ၍မရပါ**- ပြောင်းလဲရန် ကြိုးစားပါက JavaScript မှ အမှားပြမည်။ 

   **ရိုးရှင်းသော တန်ဖိုး** - အောက်ပါအတိုင်း မပြုလုပ်ရပါ:
   
      ```javascript
      const PI = 3;
      PI = 4; // မပြုလုပ်ရပါ
      ```

   **သင့်အတွက် မှတ်ထားရန်-**
   - **Constant ကို ပြောင်းလဲရန် ကြိုးစားပါက အမှားဖြစ်မည်**
   - **အရေးကြီးသော တန်ဖိုးများကို မတော်တဆ ပြောင်းလဲမှုမှ ကာကွယ်ပေးသည်**
   - **တန်ဖိုးကို အစဉ်တစိုက် တည်ရှိစေသည်**

   **Object reference ကို ကာကွယ်ထားသည်** - အောက်ပါအတိုင်း မပြုလုပ်ရပါ:
   
      ```javascript
      const obj = { a: 3 };
      obj = { b: 5 } // မပြုလုပ်ရပါ
      ```

   **ဒီအယူအဆများကို နားလည်ခြင်း-**
   - **Object တစ်ခုကို အသစ်တစ်ခုဖြင့် အစားထိုးခြင်းကို ကာကွယ်သည်**
   - **မူလ object ၏ reference ကို ကာကွယ်ထားသည်**
   - **Object ၏ identity ကို memory တွင် ထိန်းသိမ်းထားသည်**

    **Object value ကို မကာကွယ်ထားပါ** - အောက်ပါအတိုင်း ပြုလုပ်နိုင်သည်:
    
      ```javascript
      const obj = { a: 3 };
      obj.a = 5;  // ပြုလုပ်နိုင်သည်
      ```

      **ဒီမှာ ဘာဖြစ်သလဲဆိုရင်-**
      - **Object အတွင်းရှိ property တန်ဖိုးကို ပြောင်းလဲသည်**
      - **Object reference ကို ထိန်းသိမ်းထားသည်**
      - **Object ၏ အကြောင်းအရာများကို ပြောင်းလဲနိုင်သော်လည်း reference ကို တည်ရှိစေသည်**

   > မှတ်ချက်- `const` သည် reference ကို ပြောင်းလဲခြင်းမှ ကာကွယ်ပေးသည်။ သို့သော် တန်ဖိုးသည် _မပြောင်းလဲနိုင်သော_ အရာမဟုတ်ပါ၊ အထူးသဖြင့် object ကဲ့သို့သော ဖွဲ့စည်းမှုများတွင် ပြောင်းလဲနိုင်သည်။

## ဒေတာအမျိုးအစားများ

JavaScript သည် အချက်အလက်များကို ဒေတာအမျိုးအစားများဟုခေါ်သော အမျိုးအစားအလိုက် စီစဉ်ထားသည်။ ဤအယူအဆသည် အဟောင်းပညာရှင်များက ဗဟုသုတကို အမျိုးအစားခွဲထားသည့် နည်းလမ်းနှင့် တူသည်- Aristotle သည် reasoning အမျိုးအစားများကို ခွဲခြားထားပြီး logic ကို ကဗျာ၊ သင်္ချာနှင့် သဘာဝပညာတွင် တူညီစွာ မသုံးနိုင်ကြောင်း သိခဲ့သည်။

ဒေတာအမျိုးအစားများသည် အရေးကြီးသည်၊ အကြောင်းမှာ အမျိုးမျိုးသော အချက်အလက်များအတွက် အမျိုးမျိုးသော လုပ်ဆောင်ချက်များ လိုအပ်သည်။ ဥပမာ- လူတစ်ဦး၏ အမည်ကို သင်္ချာဆိုင်ရာ လုပ်ဆောင်ချက်များဖြင့် ပြုလုပ်၍မရသကဲ့သို့၊ JavaScript သည် လုပ်ဆောင်ချက်တစ်ခုစီအတွက် သင့်တော်သော ဒေတာအမျိုးအစားကို လိုအပ်သည်။ ၎င်းကို နားလည်ခြင်းသည် အမှားများကို ကာကွယ်ပေးပြီး သင့် code ကို ပိုမိုယုံကြည်စိတ်ချစေသည်။

Variables များသည် နံပါတ်များနှင့် စာသားများကဲ့သို့သော အမျိုးမျိုးသော တန်ဖိုးများကို သိမ်းဆည်းနိုင်သည်။ ဤအမျိုးမျိုးသော တန်ဖိုးများကို **ဒေတာအမျိုးအစား** ဟုခေါ်သည်။ ဒေတာအမျိုးအစားများသည် software ဖွံ့ဖြိုးတိုးတက်မှုတွင် အရေးကြီးသော အစိတ်အပိုင်းတစ်ခုဖြစ်သည်၊ အကြောင်းမှာ ၎င်းသည် developer များအား code ကို ဘယ်လိုရေးရမည်နှင့် software ကို ဘယ်လို run ရမည်ဆိုသည်ကို ဆုံးဖြတ်ရန် ကူညီပေးသည်။ ထို့အပြင် ဒေတာအမျိုးအစားအချို့တွင် တန်ဖိုးတစ်ခုအတွင်းရှိ အချက်အလက်များကို ပြောင်းလဲခြင်း သို့မဟုတ် ထုတ်ယူခြင်းအတွက် ထူးခြားသော လက္ခဏာများရှိသည်။

✅ ဒေတာအမျိုးအစားများကို
**String များကို** ပေါင်းစည်းရန် (concatenate) သို့မဟုတ် တစ်ခုတည်းအဖြစ် ပေါင်းစည်းရန် `+` operator ကို အသုံးပြုပါ။

```javascript
let myString1 = "Hello";
let myString2 = "World";

myString1 + myString2 + "!"; //HelloWorld!
myString1 + " " + myString2 + "!"; //Hello World!
myString1 + ", " + myString2 + "!"; //Hello, World!
```

**အဆင့်ဆင့်ဖြင့် ဖြစ်ပျက်နေသောအရာများ:**
- **String များကို** `+` operator ဖြင့် ပေါင်းစည်းသည်
- **String များကို** ပထမဥပမာတွင် အလွယ်တကူ space မပါဘဲ ပေါင်းစည်းသည်
- **String များအကြား** space `" "` ကို ထည့်သွင်း၍ ဖတ်ရှုရလွယ်ကူစေသည်
- **သတ်ပုံအတွက်** comma စသည်ဖြင့် အမှန်တကယ် format ပြုလုပ်သည်

✅ ဘာကြောင့် `1 + 1 = 2` ဟု JavaScript တွင်ဖြစ်သော်လည်း `'1' + '1' = 11` ဖြစ်သနည်း? `'1' + 1` ကိုလည်း စဉ်းစားကြည့်ပါ။

**Template literals** သည် string များကို format ပြုလုပ်ရန် အခြားနည်းလမ်းတစ်ခုဖြစ်ပြီး quotes မဟုတ်ဘဲ backtick ကို အသုံးပြုသည်။ Plain text မဟုတ်သည့် အရာအားလုံးကို `${ }` placeholder အတွင်း ထည့်သွင်းရမည်။ ဤအရာတွင် string ဖြစ်နိုင်သော variable များလည်း ပါဝင်သည်။

```javascript
let myString1 = "Hello";
let myString2 = "World";

`${myString1} ${myString2}!` //Hello World!
`${myString1}, ${myString2}!` //Hello, World!
```

**အပိုင်းတစ်ခုစီကို နားလည်ကြည့်ပါ:**
- **Backtick `` ` `` ကို** Template literals ဖန်တီးရန် regular quotes မဟုတ်ဘဲ အသုံးပြုသည်
- **Variable များကို** `${}` placeholder syntax ဖြင့် တိုက်ရိုက် ထည့်သွင်းသည်
- **Spaces နှင့် formatting ကို** ရေးသားထားသည့်အတိုင်း ထိန်းသိမ်းထားသည်
- **Complex string များကို** variable များနှင့်အတူ ဖန်တီးရန် ပိုမိုသန့်ရှင်းသော နည်းလမ်းကို ပေးသည်

သင့် formatting ရည်မှန်းချက်များကို နည်းလမ်းနှစ်ခုစလုံးဖြင့် ရရှိနိုင်သော်လည်း Template literals သည် spaces နှင့် line break များကို လေးစားပါသည်။

✅ Template literal ကို ဘယ်အချိန်မှာ အသုံးပြုသင့်သလဲ? Plain string ကို ဘယ်အချိန်မှာ အသုံးပြုသင့်သလဲ?

### 🔤 **String Mastery Check: Text Manipulation Confidence**

**သင့် string skill များကို အကဲဖြတ်ပါ:**
- `'1' + '1'` သည် `2` မဟုတ်ဘဲ `'11'` ဖြစ်သည့်အကြောင်းကို ရှင်းပြနိုင်ပါသလား?
- Concatenation နှင့် Template literals တို့အနက် ဘယ်နည်းလမ်းကို ပိုမိုဖတ်ရှုရလွယ်ကူသည်ဟု သင်ထင်ပါသလဲ?
- String အပေါ် quotes မထည့်မိပါက ဘာဖြစ်မည်ဟု သင်ထင်ပါသလဲ?

```mermaid
stateDiagram-v2
    [*] --> PlainText: "Hello"
    [*] --> Variable: name = "Alice"
    PlainText --> Concatenated: + " " + name
    Variable --> Concatenated
    PlainText --> Template: `Hello ${name}`
    Variable --> Template
    Concatenated --> Result: "Hello Alice"
    Template --> Result
    
    note right of Concatenated
        Traditional method
        More verbose
    end note
    
    note right of Template
        Modern ES6 syntax
        Cleaner & more readable
    end note
```

> **Pro tip**: Template literals သည် complex string များကို ဖန်တီးရန်အတွက် ပိုမိုဖတ်ရှုရလွယ်ကူပြီး multi-line string များကို လှပစွာ ကိုင်တွယ်နိုင်သည်။

### Booleans

Booleans သည် အလွယ်တကူဆုံး data အမျိုးအစားကို ကိုယ်စားပြုသည်။ ၎င်းသည် `true` သို့မဟုတ် `false` ဆိုသည့် တန်ဖိုးနှစ်ခုသာ ပါဝင်နိုင်သည်။ ဤ binary logic system သည် ၁၉ ရာစု mathematician George Boole ၏ Boolean algebra အလုပ်များမှ စတင်ခဲ့သည်။

၎င်းတို့၏ရိုးရှင်းမှုကြောင့် Booleans သည် program logic အတွက် အရေးကြီးသည်။ ၎င်းတို့သည် သင့် code ကို user login ဖြစ်/မဖြစ်၊ button ကို click လုပ်/မလုပ်၊ သို့မဟုတ် criteria တစ်ခုခုကို ဖြည့်ဆည်း/မဖြည့်ဆည်း စသည်ဖြင့် အခြေအနေများအပေါ် အခြေခံ၍ ဆုံးဖြတ်ချက်များ ချမှတ်ရန် အခွင့်ပြုသည်။

Booleans သည် `true` သို့မဟုတ် `false` ဆိုသည့် တန်ဖိုးနှစ်ခုသာ ပါဝင်နိုင်သည်။ Booleans သည် အခြေအနေတစ်ခုခုဖြည့်ဆည်းသောအခါ code ရေးသားရန် အကူအညီပေးသည်။ များစွာသောအခါတွင် [operators](../../../../2-js-basics/1-data-types) သည် Boolean တန်ဖိုးကို သတ်မှတ်ရန် အကူအညီပေးပြီး variable များကို initialize လုပ်ခြင်း သို့မဟုတ် operator ဖြင့် value များကို update လုပ်ခြင်းကို သင်တွေ့ရလိမ့်မည်။

```javascript
let myTrueBool = true;
let myFalseBool = false;
```

**အထက်တွင်:**
- **Boolean value `true` ကို** သိမ်းဆည်းသည့် variable တစ်ခု ဖန်တီးထားသည်
- **Boolean value `false` ကို** သိမ်းဆည်းပုံကို ပြသထားသည်
- **`true` နှင့် `false` ဆိုသည့် keyword များကို** (quotes မလိုအပ်ပါ) အသုံးပြုထားသည်
- **Conditional statements တွင် အသုံးပြုရန်** variable များကို ပြင်ဆင်ထားသည်

✅ Variable တစ်ခုသည် boolean `true` အဖြစ် အကဲဖြတ်နိုင်ပါသည်။ စိတ်ဝင်စားစရာကောင်းသည်မှာ JavaScript တွင် [falsy အဖြစ် သတ်မှတ်ထားသော value များမှလွဲ၍](https://developer.mozilla.org/docs/Glossary/Truthy) တန်ဖိုးအားလုံးသည် truthy ဖြစ်ပါသည်။

```mermaid
flowchart LR
    A["🔘 Boolean Values"] --> B["true"]
    A --> C["false"]
    
    D["Truthy Values"] --> D1["'hello'"]
    D --> D2["42"]
    D --> D3["[]"]
    D --> D4["{}"]
    
    E["Falsy Values"] --> E1["false"]
    E --> E2["0"]
    E --> E3["''"]
    E --> E4["null"]
    E --> E5["undefined"]
    E --> E6["NaN"]
    
    style B fill:#e8f5e8
    style C fill:#ffebee
    style D fill:#e3f2fd
    style E fill:#fff3e0
```

### 🎯 **Boolean Logic Check: Decision Making Skills**

**သင့် Boolean နားလည်မှုကို စမ်းသပ်ပါ:**
- ဘာကြောင့် JavaScript တွင် `true` နှင့် `false` အပြင် "truthy" နှင့် "falsy" တန်ဖိုးများ ရှိသည်ဟု သင်ထင်ပါသလဲ?
- `0`, `"0"`, `[]`, `"false"` တို့အနက် ဘယ်ဟာ falsy ဖြစ်မည်ဟု သင်ခန့်မှန်းနိုင်ပါသလဲ?
- Booleans သည် program flow ကို ထိန်းချုပ်ရန် ဘယ်လိုအသုံးဝင်နိုင်မည်ဟု သင်ထင်ပါသလဲ?

```mermaid
pie title "Common Boolean Use Cases"
    "Conditional Logic" : 40
    "User State" : 25
    "Feature Toggles" : 20
    "Validation" : 15
```

> **Remember**: JavaScript တွင် falsy ဖြစ်သော value ၆ ခုသာ ရှိသည် - `false`, `0`, `""`, `null`, `undefined`, နှင့် `NaN`။ အခြားအရာအားလုံးသည် truthy ဖြစ်ပါသည်။

---

## 📊 **Your Data Types Toolkit Summary**

```mermaid
graph TD
    A["🎯 JavaScript Data Types"] --> B["📦 Variables"]
    A --> C["🔢 Numbers"]
    A --> D["📝 Strings"]
    A --> E["🔘 Booleans"]
    
    B --> B1["let mutable"]
    B --> B2["const immutable"]
    
    C --> C1["42, 3.14, -5"]
    C --> C2["+ - * / %"]
    
    D --> D1["'quotes' or \\\"quotes\\\""]
    D --> D2["`template literals`"]
    
    E --> E1["true or false"]
    E --> E2["truthy vs falsy"]
    
    F["⚡ Key Concepts"] --> F1["Type matters for operations"]
    F --> F2["JavaScript is dynamically typed"]
    F --> F3["Variables can change types"]
    F --> F4["Naming is case-sensitive"]
    
    style A fill:#e3f2fd
    style B fill:#e8f5e8
    style C fill:#fff3e0
    style D fill:#f3e5f5
    style E fill:#e0f2f1
    style F fill:#fce4ec
```

## GitHub Copilot Agent Challenge 🚀

Agent mode ကို အသုံးပြု၍ အောက်ပါ challenge ကို ပြီးမြောက်စေပါ:

**Description:** JavaScript data types များကို အသုံးပြု၍ အမှန်တကယ် data scenario များကို ကိုင်တွယ်နိုင်သော personal information manager တစ်ခု ဖန်တီးပါ။

**Prompt:** JavaScript program တစ်ခု ဖန်တီးပြီး user profile object တစ်ခုကို ဖန်တီးပါ။ ၎င်းတွင် - person's name (string), age (number), is a student status (boolean), favorite colors (array), နှင့် address object (street, city, zip code properties) ပါဝင်ရမည်။ profile information ကို ပြသရန်နှင့် individual fields များကို update လုပ်ရန် function များပါဝင်ရမည်။ String concatenation, template literals, arithmetic operations နှင့် boolean logic ကို အသုံးပြုထားသည်ကို သေချာစေပါ။

[agent mode](https://code.visualstudio.com/blogs/2025/02/24/introducing-copilot-agent-mode) အကြောင်းပိုမိုလေ့လာရန် ဒီမှာကြည့်ပါ။

## 🚀 Challenge

JavaScript တွင် developer များကို အံ့အားသင့်စေသော အပြုအမူများ ရှိသည်။ ဤ classic ဥပမာကို စမ်းကြည့်ပါ - browser console တွင် `let age = 1; let Age = 2; age == Age` ဟု ရိုက်ထည့်ပြီး ရလဒ်ကို ကြည့်ပါ။ ၎င်းသည် `false` ကို ပြန်ပေးသည် - ဘာကြောင့်ဖြစ်သည်ကို သင်သိနိုင်ပါသလား?

ဤအရာသည် JavaScript ၏ behavior များကို နားလည်ရန် အရေးကြီးသော အနည်းငယ်သော ဥပမာတစ်ခုဖြစ်သည်။ ဤ quirks များကို နားလည်ခြင်းသည် သင့် code ကို ပိုမိုယုံကြည်စိတ်ချစွာ ရေးသားရန်နှင့် issue များကို debug လုပ်ရန် အကူအညီပေးပါမည်။

## Post-Lecture Quiz
[Post-lecture quiz](https://ff-quizzes.netlify.app)

## Review & Self Study

[JavaScript exercises](https://css-tricks.com/snippets/javascript/) များကို ကြည့်ပြီး တစ်ခုစမ်းကြည့်ပါ။ သင်ဘာကို သင်ယူခဲ့ပါသလဲ?

## Assignment

[Data Types Practice](assignment.md)

## 🚀 Your JavaScript Data Types Mastery Timeline

### ⚡ **What You Can Do in the Next 5 Minutes**
- [ ] Browser console ကို ဖွင့်ပြီး data type မတူညီသော variable ၃ ခု ဖန်တီးပါ
- [ ] Challenge ကို စမ်းကြည့်ပါ - `let age = 1; let Age = 2; age == Age` ဘာကြောင့် false ဖြစ်သည်ကို ရှာပါ
- [ ] သင့်နာမည်နှင့် သင့်အကြိုက်ဆုံးနံပါတ်ကို string concatenation ဖြင့် စမ်းကြည့်ပါ
- [ ] Number ကို string နှင့် ပေါင်းစည်းသောအခါ ဘာဖြစ်သည်ကို စမ်းကြည့်ပါ

### 🎯 **What You Can Accomplish This Hour**
- [ ] Post-lesson quiz ကို ပြီးမြောက်စေပြီး မနားလည်သည့် concept များကို ပြန်လည်သုံးသပ်ပါ
- [ ] Number နှစ်ခုကို ပေါင်း/နုတ်/မြှောက်/စားသော mini calculator တစ်ခု ဖန်တီးပါ
- [ ] Template literals ကို အသုံးပြု၍ simple name formatter တစ်ခု ဖန်တီးပါ
- [ ] `==` နှင့် `===` comparison operator များ၏ ကွာခြားချက်ကို လေ့လာပါ
- [ ] Data type များအကြား ပြောင်းလဲခြင်းကို လေ့ကျင့်ပါ

### 📅 **Your Week-Long JavaScript Foundation**
- [ ] Assignment ကို ယုံကြည်မှုနှင့် ဖန်တီးမှုဖြင့် ပြီးမြောက်စေပါ
- [ ] သင်ယူခဲ့သည့် data type များအားလုံးကို အသုံးပြု၍ personal profile object တစ်ခု ဖန်တီးပါ
- [ ] [CSS-Tricks မှ JavaScript exercises](https://css-tricks.com/snippets/javascript/) များကို လေ့ကျင့်ပါ
- [ ] Boolean logic ကို အသုံးပြု၍ simple form validator တစ်ခု ဖန်တီးပါ
- [ ] Array နှင့် object data type များကို စမ်းကြည့်ပါ (လာမည့်သင်ခန်းစာများ၏ preview)
- [ ] JavaScript community တစ်ခု join လုပ်ပြီး data type များအကြောင်း မေးမြန်းပါ

### 🌟 **Your Month-Long Transformation**
- [ ] Data type အတတ်ပညာကို ပိုမိုကြီးမားသော programming project များတွင် ပေါင်းစည်းပါ
- [ ] အမှန်တကယ် application များတွင် data type တစ်ခုချင်းစီကို ဘယ်အချိန်တွင် အသုံးပြုရမည်ကို နားလည်ပါ
- [ ] JavaScript အခြေခံများကို နားလည်ရန် အခြား beginner များကို ကူညီပါ
- [ ] User data များကို ကိုင်တွယ်နိုင်သော application သေးသေးလေးတစ်ခု ဖန်တီးပါ
- [ ] Type coercion နှင့် strict equality ကဲ့သို့ advanced data type concept များကို လေ့လာပါ
- [ ] Documentation အဆင့်တိုးတက်မှုများဖြင့် open source JavaScript project များတွင် ပါဝင်ပါ

### 🧠 **Final Data Types Mastery Check-in**

**JavaScript foundation ကို ကျေးဇူးတင်ပါ:**
- ဘယ် data type သည် ၎င်း၏ behavior အပေါ် အံ့အားသင့်စေသလဲ?
- Variable နှင့် constant များကို မိတ်ဆွေတစ်ဦးကို ရှင်းပြရန် သင်ဘယ်လောက်အဆင်ပြေပါသလဲ?
- JavaScript ၏ type system အကြောင်း သင်ရှာဖွေတွေ့ရှိခဲ့သည့် အစိတ်အပိုင်းအထူးကို ဘာဖြစ်သည်ဟု သင်ထင်ပါသလဲ?
- ဤအခြေခံများဖြင့် သင်ဘယ်လို အမှန်တကယ် application ကို ဖန်တီးနိုင်မည်ဟု သင်စဉ်းစားပါသလဲ?

```mermaid
journey
    title Your JavaScript Confidence Journey
    section Today
      Confused: 3: You
      Curious: 4: You
      Excited: 5: You
    section This Week
      Practicing: 4: You
      Understanding: 5: You
      Building: 5: You
    section Next Month
      Problem Solving: 5: You
      Teaching Others: 5: You
      Real Projects: 5: You
```

> 💡 **သင်အခြေခံကို တည်ဆောက်ပြီးပါပြီ!** Data type များကို နားလည်ခြင်းသည် စာရေးရန် alphabet ကို သင်ယူခြင်းနှင့် တူသည်။ သင်ရေးသားမည့် JavaScript program တစ်ခုစလုံးသည် ဤအခြေခံအယူအဆများကို အသုံးပြုမည်ဖြစ်သည်။ သင်သည် interactive websites, dynamic applications, နှင့် code ဖြင့် အမှန်တကယ်ပြဿနာများကို ဖြေရှင်းရန် အဆင့်တစ်ခုတက်ပြီးပါပြီ။ JavaScript ၏ အံ့ဖွယ်ကမ္ဘာသို့ ကြိုဆိုပါသည်! 🎉

---

**အကြောင်းကြားချက်**:  
ဤစာရွက်စာတမ်းကို AI ဘာသာပြန်ဝန်ဆောင်မှု [Co-op Translator](https://github.com/Azure/co-op-translator) ကို အသုံးပြု၍ ဘာသာပြန်ထားပါသည်။ ကျွန်ုပ်တို့သည် တိကျမှုအတွက် ကြိုးစားနေသော်လည်း အလိုအလျောက် ဘာသာပြန်မှုများတွင် အမှားများ သို့မဟုတ် မမှန်ကန်မှုများ ပါဝင်နိုင်သည်ကို သတိပြုပါ။ မူရင်းဘာသာစကားဖြင့် ရေးသားထားသော စာရွက်စာတမ်းကို အာဏာတရားရှိသော အရင်းအမြစ်အဖြစ် သတ်မှတ်သင့်ပါသည်။ အရေးကြီးသော အချက်အလက်များအတွက် လူက ဘာသာပြန်မှုကို အကြံပြုပါသည်။ ဤဘာသာပြန်မှုကို အသုံးပြုခြင်းမှ ဖြစ်ပေါ်လာသော အလွဲအမှားများ သို့မဟုတ် အနားယူမှုများအတွက် ကျွန်ုပ်တို့သည် တာဝန်မယူပါ။