<!--
CO_OP_TRANSLATOR_METADATA:
{
  "original_hash": "e39f3a4e3bcccf94639e3af1248f8a4d",
  "translation_date": "2025-10-31T01:09:50+00:00",
  "source_file": "3-terrarium/2-intro-to-css/README.md",
  "language_code": "my"
}
-->
# Terrarium Project Part 2: CSS ကိုမိတ်ဆက်ခြင်း

```mermaid
journey
    title Your CSS Styling Journey
    section Foundation
      Link CSS file: 3: Student
      Understand cascade: 4: Student
      Learn inheritance: 4: Student
    section Selectors
      Element targeting: 4: Student
      Class patterns: 5: Student
      ID specificity: 5: Student
    section Layout
      Position elements: 4: Student
      Create containers: 5: Student
      Build terrarium: 5: Student
    section Polish
      Add visual effects: 5: Student
      Responsive design: 5: Student
      Glass reflections: 5: Student
```

![CSS ကိုမိတ်ဆက်ခြင်း](../../../../translated_images/webdev101-css.3f7af5991bf53a200d79e7257e5e450408d8ea97f5b531d31b2e3976317338ee.my.png)
> Sketchnote by [Tomomi Imura](https://twitter.com/girlie_mac)

သင့် HTML terrarium အရမ်းရိုးရှင်းနေတဲ့ပုံစံကို သတိရပါသလား? CSS ကတော့ အဲ့ဒီရိုးရှင်းတဲ့ဖွဲ့စည်းမှုကို အလှဆင်ပြီး စိတ်ဝင်စားဖွယ်အောင် ပြောင်းလဲပေးနိုင်ပါတယ်။

HTML ကို အိမ်တစ်လုံးရဲ့ဘောင်ကို တည်ဆောက်တာလိုမျိုးဆိုရင် CSS ကတော့ အိမ်ကို အိမ်လိုခံစားမှုရစေတဲ့ အရာတွေ - အရောင်ဆေး၊ ပရိဘောဂများကို စီမံခြင်း၊ မီးအလင်းရောင်၊ အခန်းတွေကို စီမံပုံစံတွေဖြစ်ပါတယ်။ Versailles နန်းတော်က ရိုးရိုးလွယ်အိမ်လေးတစ်ခုအဖြစ် စတင်ခဲ့ပေမယ့် အလှဆင်မှုနဲ့ အခန်းစီမံပုံစံကို ဂရုစိုက်မှုကြောင့် ကမ္ဘာ့အလှဆုံးအဆောက်အအုံတစ်ခုအဖြစ် ပြောင်းလဲသွားခဲ့ပါတယ်။

ယနေ့မှာတော့ သင့် terrarium ကို အသုံးပြုနိုင်တဲ့အခြေအနေကနေ လှပတဲ့ပုံစံတစ်ခုအဖြစ် ပြောင်းလဲပေးပါမယ်။ သင့်အချက်အလက်တွေကို တိကျစွာထားနိုင်ဖို့၊ မျက်နှာပြင်အရွယ်အစားအမျိုးမျိုးကို တုံ့ပြန်နိုင်ဖို့၊ နောက်ပြီးတော့ ဝင်စားဖွယ်ရှိတဲ့ website တွေကို ဖန်တီးနိုင်ဖို့ CSS ကို သင်ယူပါမယ်။

ဒီသင်ခန်းစာအဆုံးမှာ CSS ကို အလှဆင်မှုအတွက် အရေးပါတဲ့ပုံစံတွေကို သင့် project ကို အလှဆင်ဖို့ ဘယ်လိုအသုံးချရမယ်ဆိုတာကို သိရှိလာပါမယ်။ အခုတော့ သင့် terrarium ကို အလှဆင်စို့။

```mermaid
mindmap
  root((CSS Fundamentals))
    Cascade
      Specificity Rules
      Inheritance
      Priority Order
      Conflict Resolution
    Selectors
      Element Tags
      Classes (.class)
      IDs (#id)
      Combinators
    Box Model
      Margin
      Border
      Padding
      Content
    Layout
      Positioning
      Display Types
      Flexbox
      Grid
    Visual Effects
      Colors
      Shadows
      Transitions
      Animations
    Responsive Design
      Media Queries
      Flexible Units
      Viewport Meta
      Mobile First
```

## သင်ခန်းစာမတိုင်မီ စမ်းမေးခွန်း

[သင်ခန်းစာမတိုင်မီ စမ်းမေးခွန်း](https://ff-quizzes.netlify.app/web/quiz/17)

## CSS ကိုစတင်အသုံးပြုခြင်း

CSS ကို "အလှဆင်ခြင်း" လို့ပဲ ထင်ရတတ်ပေမယ့် အဲ့ဒါထက်ပိုပြီး ကျယ်ပြန့်တဲ့ရည်ရွယ်ချက်တွေရှိပါတယ်။ CSS က ရုပ်ရှင်ဒါရိုက်တာလိုမျိုး - အရာအားလုံးကို ဘယ်လိုပုံစံဖြစ်အောင်လုပ်မယ်၊ ဘယ်လိုရွေ့လျားမယ်၊ အပြန်အလှန်တုံ့ပြန်မှုတွေကို ဘယ်လိုထိန်းချုပ်မယ်၊ အခြေအနေအမျိုးမျိုးကို ဘယ်လိုအလျင်အမြန်ပြောင်းလဲမယ်ဆိုတာကို ထိန်းချုပ်ပေးပါတယ်။

ခေတ်သစ် CSS က အလွန်တန်ဖိုးရှိပါတယ်။ သင် code ရေးပြီး layout တွေကို ဖုန်း၊ tablet၊ desktop computer တွေမှာ အလိုအလျောက်ညှိပေးနိုင်ပါတယ်။ သုံးစွဲသူရဲ့အာရုံကိုလိုအပ်တဲ့နေရာမှာ ဦးတည်စေတဲ့ ချောမွေ့တဲ့ animation တွေကို ဖန်တီးနိုင်ပါတယ်။ အရာအားလုံးကို အတူတူလုပ်ဆောင်တဲ့အခါမှာ ရလဒ်တွေက အလွန်အမင်းအံ့ဩစရာကောင်းပါတယ်။

> 💡 **အကြံပေးချက်**: CSS ဟာ အမြဲတိုးတက်နေတဲ့ feature တွေနဲ့ အစွမ်းအလို့ရှိပါတယ်။ [CanIUse.com](https://caniuse.com) ကို အမြဲကြည့်ပြီး CSS feature အသစ်တွေကို production project တွေမှာ အသုံးပြုခွင့်ရှိမရှိ စစ်ဆေးပါ။

**ဒီသင်ခန်းစာမှာ ကျွန်တော်တို့လုပ်ဆောင်မယ့်အရာတွေက:**
- **ဖန်တီး** ခေတ်သစ် CSS နည်းလမ်းတွေကို အသုံးပြုပြီး သင့် terrarium အတွက် အပြည့်အစုံ visual design
- **လေ့လာ** cascade, inheritance, CSS selectors စတဲ့ အခြေခံအယူအဆတွေ
- **အကောင်အထည်ဖော်** မျက်နှာပြင်အရွယ်အစားအမျိုးမျိုးကို တုံ့ပြန်နိုင်တဲ့ positioning နဲ့ layout နည်းလမ်းတွေ
- **တည်ဆောက်** CSS shapes နဲ့ styling ကို အသုံးပြုပြီး terrarium container

### ကြိုတင်လိုအပ်ချက်

သင့် terrarium အတွက် HTML structure ကို အရင်သင်ခန်းစာမှာ ပြီးစီးထားပြီး အလှဆင်ဖို့ အသင့်ဖြစ်နေဖို့လိုအပ်ပါတယ်။

> 📺 **ဗီဒီယိုအရင်းအမြစ်**: ဒီအသုံးဝင်တဲ့ video walkthrough ကိုကြည့်ပါ
>
> [![CSS အခြေခံ Tutorial](https://img.youtube.com/vi/6yIdOIV9p1I/0.jpg)](https://www.youtube.com/watch?v=6yIdOIV9p1I)

### သင့် CSS ဖိုင်ကို စတင်တပ်ဆင်ခြင်း

အလှဆင်မှုကို စတင်လုပ်နိုင်ဖို့ HTML နဲ့ CSS ကို ချိတ်ဆက်ဖို့လိုအပ်ပါတယ်။ ဒီချိတ်ဆက်မှုက browser ကို သင့် terrarium အတွက် styling အညွှန်းတွေကို ဘယ်မှာရှာရမယ်ဆိုတာ ပြောပြပေးပါတယ်။

သင့် terrarium folder မှာ `style.css` ဆိုတဲ့ ဖိုင်အသစ်တစ်ခုဖန်တီးပြီး HTML document ရဲ့ `<head>` အပိုင်းမှာ link လုပ်ပါ:

```html
<link rel="stylesheet" href="./style.css" />
```

**ဒီ code ကဘာလုပ်သလဲဆိုရင်:**
- **ဖန်တီး** HTML နဲ့ CSS ဖိုင်တွေကို ချိတ်ဆက်မှု
- **ပြောပြ** browser ကို `style.css` မှာရှိတဲ့ styles တွေကို load နဲ့ apply လုပ်ဖို့
- **အသုံးပြု** `rel="stylesheet"` attribute ကို CSS ဖိုင်အဖြစ် သတ်မှတ်ဖို့
- **ရည်ညွှန်း** ဖိုင်လမ်းကြောင်းကို `href="./style.css"` နဲ့

## CSS Cascade ကိုနားလည်ခြင်း

CSS ကို "Cascading" Style Sheets လို့ခေါ်တာ ဘာကြောင့်လဲဆိုတာ သင်မေးဖူးပါသလား? Styles တွေဟာ ရေတံခွန်လိုမျိုး ကျဆင်းပြီး တစ်ခါတစ်လေ အချင်းချင်း ဆန့်ကျင်မှုရှိတတ်ပါတယ်။

စစ်တပ်အမိန့်ပေးပုံစံကို စဉ်းစားကြည့်ပါ - general order က "စစ်သားအားလုံး အစိမ်းရောင်ဝတ်ဆင်ပါ" လို့ပြောနိုင်ပေမယ့် သင့် unit အတွက် အထူးအမိန့်က "အခမ်းအနားအတွက် dress blues ဝတ်ဆင်ပါ" လို့ပြောနိုင်ပါတယ်။ အထူးအမိန့်က ပိုအရေးပါပါတယ်။ CSS ကလည်း ဒီလို logic ကိုလိုက်နာပြီး ဒီ hierarchy ကိုနားလည်ခြင်းက debugging ကို ပိုမိုလွယ်ကူစေပါတယ်။

### Cascade Priority ကို စမ်းသပ်ခြင်း

Style conflict ကို ဖန်တီးပြီး cascade ကို လေ့လာကြည့်ရအောင်။ အရင်ဆုံး `<h1>` tag မှာ inline style တစ်ခုထည့်ပါ:

```html
<h1 style="color: red">My Terrarium</h1>
```

**ဒီ code ကဘာလုပ်သလဲဆိုရင်:**
- **အနီရောင်** ကို `<h1>` element မှာ တိုက်ရိုက် apply လုပ်ခြင်း
- **အသုံးပြု** `style` attribute ကို HTML မှာ CSS ကို embed လုပ်ဖို့
- **ဖန်တီး** အမြင့်ဆုံး priority style rule ကို ဒီ element အတွက်

နောက်တစ်ဆင့်မှာ `style.css` ဖိုင်မှာ ဒီ rule ကို ထည့်ပါ:

```css
h1 {
  color: blue;
}
```

**အပေါ်မှာ:**
- **သတ်မှတ်** CSS rule ကို `<h1>` elements အားလုံးကို target လုပ်ဖို့
- **သတ်မှတ်** text color ကို အပြာရောင်ဖြစ်အောင် external stylesheet ကိုအသုံးပြု
- **ဖန်တီး** inline styles ထက် priority နည်းတဲ့ rule

✅ **အသိပညာစစ်ဆေးမှု**: သင့် web app မှာ ဘယ်ရောင်ပြမလဲ? အဲ့ဒီရောင်က ဘာကြောင့် အနိုင်ရသလဲ? သင် style တွေကို override လုပ်ချင်တဲ့အခါ ဘယ်လိုလုပ်မလဲ?

```mermaid
flowchart TD
    A["Browser encounters h1 element"] --> B{"Check for inline styles"}
    B -->|Found| C["style='color: red'"] 
    B -->|None| D{"Check for ID rules"}
    C --> E["Apply red color (1000 points)"]
    D -->|Found| F["#heading { color: green }"]
    D -->|None| G{"Check for class rules"}
    F --> H["Apply green color (100 points)"]
    G -->|Found| I[".title { color: blue }"]
    G -->|None| J{"Check element rules"}
    I --> K["Apply blue color (10 points)"]
    J -->|Found| L["h1 { color: purple }"]
    J -->|None| M["Use browser default"]
    L --> N["Apply purple color (1 point)"]
    
    style C fill:#ff6b6b
    style F fill:#51cf66
    style I fill:#339af0
    style L fill:#9775fa
```

> 💡 **CSS Priority Order (အမြင့်ဆုံးမှ အနိမ့်ဆုံး):**
> 1. **Inline styles** (style attribute)
> 2. **IDs** (#myId)
> 3. **Classes** (.myClass) နဲ့ attributes
> 4. **Element selectors** (h1, div, p)
> 5. **Browser defaults**

## CSS Inheritance ကို လေ့လာခြင်း

CSS inheritance ဟာ genetics လိုမျိုး - elements တွေဟာ သူ့ရဲ့ parent elements တွေကနေ property တစ်ချို့ကို အလိုအလျောက်ရရှိပါတယ်။ body element မှာ font family ကို set လုပ်လိုက်ရင် အတွင်းမှာရှိတဲ့ text အားလုံးဟာ အဲ့ဒီ font ကို အလိုအလျောက်အသုံးပြုပါတယ်။ ဒါဟာ Habsburg မိသားစုရဲ့ ထင်ရှားတဲ့ jawline က မိသားစုအဆင့်ဆင့်မှာ အလိုအလျောက်ပေါ်လာတာလိုမျိုးပါပဲ။

ဒါပေမယ့် အရာအားလုံးကို inherit မလုပ်ပါဘူး။ Text style တွေဖြစ်တဲ့ fonts နဲ့ colors တွေကတော့ inherit လုပ်ပေမယ့် layout properties တွေဖြစ်တဲ့ margins နဲ့ borders တွေကတော့ မလုပ်ပါဘူး။ ကလေးတွေဟာ ရုပ်ပိုင်းဆိုင်ရာအရည်အချင်းတွေကို inherit လုပ်ပေမယ့် သူ့မိဘရဲ့ ဖက်ရှင်ရွေးချယ်မှုတွေကိုတော့ မလုပ်ပါဘူး။

### Font Inheritance ကို ကြည့်ရှုခြင်း

`<body>` element မှာ font family ကို set လုပ်ပြီး inheritance ကို လေ့လာကြည့်ရအောင်:

```css
body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}
```

**ဒီမှာဖြစ်ပျက်တာကို ခွဲခြမ်းစိတ်ဖြာခြင်း:**
- **သတ်မှတ်** font family ကို page အားလုံးအတွက် `<body>` element ကို target လုပ်ပြီး
- **အသုံးပြု** font stack ကို fallback options တွေနဲ့ browser compatibility ပိုကောင်းအောင်
- **အသုံးပြု** ခေတ်သစ် system fonts တွေကို operating systems အမျိုးမျိုးမှာ အဆင်ပြေစေဖို့
- **သေချာစေ** child elements အားလုံးမှာ font ကို inherit လုပ်ဖို့ (override မလုပ်ရင်)

သင့် browser ရဲ့ developer tools (F12) ကိုဖွင့်ပြီး Elements tab ကိုသွားပါ၊ `<h1>` element ကို inspect လုပ်ပါ။ `<body>` ကနေ font family ကို inherit လုပ်တာကို သင်တွေ့ပါလိမ့်မယ်:

![inherited font](../../../../translated_images/1.cc07a5cbe114ad1d4728c35134584ac1b87db688eff83cf75985cf31fe0ed95c.my.png)

✅ **စမ်းသပ်မှုအချိန်**: `<body>` မှာ `color`, `line-height`, `text-align` စတဲ့ inheritable properties တွေကို set လုပ်ကြည့်ပါ။ သင့် heading နဲ့ အခြား elements တွေမှာ ဘာဖြစ်သလဲ?

> 📝 **Inheritable Properties တွေမှာ**: `color`, `font-family`, `font-size`, `line-height`, `text-align`, `visibility`
>
> **Non-Inheritable Properties တွေမှာ**: `margin`, `padding`, `border`, `width`, `height`, `position`

### 🔄 **သင်ခန်းစာအခြေခံအချက်များ**
**CSS အခြေခံနားလည်မှု**: Selectors ကိုသွားမတိုင်မီ သင်:
- ✅ cascade နဲ့ inheritance ကြားကွာခြားချက်ကိုရှင်းပြနိုင်
- ✅ specificity conflict မှာ ဘယ် style က အနိုင်ရမယ်ဆိုတာခန့်မှန်းနိုင်
- ✅ parent elements ကနေ inherit လုပ်တဲ့ properties တွေကို ဖော်ပြနိုင်
- ✅ CSS ဖိုင်တွေကို HTML နဲ့ မှန်ကန်စွာချိတ်ဆက်နိုင်

**အမြန်စမ်းသပ်မှု**: ဒီ styles တွေရှိရင် `<div class="special">` အတွင်းမှာရှိတဲ့ `<h1>` ရဲ့အရောင် ဘာဖြစ်မလဲ?
```css
div { color: blue; }
.special { color: green; }
h1 { color: red; }
```
*အဖြေ: အနီရောင် (element selector က h1 ကိုတိုက်ရိုက် target လုပ်ထား)*

## CSS Selectors ကို ကျွမ်းကျင်စွာအသုံးပြုခြင်း

CSS selectors တွေဟာ သင့်ကို specific elements တွေကို target လုပ်ဖို့ နည်းလမ်းပေးပါတယ်။ အဲ့ဒါဟာ တိကျတဲ့ညွှန်ကြားချက်ပေးတာလိုမျိုး - "အိမ်" လို့မပြောပဲ "Maple Street မှာရှိတဲ့ အနက်ရောင်တံခါးနဲ့ အပြာရောင်အိမ်" လို့ပြောတာလိုမျိုးပါပဲ။

CSS က တိကျမှုရှိတဲ့ နည်းလမ်းမျိုးစုံကို ပေးပါတယ်၊ သင့်အလုပ်အတွက် သင့်တော်တဲ့ selector ကို ရွေးချယ်ဖို့လိုပါတယ်။ တစ်ခန်းလုံးကို အလှဆင်ဖို့လိုတတ်သလို တစ်ခန်းတည်းကို အလှဆင်ဖို့လည်းလိုတတ်ပါတယ်။

### Element Selectors (Tags)

Element selectors တွေဟာ HTML elements တွေကို သူ့ tag name နဲ့ target လုပ်ပါတယ်။ အဲ့ဒါတွေဟာ page တစ်ခုလုံးမှာ အကျယ်အပြန့် အသုံးပြုနိုင်တဲ့ base styles တွေကို set လုပ်ဖို့ အကောင်းဆုံးဖြစ်ပါတယ်:

```css
body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  margin: 0;
  padding: 0;
}

h1 {
  color: #3a241d;
  text-align: center;
  font-size: 2.5rem;
  margin-bottom: 1rem;
}
```

**ဒီ styles တွေကိုနားလည်ခြင်း:**
- **သတ်မှတ်** consistent typography ကို page တစ်ခုလုံးအတွက် `body` selector နဲ့
- **ဖယ်ရှား** default browser margins နဲ့ padding တွေကို control ပိုကောင်းအောင်
- **အလှဆင်** heading elements အားလုံးကို color, alignment, spacing နဲ့
- **အသုံးပြု** `rem` units ကို font size ကို scalable, accessible ဖြစ်အောင်

Element selectors တွေဟာ general styling အတွက် အကောင်းဆုံးဖြစ်ပေမယ့် သင့် terrarium မှာရှိတဲ့ အပင်တွေလို individual components တွေကို အလှဆင်ဖို့ပို specific selectors တွေလိုအပ်ပါလိမ့်မယ်။

### ID Selectors for Unique Elements

ID selectors တွေဟာ `#` symbol ကိုအသုံးပြုပြီး specific `id` attributes ရှိတဲ့ elements တွေကို target လုပ်ပါတယ်။ ID တွေဟာ page တစ်ခုမှာ unique ဖြစ်ရမယ်ဆိုတော့ အထူး element တွေကို အလှဆင်ဖို့ အကောင်းဆုံးဖြစ်ပါတယ်။

အခုတော့ အပင်တွေရှိမယ့် terrarium ရဲ့ ဘေး container တွေကို အလှဆင်ဖို့ styling ကို ဖန်တီးကြည့်ရအောင်:

```css
#left-container {
  background-color: #f5f5f5;
  width: 15%;
  left: 0;
  top: 0;
  position: absolute;
  height: 100vh;
  padding: 1rem;
  box-sizing: border-box;
}

#right-container {
  background-color: #f5f5f5;
  width: 15%;
  right: 0;
  top: 0;
  position: absolute;
  height: 100vh;
  padding: 1rem;
  box-sizing: border-box;
}
```

**ဒီ code ကဘာလုပ်သလဲဆိုရင်:**
- **Position** containers တွေကို screen edges မှာ `absolute` positioning ကိုအသုံးပြုပြီးထားခြင်း
- **အသုံးပြု** `vh` (viewport height) units ကို screen size နဲ့အညီ height ကို responsive ဖြစ်အောင်
- **အသုံးပြု** `box-sizing: border-box` ကို padding ကို total width ထဲမှာထည့်ဖို့
- **ဖယ်ရှား** zero values မှာမလိုအပ်တဲ့ `px` units တွေကို
- **သတ်မှတ်** subtle background color ကို stark gray ထက် ပိုလှစေဖို့

✅ **Code Quality Challenge**: ဒီ CSS က DRY (Don't Repeat Yourself) principle ကို ချိုးဖောက်ထားတာကို သတိထားပါ။ ID နဲ့ class နှစ်ခုလုံးကို အသုံးပြုပြီး refactor လုပ်နိုင်မလား?

**တိုးတက်တဲ့နည်းလမ်း:**
```html
<div id="left-container" class="container"></div>
<div id="right-container" class="container"></div>
```

```css
.container {
  background-color: #f5f5f5;
  width: 15%;
  top: 0;
  position: absolute;
  height: 100vh;
  padding: 1rem;
  box-sizing: border-box;
}

#left-container {
  left: 0;
}

#right-container {
  right: 0;
}
```

### Class Selectors for Reusable Styles

Class selectors တွေဟာ `.` symbol ကိုအသုံးပြုပြီး element တွေကို target လုပ်ပါတယ်။ ID တွေထက် Class တွေဟာ HTML တစ်ခုလုံးမှာ ပြန်အသုံးပြုနိုင်တာကြောင့် consistent styling patterns တွေကို ဖန်တီးဖို့ အကောင်းဆုံးဖြစ်ပါတယ်။

သင့် terrarium မှာ အပင်တိုင်းဟာ တူညီတဲ့ styling လိုအပ်ပေမယ့် individual positioning လည်းလိုအပ်ပါတယ်။ Shared styles အတွက် classes တွေကို အသုံးပြုပြီး Individual positioning အတွက် IDs တွေကို အသုံးပြုပါမယ်။

**အပင်တိုင်းအတွက် HTML structure:**
```html
<div class="plant-holder">
  <img class="plant" alt="Decorative plant for terrarium" id="plant1" src="../../../../translated_images/plant1.d18b18ffe73da18f8b1ac7aba73b4050af52f4a0c9174aeac464b85123fc2850.my.png" />
</div>
```

**အရေးပါတဲ့အချက်တွေကိုရှင်းပြခြင်း:**
- **အသုံးပြု** `class="plant-holder"` ကို အပင် holder အားလုံးမှာ consistent container styling အတွက်
- **အသုံးပြု** `class="plant"` ကို shared image styling နဲ့ behavior အ
- `.plant-holder` ကို `relative` အစား `absolute` သုံးမယ်ဆိုရင် layout ဘယ်လိုပြောင်းလဲမလဲ?
- `.plant` ကို `relative` positioning သို့ပြောင်းလဲတဲ့အခါ ဘာတွေဖြစ်မလဲ?

### 🔄 **သင်ကြားမှုအခြေအနေစစ်ဆေးခြင်း**
**CSS Positioning အထူးကျွမ်းကျင်မှု**: သင့်ရဲ့နားလည်မှုကိုအတည်ပြုရန် ခဏရပ်ပါ:
- ✅ Drag-and-drop အတွက် အပင်တွေကို absolute positioning သုံးရတဲ့အကြောင်း ရှင်းပြနိုင်ပါသလား?
- ✅ Relative containers တွေက positioning context ကိုဘယ်လိုဖန်တီးပေးသလဲဆိုတာ နားလည်ပါသလား?
- ✅ ဘယ်လိုကြောင့် Side containers တွေမှာ absolute positioning ကိုသုံးထားတာလဲ?
- ✅ Position declarations တွေကို အကုန်လုံးဖယ်လိုက်ရင် ဘာတွေဖြစ်မလဲ?

**အမှန်တကယ်ကမ္ဘာနှင့်ဆက်စပ်မှု**: CSS positioning က ကမ္ဘာ့ layout ကိုဘယ်လိုရိုက်ပြနေသလဲဆိုတာတွေးကြည့်ပါ:
- **Static**: စင်ပေါ်မှာရှိတဲ့စာအုပ်တွေ (သဘာဝအတိုင်းအဆင့်လိုက်စီထားမှု)
- **Relative**: စာအုပ်ကိုနည်းနည်းရွှေ့ပြီး သူ့နေရာမှာပဲထားထားခြင်း
- **Absolute**: စာမျက်နှာနံပါတ်တစ်ခုမှာ bookmark တစ်ခုထားခြင်း
- **Fixed**: စာမျက်နှာတွေကိုလှိမ့်နေတဲ့အခါမှာလည်းမြင်နိုင်တဲ့ sticky note

## CSS ဖြင့် Terrarium တည်ဆောက်ခြင်း

အခုတော့ CSS ကိုသာအသုံးပြုပြီး ဖန်ခွက်တစ်ခုကို တည်ဆောက်မယ် - ပုံတွေ၊ graphic software တွေမလိုပါဘူး။

Positioning နဲ့ transparency ကိုအသုံးပြုပြီး အမှန်တကယ်လိုက်တဲ့ဖန်၊ အရိပ်၊ နက်ရှိုင်းမှု effect တွေဖန်တီးခြင်းက CSS ရဲ့ visual စွမ်းရည်ကိုပြသပါတယ်။ ဒီနည်းလမ်းက Bauhaus လှုပ်ရှားမှုမှာ architect တွေက ရိုးရှင်းတဲ့ geometric ပုံစံတွေကိုအသုံးပြုပြီး ရှုပ်ထွေးပြီးလှပတဲ့ဖွဲ့စည်းမှုတွေဖန်တီးခဲ့တဲ့နည်းလမ်းနဲ့တူပါတယ်။ ဒီအခြေခံတွေကိုနားလည်ပြီးရင် CSS နည်းလမ်းတွေကို web design အများစုမှာတွေ့နိုင်ပါလိမ့်မယ်။

```mermaid
flowchart LR
    A[Jar Top] --> E[Complete Terrarium]
    B[Jar Walls] --> E
    C[Dirt Layer] --> E
    D[Jar Bottom] --> E
    F[Glass Effects] --> E
    
    A1["50% width<br/>5% height<br/>Top position"] --> A
    B1["60% width<br/>80% height<br/>Rounded corners<br/>0.5 opacity"] --> B
    C1["60% width<br/>5% height<br/>Dark brown<br/>Bottom layer"] --> C
    D1["50% width<br/>1% height<br/>Bottom position"] --> D
    F1["Subtle shadows<br/>Transparency<br/>Z-index layering"] --> F
    
    style E fill:#d1e1df,stroke:#3a241d
    style A fill:#e8f5e8
    style B fill:#e8f5e8
    style C fill:#8B4513
    style D fill:#e8f5e8
```

### ဖန်ခွက်အစိတ်အပိုင်းတွေဖန်တီးခြင်း

Terrarium jar ကို အစိတ်အပိုင်းအလိုက်တည်ဆောက်ကြမယ်။ Responsive design အတွက် absolute positioning နဲ့ percentage-based sizing ကိုအသုံးပြုထားပါတယ်:

```css
.jar-walls {
  height: 80%;
  width: 60%;
  background: #d1e1df;
  border-radius: 1rem;
  position: absolute;
  bottom: 0.5%;
  left: 20%;
  opacity: 0.5;
  z-index: 1;
  box-shadow: inset 0 0 2rem rgba(0, 0, 0, 0.1);
}

.jar-top {
  width: 50%;
  height: 5%;
  background: #d1e1df;
  position: absolute;
  bottom: 80.5%;
  left: 25%;
  opacity: 0.7;
  z-index: 1;
  border-radius: 0.5rem 0.5rem 0 0;
}

.jar-bottom {
  width: 50%;
  height: 1%;
  background: #d1e1df;
  position: absolute;
  bottom: 0;
  left: 25%;
  opacity: 0.7;
  border-radius: 0 0 0.5rem 0.5rem;
}

.dirt {
  width: 60%;
  height: 5%;
  background: #3a241d;
  position: absolute;
  border-radius: 0 0 1rem 1rem;
  bottom: 1%;
  left: 20%;
  opacity: 0.7;
  z-index: -1;
}
```

**Terrarium တည်ဆောက်မှုကိုနားလည်ခြင်း:**
- **Percentage-based dimensions** ကိုအသုံးပြုပြီး screen size အားလုံးမှာ responsive scaling ရရှိစေခြင်း
- **Absolute positioning** ကိုအသုံးပြုပြီး အစိတ်အပိုင်းတွေကိုတိကျစွာ align နဲ့ stack လုပ်ခြင်း
- **Opacity values** ကိုအသုံးပြုပြီး ဖန် transparency effect ဖန်တီးခြင်း
- **Z-index layering** ကိုအသုံးပြုပြီး အပင်တွေ jar အတွင်းမှာပေါ်လာစေခြင်း
- **Box-shadow နဲ့ border-radius** ကိုအသုံးပြုပြီး အမှန်တကယ်လိုက်တဲ့ပုံစံရရှိစေခြင်း

### Percentages ဖြင့် Responsive Design

Dimensions အားလုံးကို fixed pixel values အစား percentage တွေကိုအသုံးပြုထားတာကိုသတိထားပါ:

**အရေးကြီးတဲ့အကြောင်းအရာ:**
- **အာမခံခြင်း** terrarium က screen size မည်သည့်အမျိုးအစားမှာမဆို proportionally scale ဖြစ်စေခြင်း
- **ထိန်းသိမ်းခြင်း** jar အစိတ်အပိုင်းတွေကြား visual relationships တွေကိုထိန်းသိမ်းခြင်း
- **ပေးခြင်း** mobile phone ကနေ desktop monitor အထိ consistent အတွေ့အကြုံရရှိစေခြင်း
- **အလျင်အမြန်ပြောင်းလဲနိုင်ခြင်း** visual layout မပျက်စီးစေဘဲ design ကိုအလျင်အမြန်ပြောင်းလဲနိုင်စေခြင်း

### CSS Units ကိုအသုံးပြုခြင်း

Border-radius အတွက် `rem` units ကိုအသုံးပြုထားပြီး root font size ကိုအခြေခံပြီး scale ဖြစ်စေပါတယ်။ ဒီနည်းလမ်းက user font preferences ကိုလည်းလေးစားတဲ့ accessible design တွေဖန်တီးနိုင်စေပါတယ်။ [CSS relative units](https://www.w3.org/TR/css-values-3/#font-relative-lengths) ကို official specification မှာပိုမိုလေ့လာပါ။

✅ **Visual Experimentation**: ဒီ value တွေကိုပြောင်းလဲပြီး effect တွေကိုကြည့်ရှုပါ:
- Jar opacity ကို 0.5 ကနေ 0.8 သို့ပြောင်းလဲပါ - ဖန်ပုံစံကိုဘယ်လိုအကျိုးသက်ရောက်မှုရှိမလဲ?
- Dirt color ကို `#3a241d` ကနေ `#8B4513` သို့ပြောင်းလဲပါ - visual impact ဘယ်လိုဖြစ်မလဲ?
- Dirt ရဲ့ `z-index` ကို 2 သို့ပြောင်းလဲပါ - layering မှာဘာတွေဖြစ်မလဲ?

### 🔄 **သင်ကြားမှုအခြေအနေစစ်ဆေးခြင်း**
**CSS Visual Design နားလည်မှု**: Visual CSS ကိုနားလည်မှုကိုအတည်ပြုပါ:
- ✅ Percentage-based dimensions တွေက responsive design ကိုဘယ်လိုဖန်တီးပေးသလဲ?
- ✅ Opacity က ဖန် transparency effect ကိုဘယ်လိုဖန်တီးပေးသလဲ?
- ✅ Z-index က element layering မှာဘယ်လိုအခန်းကဏ္ဍရှိသလဲ?
- ✅ Border-radius values တွေက jar shape ကိုဘယ်လိုဖန်တီးပေးသလဲ?

**Design Principle**: ရိုးရှင်းတဲ့ပုံစံတွေကနေရှုပ်ထွေးတဲ့ visuals တွေကိုဘယ်လိုတည်ဆောက်ထားသလဲသတိထားပါ:
1. **Rectangles** → **Rounded rectangles** → **Jar components**
2. **Flat colors** → **Opacity** → **Glass effect**
3. **Individual elements** → **Layered composition** → **3D appearance**

---

## GitHub Copilot Agent Challenge 🚀

Agent mode ကိုအသုံးပြုပြီးအောက်ပါ challenge ကိုပြီးစီးပါ:

**Description:** Terrarium အပင်တွေကို သဘာဝလေတိုက်မှု effect ကို simulation လုပ်တဲ့ CSS animation ဖန်တီးပါ။ CSS animations, transforms, နဲ့ keyframes တွေကိုလေ့ကျင့်ပြီး terrarium ရဲ့ visual appeal ကိုတိုးမြှင့်ပေးပါမည်။

**Prompt:** Terrarium အပင်တွေကို အနည်းငယ်ဘယ်ဘက်နဲ့ညာဘက်ကို (2-3 ဒီဂရီ) လှည့်ပြီး 3-4 စက္ကန့်ကြာတဲ့ swaying animation ဖန်တီးပါ။ Animation ကို `.plant` class မှာအသုံးပြုပါ။ Animation ကိုအမြဲပြန်လုပ်စေပြီး natural movement အတွက် easing function ကိုအသုံးပြုပါ။

[Agent mode](https://code.visualstudio.com/blogs/2025/02/24/introducing-copilot-agent-mode) အကြောင်းပိုမိုလေ့လာပါ။

## 🚀 Challenge: Glass Reflections ထည့်သွင်းခြင်း

Terrarium ကိုအမှန်တကယ်လိုက်တဲ့ ဖန် reflection တွေထည့်သွင်းပြီး design ကိုတိုးမြှင့်ဖို့အဆင်သင့်ဖြစ်ပါပြီ။

Light က ဖန်မျက်နှာပြင်ပေါ်မှာဘယ်လိုပြန်လည်ထင်ရောက်မှုရှိတယ်ဆိုတာ simulation လုပ်တဲ့ highlight တွေကို subtle အနည်းငယ်ထည့်သွင်းပါမည်။ ဒီနည်းလမ်းက Renaissance ပန်းချီဆရာတွေက Jan van Eyck လိုပန်းချီဆရာတွေက light နဲ့ reflection ကိုအသုံးပြုပြီး painted glass ကို 3D ပုံစံလိုပုံဖော်ခဲ့တဲ့နည်းလမ်းနဲ့တူပါတယ်။ သင့်ရဲ့ရည်မှန်းချက်မှာအောက်ပါအရာတွေပါဝင်ပါတယ်:

![finished terrarium](../../../../translated_images/terrarium-final.2f07047ffc597d0a06b06cab28a77801a10dd12fdb6c7fc630e9c40665491c53.my.png)

**သင့်ရဲ့ challenge:**
- **Create** ဖန် reflection အတွက် အနည်းငယ်ဖြူရောင် သို့မဟုတ် အလင်းရောင် oval shapes
- **Position** အစိတ်အပိုင်းတွေကို jar ရဲ့ဘယ်ဘက်မှာ strategic အနေအထားထားခြင်း
- **Apply** အမှန်တကယ်လိုက်တဲ့ light reflection အတွက် opacity နဲ့ blur effects
- **Use** `border-radius` ကိုအသုံးပြုပြီး organic, bubble-like shapes ဖန်တီးခြင်း
- **Experiment** gradients သို့မဟုတ် box-shadows ကိုအသုံးပြုပြီး realism ကိုတိုးမြှင့်ခြင်း

## Post-Lecture Quiz

[Post-lecture quiz](https://ff-quizzes.netlify.app/web/quiz/18)

## CSS အသိပညာကိုတိုးချဲ့ပါ

CSS ကိုစတင်လေ့လာတဲ့အခါမှာရှုပ်ထွေးနေတတ်ပေမယ့် ဒီ core concepts တွေကိုနားလည်ပြီးရင် advanced techniques တွေကိုလေ့လာဖို့အခြေခံတည်ဆောက်ပေးပါတယ်။

**သင့်ရဲ့ CSS လေ့လာရမယ့်နောက်ထပ်အပိုင်းများ:**
- **Flexbox** - element alignment နဲ့ distribution ကိုရိုးရှင်းစေခြင်း
- **CSS Grid** - ရှုပ်ထွေးတဲ့ layout တွေဖန်တီးဖို့အတွက် tools တွေကိုပေးခြင်း
- **CSS Variables** - ထပ်တလဲလဲရေးသားမှုကိုလျှော့ချပြီး maintainability ကိုတိုးမြှင့်ခြင်း
- **Responsive design** - screen size အမျိုးမျိုးမှာ site တွေကိုအဆင်ပြေစေခြင်း

### Interactive Learning Resources

ဒီ concept တွေကိုအတူတူလေ့ကျင့်နိုင်တဲ့ game တွေ:
- 🐸 [Flexbox Froggy](https://flexboxfroggy.com/) - Flexbox ကို challenge တွေဖြင့်ကျွမ်းကျင်ပါ
- 🌱 [Grid Garden](https://codepip.com/games/grid-garden/) - CSS Grid ကို virtual carrots တွေစိုက်ပြီးလေ့လာပါ
- 🎯 [CSS Battle](https://cssbattle.dev/) - Coding challenges တွေဖြင့် CSS skills ကိုစမ်းသပ်ပါ

### Additional Learning

CSS အခြေခံကို Microsoft Learn module မှာပြီးစီးပါ: [Style your HTML app with CSS](https://docs.microsoft.com/learn/modules/build-simple-website/4-css-basics/?WT.mc_id=academic-77807-sagibbon)

### ⚡ **နောက် ၅ မိနစ်အတွင်းလုပ်နိုင်တာ**
- [ ] DevTools ကိုဖွင့်ပြီး Elements panel ကိုအသုံးပြုပြီး website တစ်ခုရဲ့ CSS styles ကို inspect လုပ်ပါ
- [ ] CSS file တစ်ခုဖန်တီးပြီး HTML page နဲ့ချိတ်ဆက်ပါ
- [ ] Colors တွေကို hex, RGB, နဲ့ named colors နည်းလမ်းအမျိုးမျိုးနဲ့ပြောင်းလဲကြည့်ပါ
- [ ] Box model ကိုလေ့ကျင့်ပြီး div မှာ padding နဲ့ margin ထည့်ပါ

### 🎯 **နောက်တစ်နာရီအတွင်းအောင်မြင်နိုင်တာ**
- [ ] Post-lesson quiz ကိုပြီးစီးပြီး CSS အခြေခံကိုပြန်လည်သုံးသပ်ပါ
- [ ] HTML page ကို fonts, colors, နဲ့ spacing တွေဖြင့် style လုပ်ပါ
- [ ] Flexbox သို့မဟုတ် grid ကိုအသုံးပြုပြီး layout တစ်ခုဖန်တီးပါ
- [ ] CSS transitions ကိုအသုံးပြုပြီး smooth effects တွေကိုစမ်းသပ်ပါ
- [ ] Media queries ကိုအသုံးပြုပြီး responsive design ကိုလေ့ကျင့်ပါ

### 📅 **သင့်ရဲ့ CSS Adventure တစ်ပတ်တာ**
- [ ] Creative flair နဲ့ terrarium styling assignment ကိုပြီးစီးပါ
- [ ] CSS Grid ကိုကျွမ်းကျင်ဖို့ photo gallery layout တစ်ခုတည်ဆောက်ပါ
- [ ] CSS animations ကိုလေ့လာပြီး design တွေကိုအသက်သွင်းပါ
- [ ] Sass သို့မဟုတ် Less လို CSS preprocessors တွေကိုလေ့လာပါ
- [ ] Design principles တွေကိုလေ့လာပြီး CSS မှာအသုံးပြုပါ
- [ ] Online မှာတွေ့တဲ့ design တွေကိုခွဲခြမ်းစိတ်ဖြာပြီးပြန်လည်ဖန်တီးပါ

### 🌟 **သင့်ရဲ့ Design Mastery တစ်လတာ**
- [ ] Responsive website design system တစ်ခုလုံးကိုတည်ဆောက်ပါ
- [ ] CSS-in-JS သို့မဟုတ် Tailwind လို utility-first frameworks တွေကိုလေ့လာပါ
- [ ] Open source projects တွေမှာ CSS improvements တွေကိုအထောက်အကူပြုပါ
- [ ] CSS custom properties နဲ့ containment လို advanced CSS concepts တွေကိုကျွမ်းကျင်ပါ
- [ ] Modular CSS နဲ့ reusable component libraries တွေကိုဖန်တီးပါ
- [ ] CSS ကိုလေ့လာနေသူတွေကို mentor လုပ်ပြီး design knowledge ကိုမျှဝေပါ

## 🎯 CSS Mastery Timeline

```mermaid
timeline
    title CSS Learning Progression
    
    section Foundation (10 minutes)
        File Connection: Link CSS to HTML
                       : Understand cascade rules
                       : Learn inheritance basics
        
    section Selectors (15 minutes)
        Targeting Elements: Element selectors
                          : Class patterns
                          : ID specificity
                          : Combinators
        
    section Box Model (20 minutes)
        Layout Fundamentals: Margin and padding
                           : Border properties
                           : Content sizing
                           : Box-sizing behavior
        
    section Positioning (25 minutes)
        Element Placement: Static vs relative
                         : Absolute positioning
                         : Z-index layering
                         : Responsive units
        
    section Visual Design (30 minutes)
        Styling Mastery: Colors and opacity
                       : Shadows and effects
                       : Transitions
                       : Transform properties
        
    section Responsive Design (45 minutes)
        Multi-Device Support: Media queries
                            : Flexible layouts
                            : Mobile-first approach
                            : Viewport optimization
        
    section Advanced Techniques (1 week)
        Modern CSS: Flexbox layouts
                  : CSS Grid systems
                  : Custom properties
                  : Animation keyframes
        
    section Professional Skills (1 month)
        CSS Architecture: Component patterns
                        : Maintainable code
                        : Performance optimization
                        : Cross-browser compatibility
```

### 🛠️ CSS Toolkit အကျဉ်းချုပ်

ဒီသင်ခန်းစာပြီးစီးပြီးနောက်မှာ သင့်မှာရှိတာတွေက:
- **Cascade Understanding**: Styles တွေဘယ်လိုအတူတူနဲ့ override ဖြစ်တယ်ဆိုတာ
- **Selector Mastery**: Elements, classes, နဲ့ IDs တွေကိုတိကျစွာ target လုပ်ခြင်း
- **Positioning Skills**: Element placement နဲ့ layering ကို strategic လုပ်ခြင်း
- **Visual Design**: Glass effects, shadows, နဲ့ transparency ဖန်တီးခြင်း
- **Responsive Techniques**: Percentage-based layouts တွေ screen မည်သည့်အမျိုးအစားမှာမဆိုအဆင်ပြေစေခြင်း
- **Code Organization**: CSS structure ကိုသန့်ရှင်းပြီး maintainable ဖြစ်စေခြင်း
- **Modern Practices**: Relative units နဲ့ accessible design patterns အသုံးပြုခြင်း

**နောက်တစ်ဆင့်**: Terrarium ရဲ့ structure (HTML) နဲ့ style (CSS) ရှိပြီးပါပြီ။ နောက်ဆုံးသင်ခန်းစာမှာ JavaScript နဲ့ interactivity ထည့်သွင်းပါမည်!

## Assignment

[CSS Refactoring](assignment.md)

---

**အကြောင်းကြားချက်**:  
ဤစာရွက်စာတမ်းကို AI ဘာသာပြန်ဝန်ဆောင်မှု [Co-op Translator](https://github.com/Azure/co-op-translator) ကို အသုံးပြု၍ ဘာသာပြန်ထားပါသည်။ ကျွန်ုပ်တို့သည် တိကျမှန်ကန်မှုအတွက် ကြိုးစားနေသော်လည်း အလိုအလျောက် ဘာသာပြန်မှုများတွင် အမှားများ သို့မဟုတ် မမှန်ကန်မှုများ ပါဝင်နိုင်သည်ကို သတိပြုပါ။ မူရင်းဘာသာစကားဖြင့် ရေးသားထားသော စာရွက်စာတမ်းကို အာဏာတရားရှိသော အရင်းအမြစ်အဖြစ် သတ်မှတ်သင့်ပါသည်။ အရေးကြီးသော အချက်အလက်များအတွက် လူ့ဘာသာပြန်ပညာရှင်များကို အသုံးပြုရန် အကြံပြုပါသည်။ ဤဘာသာပြန်မှုကို အသုံးပြုခြင်းမှ ဖြစ်ပေါ်လာသော အလွဲအမှားများ သို့မဟုတ် အနားယူမှုများအတွက် ကျွန်ုပ်တို့သည် တာဝန်မယူပါ။