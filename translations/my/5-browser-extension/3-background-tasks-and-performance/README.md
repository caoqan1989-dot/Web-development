<!--
CO_OP_TRANSLATOR_METADATA:
{
  "original_hash": "b275fed2c6fc90d2b9b6661a3225faa2",
  "translation_date": "2025-10-31T01:37:49+00:00",
  "source_file": "5-browser-extension/3-background-tasks-and-performance/README.md",
  "language_code": "my"
}
-->
# Browser Extension Project Part 3: Background Tasks နှင့် Performance ကိုလေ့လာပါ

```mermaid
journey
    title Your Performance Optimization Journey
    section Foundation
      Learn browser tools: 3: Student
      Understand profiling: 4: Student
      Identify bottlenecks: 4: Student
    section Extension Features
      Build color system: 4: Student
      Create background tasks: 5: Student
      Update icons dynamically: 5: Student
    section Optimization
      Monitor performance: 5: Student
      Debug issues: 4: Student
      Polish experience: 5: Student
```

တချို့ browser extension တွေက အလွန်လျင်မြန်ပြီး တုံ့ပြန်မှုကောင်းကောင်းရှိသလို၊ တချို့ကတော့ အလွန်နှေးကွေးနေတတ်တာကို သတိထားမိပါသလား။ အဲဒီကွာခြားမှုရဲ့ လျှို့ဝှက်ချက်က နောက်ကွယ်မှာဖြစ်နေတဲ့ အရာတွေမှာရှိပါတယ်။ အသုံးပြုသူတွေက extension ရဲ့ interface ကိုနှိပ်နေချိန်မှာပဲ background process တွေက data fetching, icon updates, system resources စတာတွေကို တိတ်တိတ်ဆိတ်ဆိတ် စီမံခန့်ခွဲနေပါတယ်။

ဒီဟာက browser extension series ရဲ့ နောက်ဆုံးသင်ခန်းစာဖြစ်ပြီး သင့် carbon footprint tracker ကို smoothly အလုပ်လုပ်အောင်လုပ်ပေးမှာပါ။ သင့် extension icon ကို dynamic updates တွေထည့်ပြီး performance issue တွေကို ပြဿနာဖြစ်မတိုင်မီ သတိထားမိဖို့လေ့လာပါမယ်။ ဒါဟာ race car ကို tune လုပ်တာလိုမျိုးပါပဲ - optimization အနည်းငယ်တွေက အားလုံးအလုပ်လုပ်ပုံကို အလွန်ကြီးမားတဲ့ ကွာခြားမှုကို ဖြစ်စေတတ်ပါတယ်။

ဒီသင်ခန်းစာပြီးဆုံးချိန်မှာ သင့်မှာ polished extension ရှိပြီး web app ကောင်းတွေကို အလွန်ကောင်းတဲ့ app တွေထဲက ခွဲခြားပေးတဲ့ performance principle တွေကို နားလည်သွားပါမယ်။ Browser optimization ရဲ့ ကမ္ဘာကို ရောက်ဖို့ စတင်လိုက်ကြရအောင်။

## Pre-Lecture Quiz

[Pre-lecture quiz](https://ff-quizzes.netlify.app/web/quiz/27)

### Introduction

အရင် lessons တွေမှာ သင် form တစ်ခုတည်ဆောက်ပြီး API နဲ့ချိတ်ဆက်ပြီး asynchronous data fetching ကို handle လုပ်ခဲ့ပါတယ်။ သင့် extension က အလွန်ကောင်းမွန်စွာ ပုံစံရလာနေပါပြီ။

အခုတော့ အဆုံးသတ် touch တွေထည့်ဖို့လိုပါပြီ - carbon data အပေါ်မူတည်ပြီး extension icon ကို အရောင်ပြောင်းအောင်လုပ်တာလိုမျိုးပါ။ NASA က Apollo spacecraft ရဲ့ စနစ်တိုင်းကို optimize လုပ်ရတဲ့အခါကို သတိရစေပါတယ်။ wasted cycles သို့မဟုတ် memory မရှိအောင်လုပ်ရတာက performance အပေါ်မှာ အရေးကြီးပါတယ်။ Browser extension က NASA spacecraft လို critical မဟုတ်ပေမယ့် အဲဒီအခြေခံစနစ်တွေကတော့ အတူတူပါပဲ - efficient code က user experience ကို ပိုကောင်းစေပါတယ်။

```mermaid
mindmap
  root((Performance & Background Tasks))
    Browser Performance
      Rendering Pipeline
      Asset Optimization
      DOM Manipulation
      JavaScript Execution
    Profiling Tools
      Developer Tools
      Performance Tab
      Timeline Analysis
      Bottleneck Detection
    Extension Architecture
      Background Scripts
      Content Scripts
      Message Passing
      Icon Management
    Optimization Strategies
      Code Splitting
      Lazy Loading
      Caching
      Resource Compression
    Visual Feedback
      Dynamic Icons
      Color Coding
      Real-time Updates
      User Experience
```

## Web Performance Basics

သင့် code က အလွန်ထိရောက်စွာ အလုပ်လုပ်တဲ့အခါမှာ လူတွေက အဲဒီကွာခြားမှုကို *ခံစား*နိုင်ပါတယ်။ Page တစ်ခု အလွန်လျင်မြန်စွာ load ဖြစ်တဲ့အခါ သို့မဟုတ် animation တစ်ခု အလွန် smooth ဖြစ်တဲ့အခါကို သတိထားမိပါသလား။ အဲဒါက performance ကောင်းတဲ့အခါမှာ ဖြစ်တဲ့အရာပါ။

Performance က speed အပေါ်မှာပဲမဟုတ်ပါဘူး - clunky ဖြစ်တာနဲ့ စိတ်အနှောင့်အယှက်ဖြစ်စေတဲ့ web experience တွေမဟုတ်ဘဲ natural ဖြစ်တဲ့အရာတွေကို ဖန်တီးပေးတာပါ။ Computing ရဲ့အစောပိုင်းက Grace Hopper က သူ့ရဲ့ desk ပေါ်မှာ nanosecond (အလျားတစ်ပေရှိတဲ့ wire တစ်ချောင်း) ကိုထားပြီး light က တစ် billionth of a second အတွင်း ဘယ်လောက်အကွာအဝေးကို ခရီးသွားနိုင်တယ်ဆိုတာကို ပြသခဲ့ပါတယ်။ အဲဒါက computing မှာ microsecond တစ်ခုချင်းစီက အရေးကြီးတဲ့အကြောင်းကို ရှင်းပြတဲ့နည်းလမ်းပါ။ ဘာတွေက အလုပ်ဖြစ်ဖို့ အချိန်ယူနေရတယ်ဆိုတာကို ရှာဖွေဖို့ detective tools တွေကို လေ့လာကြရအောင်။

> "Website performance is about two things: how fast the page loads, and how fast the code on it runs." -- [Zack Grossbart](https://www.smashingmagazine.com/2012/06/javascript-profiling-chrome-developer-tools/)

Website တွေကို device အမျိုးမျိုးမှာ၊ user အမျိုးမျိုးအတွက်၊ situation အမျိုးမျိုးမှာ အလွန်လျင်မြန်စွာ အလုပ်လုပ်အောင်လုပ်ဖို့နည်းလမ်းတွေကို လေ့လာရတာက အလွန်ကျယ်ပြန့်ပါတယ်။ Standard web project သို့မဟုတ် browser extension တစ်ခုကို တည်ဆောက်တဲ့အခါမှာ သတိထားစရာအချက်အချာတွေကို အောက်မှာဖော်ပြထားပါတယ်။

Site ကို optimize လုပ်ဖို့ ပထမဆုံးအဆင့်က အဲဒီ site ရဲ့ နောက်ကွယ်မှာ တကယ်ဖြစ်နေတဲ့အရာတွေကို နားလည်ဖို့ပါ။ ကံကောင်းစွာ browser တွေမှာ အလွန်အစွမ်းထက်တဲ့ detective tools တွေပါဝင်ပြီးသားဖြစ်ပါတယ်။

```mermaid
flowchart LR
    A[HTML] --> B[Parse]
    B --> C[DOM Tree]
    D[CSS] --> E[Parse]
    E --> F[CSSOM]
    G[JavaScript] --> H[Execute]
    
    C --> I[Render Tree]
    F --> I
    H --> I
    
    I --> J[Layout]
    J --> K[Paint]
    K --> L[Composite]
    L --> M[Display]
    
    subgraph "Critical Rendering Path"
        N["1. Parse HTML"]
        O["2. Parse CSS"]
        P["3. Execute JS"]
        Q["4. Build Render Tree"]
        R["5. Layout Elements"]
        S["6. Paint Pixels"]
        T["7. Composite Layers"]
    end
    
    style M fill:#e8f5e8
    style I fill:#fff3e0
    style H fill:#ffebee
```

Edge မှာ Developer Tools ကိုဖွင့်ဖို့ အပေါ်ဘက်ညာထောင့်က အစက်သုံးစက်ကိုနှိပ်ပြီး More Tools > Developer Tools ကိုသွားပါ။ ဒါမှမဟုတ် Windows မှာ `Ctrl` + `Shift` + `I` သို့မဟုတ် Mac မှာ `Option` + `Command` + `I` ကို အသုံးပြုပါ။ အဲဒီမှာ Performance tab ကိုနှိပ်ပါ - ဒီမှာပဲ သင့်ရဲ့စုံစမ်းမှုတွေကိုလုပ်မှာပါ။

**Performance detective toolkit:**
- **Developer Tools ကိုဖွင့်ပါ** (developer အနေနဲ့ အမြဲလိုအပ်မှာပါ!)
- **Performance tab ကိုသွားပါ** - သင့် web app ရဲ့ fitness tracker လို့ထင်ပါ
- **Record button ကိုနှိပ်ပြီး** သင့် page ရဲ့အလုပ်လုပ်ပုံကိုကြည့်ပါ
- **ရလဒ်တွေကိုလေ့လာပြီး** ဘာတွေက နှေးကွေးနေတယ်ဆိုတာကိုရှာပါ

ဒီကိုစမ်းကြည့်ရအောင်။ Website တစ်ခုကိုဖွင့်ပါ (Microsoft.com ကောင်းပါတယ်) 'Record' button ကိုနှိပ်ပါ။ အဲဒီနောက် page ကို refresh လုပ်ပြီး profiler က ဖြစ်နေတဲ့အရာအားလုံးကို capture လုပ်တာကိုကြည့်ပါ။ Recording ကိုရပ်လိုက်တဲ့အခါ browser က site ကို 'scripts', 'renders', 'paints' လုပ်ပုံကို အလွန်အသေးစိတ်ဖော်ပြထားတာကိုတွေ့ပါမယ်။ Rocket launch အခါမှာ mission control က system တစ်ခုချင်းစီကို real-time data နဲ့ကြည့်နေတဲ့ပုံကို သတိရစေပါတယ်။

![Edge profiler](../../../../translated_images/profiler.5a4a62479c5df01cfec9aab74173dba13f91d2c968e1a1ae434c26165792df15.my.png)

✅ [Microsoft Documentation](https://docs.microsoft.com/microsoft-edge/devtools-guide/performance/?WT.mc_id=academic-77807-sagibbon) မှာပိုမိုအသေးစိတ်လေ့လာနိုင်ပါတယ်

> Pro tip: Browser cache ကိုရှင်းပြီး testing လုပ်ပါ - first-time visitors အတွက် site performance ကိုကြည့်ဖို့ပါ။ Repeat visits နဲ့ အလွန်ကွာခြားပါတယ်။

Profile timeline ရဲ့ element တွေကိုရွေးပြီး page load ဖြစ်နေချိန်မှာဖြစ်တဲ့အရာတွေကို zoom in လုပ်ပါ။

Profile timeline ရဲ့ အပိုင်းတစ်ခုကိုရွေးပြီး summary pane မှာ page performance ရဲ့ snapshot ကိုကြည့်ပါ:

![Edge profiler snapshot](../../../../translated_images/snapshot.97750180ebcad73794a3594b36925eb5c8dbaac9e03fec7f9b974188c9ac63c7.my.png)

Event Log pane ကိုကြည့်ပြီး event တစ်ခုချင်းစီ 15 ms ထက်ပိုကြာနေမလားစစ်ပါ:

![Edge event log](../../../../translated_images/log.804026979f3707e00eebcfa028b2b5a88cec6292f858767bb6703afba65a7d9c.my.png)

✅ Profiler ကိုနားလည်ပါ! ဒီ site ရဲ့ developer tools ကိုဖွင့်ပြီး bottleneck တွေရှိမရှိကြည့်ပါ။ ဘာ asset က အလွန်နှေးကွေးနေသလဲ။ ဘာ asset က အလွန်လျင်မြန်နေသလဲ။

```mermaid
flowchart TD
    A[Open DevTools] --> B[Navigate to Performance Tab]
    B --> C[Click Record Button]
    C --> D[Perform Actions]
    D --> E[Stop Recording]
    E --> F{Analyze Results}
    
    F --> G[Check Timeline]
    F --> H[Review Network]
    F --> I[Examine Scripts]
    F --> J[Identify Paint Events]
    
    G --> K{Long Tasks?}
    H --> L{Large Assets?}
    I --> M{Render Blocking?}
    J --> N{Expensive Paints?}
    
    K -->|Yes| O[Optimize JavaScript]
    L -->|Yes| P[Compress Assets]
    M -->|Yes| Q[Add Async/Defer]
    N -->|Yes| R[Simplify Styles]
    
    O --> S[Test Again]
    P --> S
    Q --> S
    R --> S
    
    style A fill:#e1f5fe
    style F fill:#fff3e0
    style S fill:#e8f5e8
```

## Profiling လုပ်တဲ့အခါရှာဖွေရမယ့်အရာတွေ

Profiler ကို run လုပ်တာက စတင်ခြင်းသာဖြစ်ပါတယ် - အရေးကြီးတာက အဲဒီ colorful charts တွေက ဘာကိုပြောပြနေတယ်ဆိုတာကို နားလည်နိုင်ဖို့ပါ။ စိတ်မပူပါနဲ့၊ အဲဒီ chart တွေကိုဖတ်နိုင်ဖို့ သင်တတ်လာပါမယ်။ အတွေ့အကြုံရှိတဲ့ developer တွေက ပြဿနာဖြစ်ခါနီး warning signs တွေကို အလွန်စောစောသတိထားမိတတ်ပါတယ်။

Performance troublemakers တွေ - web project တွေမှာ အလွန်လွယ်ကူစွာ sneak လုပ်လာတတ်တဲ့ ပြဿနာတွေကို ပြောကြရအောင်။ Marie Curie က lab မှာ radiation levels ကို အလွန်သေချာစွာ monitor လုပ်ရတဲ့ပုံလိုမျိုး၊ trouble brewing patterns တွေကို သတိထားမိဖို့လိုပါတယ်။ အဲဒီအရာတွေကို စောစောမိထားရင် သင့်အတွက် (သင့် user တွေအတွက်ပါ) အလွန်အဆင်ပြေစေပါမယ်။

**Asset sizes**: Website တွေက နှစ်အနည်းငယ်အတွင်း "လေး"လာတာကို တွေ့ရပါတယ်၊ အဲဒီအလေးအနက်အများစုက images တွေကနေလာတာပါ။ ဒါဟာ digital suitcases တွေထဲကို ပိုပြီးအရာတွေထည့်ထားတဲ့ပုံပါပဲ။

✅ [Internet Archive](https://httparchive.org/reports/page-weight) ကိုကြည့်ပြီး page size တွေဘယ်လိုကြီးလာတယ်ဆိုတာကိုလေ့လာပါ - အလွန်စိတ်ဝင်စားစရာကောင်းပါတယ်။

**Asset optimization လုပ်နည်း:**
- **Images တွေကို compress လုပ်ပါ**! WebP လို modern formats တွေက file size တွေကို အလွန်လျှော့ချနိုင်ပါတယ်
- **Device တစ်ခုချင်းစီအတွက် image size ကို** သင့်တော်တဲ့အတိုင်းပေးပါ - phone တွေကို desktop images အကြီးကြီးတွေမပေးပါနဲ့
- **CSS နဲ့ JavaScript ကို minify လုပ်ပါ** - byte တစ်ခုချင်းစီက အရေးကြီးပါတယ်
- **Lazy loading ကိုအသုံးပြုပါ** images တွေကို user တွေ scroll လုပ်တဲ့အခါမှ download လုပ်အောင်လုပ်ပါ

**DOM traversals**: Browser က သင့် code အပေါ်မူတည်ပြီး Document Object Model ကို တည်ဆောက်ရပါတယ်၊ page performance ကောင်းဖို့ tags တွေကို အနည်းဆုံးထားပြီး page အတွက်လိုအပ်တာတွေကိုသာ အသုံးပြုပါ။ Page တစ်ခုမှာသာလိုအပ်တဲ့ styles တွေကို main style sheet မှာထည့်စရာမလိုပါဘူး။

**DOM optimization အတွက် key strategies:**
- **HTML elements နဲ့ nesting levels ကို minimize လုပ်ပါ**
- **မလိုအပ်တဲ့ CSS rules တွေကိုဖယ်ရှားပြီး stylesheets တွေကို အကျိုးရှိအောင် consolidate လုပ်ပါ**
- **CSS ကို page တစ်ခုချင်းစီအတွက်လိုအပ်တာသာ load လုပ်ပါ**
- **HTML ကို semantic ဖြစ်အောင် structure လုပ်ပါ browser parsing ပိုကောင်းစေဖို့အတွက်**

**JavaScript**: JavaScript developer တစ်ယောက်အနေနဲ့ 'render-blocking' scripts တွေကို သတိထားမိဖို့လိုပါတယ်၊ အဲဒီ script တွေကို DOM ကို traverse နဲ့ paint လုပ်မတိုင်မီ load လုပ်ဖို့လိုပါတယ်။ Terrarium module မှာလို inline scripts တွေကို `defer` အသုံးပြုပါ။

**Modern JavaScript optimization techniques:**
- **`defer` attribute ကိုအသုံးပြုပြီး scripts တွေကို DOM parsing ပြီးမှ load လုပ်ပါ**
- **Code splitting ကိုအသုံးပြုပြီးလိုအပ်တဲ့ JavaScript ကိုသာ load လုပ်ပါ**
- **Non-critical functionality အတွက် lazy loading ကိုအသုံးပြုပါ**
- **Heavy libraries နဲ့ frameworks တွေကို minimize လုပ်ပါ**

✅ [Site Speed Test website](https://www.webpagetest.org/) မှာ site performance ကိုစစ်ဆေးတဲ့ common checks တွေကိုလေ့လာပါ။

### 🔄 **Pedagogical Check-in**
**Performance နားလည်မှု**: Extension features တွေကိုတည်ဆောက်မတိုင်မီ သင်နားလည်နိုင်ဖို့လိုအပ်တာတွေက:
- ✅ HTML က pixels ဖြစ်လာတဲ့ critical rendering path ကိုရှင်းပြနိုင်ပါ
- ✅ Web applications တွေမှာ common performance bottlenecks တွေကိုဖော်ထုတ်နိုင်ပါ
- ✅ Browser developer tools ကိုအသုံးပြုပြီး page performance ကို profile လုပ်နိုင်ပါ
- ✅ Asset size နဲ့ DOM complexity က speed ကိုဘယ်လိုသက်ရောက်တယ်ဆိုတာနားလည်နိုင်ပါ

**Quick Self-Test**: Render-blocking JavaScript ရှိတဲ့အခါ ဘာဖြစ်မလဲ?
*အဖြေ: Browser က script ကို download နဲ့ execute လုပ်ပြီးမှ HTML ကို parse နဲ့ page ကို render လုပ်နိုင်ပါတယ်*

**Real-World Performance Impact**:
- **100ms delay**: User တွေ slowdown ကိုသတိထားမိတတ်ပါတယ်
- **1 second delay**: User တွေ focus ပျောက်တတ်ပါတယ်
- **3+ seconds**: User 40% abandon လုပ်တတ်ပါတယ်
- **Mobile networks**: Performance ပိုအရေးကြီးပါတယ်

Browser က သင့်ပေးတဲ့ asset တွေကို render လုပ်ပုံကို နားလည်ပြီးရင် extension ကိုပြီးစီးဖို့ လုပ်ရမယ့်အရာတွေကိုကြည့်ရအောင်:

### Color ကိုတွက်ချက်တဲ့ function တစ်ခုဖန်တီးပါ

အခုတော့ numerical data ကို အဓိပ္ပါယ်ရှိတဲ့အရောင်တွေဖြစ်အောင်ပြောင်းပေးမယ့် function တစ်ခုကိုဖန်တီးပါမယ်။ Traffic light system လိုမျိုး - clean energy အတွက် green, high carbon intensity အတွက် red ဖြစ်ပါတယ်။

ဒီ function က API ကနေ CO2 data ကိုယူပြီး environmental impact ကိုဖော်ပြတဲ့အရောင်ကိုဆုံးဖြတ်ပေးပါမယ်။ Scientists တွေက ocean temperatures ကနေ star formation အထိ complex data patterns တွေကို heat maps မှာ color-coding အသုံးပြုတဲ့ပုံလိုမျိုးပါ။ `/src/index.js` မှာ `const` variables တွေ setup လုပ်ပြီးနောက်မှာ ဒီ function ကိုထည့်ပါ:

```mermaid
flowchart LR
    A[CO2 Value] --> B[Find Closest Scale Point]
    B --> C[Get Scale Index]
    C --> D[Map to Color]
    D --> E[Send to Background]
    
    subgraph "Color Scale"
        F["0-150: Green (Clean)"]
        G["150-600: Yellow (Moderate)"]
        H["600-750: Orange (High)"]
        I["750+: Brown (Very High)"]
    end
    
    subgraph "Message Passing"
        J[Content Script]
        K[chrome.runtime.sendMessage]
        L[Background Script]
        M[Icon Update]
    end
    
    style A fill:#e1f5fe
    style D fill:#e8f5e8
    style E fill:#fff3e0
```

```javascript
function calculateColor(value) {
	// Define CO2 intensity scale (grams per kWh)
	const co2Scale = [0, 150, 600, 750, 800];
	// Corresponding colors from green (clean) to dark brown (high carbon)
	const colors = ['#2AA364', '#F5EB4D', '#9E4229', '#381D02', '#381D02'];

	// Find the closest scale value to our input
	const closestNum = co2Scale.sort((a, b) => {
		return Math.abs(a - value) - Math.abs(b - value);
	})[0];
	
	console.log(`${value} is closest to ${closestNum}`);
	
	// Find the index for color mapping
	const num = (element) => element > closestNum;
	const scaleIndex = co2Scale.findIndex(num);

	const closestColor = colors[scaleIndex];
	console.log(scaleIndex, closestColor);

	// Send color update message to background script
	chrome.runtime.sendMessage({ action: 'updateIcon', value: { color: closestColor } });
}
```

**ဒီ function ရဲ့အဓိပ္ပါယ်ကိုခွဲခြမ်းစိတ်ဖြာပါ:**
- **CO2 levels အတွက် array နှစ်ခု setup လုပ်ပါ** - green = clean, brown = dirty!
- **Actual CO2 value နဲ့အနီးဆုံး match ကို array sorting နဲ့ရှာပါ**
- **Matching color ကို findIndex() method နဲ့ယူပါ**
- **Chrome ရဲ့ background script ကို message ပို့ပါ chosen color နဲ့အတူ**
- **Template literals (backticks) ကိုအသုံးပြုပြီး string formatting ကိုပိုသန့်ရှင်းအောင်လုပ်ပါ**
- **Const declarations နဲ့အရာအားလုံးကိုစနစ်တကျထားပါ**

`chrome.runtime` [API](https://developer.chrome.com/extensions/runtime) က extension ရဲ့ nervous system လိုမျိုးပါ - behind-the-scenes communication နဲ့ tasks တွေကို handle လုပ်ပါတယ်:

> "chrome.runtime API ကို background page ကို retrieve လုပ်ဖို့၊ manifest ရဲ့ details တွေကို return လုပ်ဖို့၊ app သို့မဟုတ် extension lifecycle မှာဖြစ်တဲ့ events တွေကိုနားထောင်ပြီးတုံ့ပြန်ဖို့အသုံးပြုပါ။ URL တွေကို fully-qualified URLs ဖြစ်အောင် convert လုပ်ဖို့လည်း API ကိုအသုံးပြုနိုင်ပါတယ်။"

**Chrome Runtime API ရဲ့အကျိုးကျေးဇူး:**
- **Extension ရဲ့ part တွေကိုအချင်းချင်းပြောစေပါတယ်**
- **Background work ကို handle လုပ်ပြီး user interface ကိုမ freeze ဖြစ်စေပါ**
- **Extension ရဲ့ lifecycle events တွေကို manage လုပ်ပါတယ်**
- **Scripts တွေကြား message passing ကိုအလွန်လွယ်ကူစေပါတယ်**

✅ Edge အတွက် browser extension ကို develop လုပ်နေတဲ့အခါ chrome API ကိုအသုံးပြုနေရတာကို အံ့ဩနိုင်ပါတယ်။ Edge ရဲ့နောက်ဆုံး browser versions တွေက Chromium browser engine ပေါ်မှာ run ဖြစ်တာကြောင့် ဒီ tools တွေကိုအသုံးပြုနိုင်ပါတယ်။

```mermaid
architecture-beta
    group browser(logos:chrome)[Browser]
    
    service popup(logos:html5)[Popup UI] in browser
    service content(logos:javascript)[Content Script] in browser
    service background(database)[Background Script] in browser
    service api(logos:api)[External API] in browser
    
    popup:R -- L:content
    content:R -- L:background
    background:T -- B:api
    content:T -- B:api
    
    junction junctionCenter in browser
    popup:R -- L:junctionCenter
    junctionCenter:R -- L:background
```

> **Pro Tip**: Browser extension ကို profile လုပ်ချင်ရင် extension ကိုထဲက dev tools ကိုဖွင့်ပါ၊ extension ကိုသီးသန့် browser instance အနေနဲ့ run ဖြစ်ပါတယ်။ Extension-specific performance metrics တွေကိုရနိုင်ပါတယ်။

### Default icon color ကို set လုပ်ပါ

Real data ကို fetch လုပ်မတိုင်မီ extension ရဲ့ starting point ကိုပေးပါ။ Broken-looking icon သို့မဟုတ် blank icon ကိုကြည့်ရတာကို မည်သူမျှမကြိုက်ပါဘူး။ Green color ကို default အနေနဲ့စတင်ပေးပြီး extension install လုပ်တဲ့အချိန်မှာ user တွေ extension အလုပ်လုပ်နေတယ်ဆိုတာသိအောင်လုပ်ပါမယ်။

`init()` function မှာ default green icon ကို setup လုပ်ပါ:

```javascript
chrome.runtime.sendMessage({
	action: 'updateIcon',
	value: {
		color: 'green',
	},
});
```

**ဒီ initialization ရဲ့အကျိုးကျေးဇူး:**
- **Neutral
- ✅ Chrome Runtime API သည် extension architecture တွင် ဘယ်လိုအခန်းကဏ္ဍရှိသလဲ?
- ✅ အရောင်တွက်ချက်မှု algorithm သည် data ကို visual feedback သို့ ဘယ်လို mapping လုပ်သလဲ?

**စွမ်းဆောင်ရည်အရေးယူမှုများ**: သင့် extension သည် ယခုအခါ:
- **Message ပေးပို့မှုထိရောက်မှု**: script contexts များအကြား ဆက်သွယ်မှုကို သန့်ရှင်းစွာ ပြုလုပ်ထားသည်
- **Rendering အဆင့်မြှင့်တင်မှု**: OffscreenCanvas သည် UI blocking ကို ကာကွယ်ပေးသည်
- **Real-time အပ်ဒိတ်များ**: Live data အပေါ်မူတည်၍ icon များကို dynamic အနေဖြင့် ပြောင်းလဲပေးသည်
- **Memory စီမံခန့်ခွဲမှု**: အရင်းအမြစ်များကို သေချာစွာ ရှင်းလင်းပြီး စီမံခန့်ခွဲထားသည်

**သင့် extension ကို စမ်းသပ်ရန် အချိန်**:
- **Build** အားလုံးကို `npm run build` ဖြင့် ပြုလုပ်ပါ
- **Reload** သင့် extension ကို browser တွင် ပြန်တင်ပါ (ဤအဆင့်ကို မမေ့ပါနှင့်)
- **Open** သင့် extension ကို ဖွင့်ပြီး icon အရောင်ပြောင်းလဲမှုကို ကြည့်ပါ
- **Check** သက်ဆိုင်ရာ carbon data များကို ကမ္ဘာတစ်ဝှမ်းမှ ရယူပြီး အတုံအလှန်ကို စစ်ဆေးပါ

ယခု သင်သည် အဝတ်လျှော်ရန် အချိန်ကောင်းမကောင်းကို တစ်ချက်ကြည့်ပြီး သိနိုင်ပါပြီ။ သင်သည် browser performance အကြောင်းကို သင်ယူရင်း အသုံးဝင်သော အရာတစ်ခုကို တည်ဆောက်လိုက်ပါပြီ။

## GitHub Copilot Agent Challenge 🚀

Agent mode ကို အသုံးပြု၍ အောက်ပါ challenge ကို ပြီးမြောက်စေပါ:

**ဖော်ပြချက်**: Browser extension ၏ performance monitoring စွမ်းရည်များကို မြှင့်တင်ရန် extension ၏ component များ၏ load time များကို track လုပ်ပြီး ပြသနိုင်သော feature တစ်ခု ထည့်သွင်းပါ။

**Prompt**: CO2 data ကို API မှ fetch လုပ်ခြင်း၊ အရောင်တွက်ချက်ခြင်းနှင့် icon ကို update လုပ်ခြင်းတို့၏ အချိန်ကို တိုင်းတာပြီး browser console တွင် timestamps နှင့် duration metrics များဖြင့် ရလဒ်များကို ပြသနိုင်သော Performance API ကို အသုံးပြုသော `performanceTracker` function တစ်ခု ဖန်တီးပါ။

Agent mode အကြောင်းပိုမိုလေ့လာရန် [ဒီမှာ](https://code.visualstudio.com/blogs/2025/02/24/introducing-copilot-agent-mode) ကြည့်ပါ။

## 🚀 Challenge

စိတ်ဝင်စားဖွယ် detective mission တစ်ခု: Wikipedia, GitHub, Stack Overflow ကဲ့သို့ အနှစ်များစွာ ရှိနေသော open source websites များကို ရွေးပြီး commit history ကို စူးစမ်းပါ။ သူတို့ performance ကို မြှင့်တင်ခဲ့သောနေရာများကို တွေ့နိုင်ပါသလား? မကြာခဏ ထပ်တလဲလဲဖြစ်နေသော ပြဿနာများကို တွေ့နိုင်ပါသလား?

**သင့်စူးစမ်းမှုနည်းလမ်း**:
- **Search** commit messages တွင် "optimize," "performance," "faster" ကဲ့သို့သော စကားလုံးများကို ရှာပါ
- **Look** pattern များကို ရှာဖွေပါ - သူတို့ အချိန်ကြာကြာ ပြန်ပြင်နေသော ပြဿနာများကို တွေ့နိုင်ပါသလား?
- **Identify** website များကို နှေးကွေးစေသော အကြောင်းရင်းများကို ရှာပါ
- **Share** သင်တွေ့ရှိသောအရာများကို မျှဝေပါ - အခြား developer များသည် အမှန်တကယ်ဖြစ်ပျက်သော ဥပမာများမှ သင်ယူနိုင်ပါသည်

## Post-Lecture Quiz

[Post-lecture quiz](https://ff-quizzes.netlify.app/web/quiz/28)

## Review & Self Study

[performance newsletter](https://perf.email) မှာ စာရင်းသွင်းရန် စဉ်းစားပါ

Browser များသည် web performance ကို ဘယ်လိုတိုင်းတာကြောင်းကို သူတို့၏ web tools တွင် performance tabs များကို ကြည့်ရှုခြင်းဖြင့် စူးစမ်းပါ။ အဓိကကွာခြားချက်များကို တွေ့နိုင်ပါသလား?

### ⚡ **သင့်အနီးဆုံး ၅ မိနစ်အတွင်း ပြုလုပ်နိုင်သောအရာများ**
- [ ] Browser Task Manager (Chrome တွင် Shift+Esc) ကို ဖွင့်ပြီး extension resource usage ကို ကြည့်ပါ
- [ ] DevTools Performance tab ကို အသုံးပြု၍ webpage performance ကို record လုပ်ပြီး analysis ပြုလုပ်ပါ
- [ ] Browser ၏ Extensions page ကို ကြည့်ပြီး startup time ကို ထိခိုက်စေသော extensions များကို စစ်ဆေးပါ
- [ ] Extension များကို ယာယီပိတ်ထားပြီး performance ကွာခြားချက်များကို စမ်းသပ်ပါ

### 🎯 **သင့်အနီးဆုံး ၁ နာရီအတွင်း ပြုလုပ်နိုင်သောအရာများ**
- [ ] Post-lesson quiz ကို ပြီးမြောက်စေပြီး performance concepts ကို နားလည်ပါ
- [ ] Browser extension အတွက် background script တစ်ခုကို အကောင်အထည်ဖော်ပါ
- [ ] Browser.alarms ကို အသုံးပြု၍ efficient background tasks များကို သင်ယူပါ
- [ ] Content scripts နှင့် background scripts အကြား message passing ကို လေ့ကျင့်ပါ
- [ ] Extension ၏ resource usage ကို တိုင်းတာပြီး optimization ပြုလုပ်ပါ

### 📅 **သင့်တစ်ပတ်တာ Performance ခရီး**
- [ ] Background functionality ပါဝင်သော high-performance browser extension တစ်ခုကို ပြီးမြောက်စေပါ
- [ ] Service workers နှင့် modern extension architecture ကို ကျွမ်းကျင်ပါ
- [ ] Efficient data synchronization နှင့် caching strategies များကို အကောင်အထည်ဖော်ပါ
- [ ] Extension performance အတွက် advanced debugging techniques များကို သင်ယူပါ
- [ ] Functionality နှင့် resource efficiency နှစ်ခုစလုံးအတွက် extension ကို optimize လုပ်ပါ
- [ ] Extension performance scenarios များအတွက် comprehensive tests များကို ဖန်တီးပါ

### 🌟 **သင့်တစ်လတာ Optimization ကျွမ်းကျင်မှု**
- [ ] Optimal performance ပါဝင်သော enterprise-grade browser extensions များကို တည်ဆောက်ပါ
- [ ] Web Workers, Service Workers နှင့် modern web performance အကြောင်းကို သင်ယူပါ
- [ ] Performance optimization အပေါ် အခြေခံသော open source projects များတွင် ပါဝင်ပါ
- [ ] Browser internals နှင့် advanced debugging techniques များကို ကျွမ်းကျင်ပါ
- [ ] Performance monitoring tools နှင့် best practices guides များကို ဖန်တီးပါ
- [ ] Web applications များကို optimize ပြုလုပ်ပေးသော performance expert တစ်ဦးဖြစ်ပါ

## 🎯 Browser Extension ကျွမ်းကျင်မှု Timeline

```mermaid
timeline
    title Complete Extension Development Progression
    
    section Performance Fundamentals (20 minutes)
        Browser Profiling: DevTools mastery
                         : Timeline analysis
                         : Bottleneck identification
                         : Critical rendering path
        
    section Background Tasks (25 minutes)
        Extension Architecture: Message passing
                              : Background scripts
                              : Runtime API usage
                              : Cross-context communication
        
    section Visual Feedback (30 minutes)
        Dynamic UI: Color calculation algorithms
                  : Canvas API integration
                  : Icon generation
                  : Real-time updates
        
    section Performance Optimization (35 minutes)
        Efficient Code: Async operations
                      : Memory management
                      : Resource cleanup
                      : Performance monitoring
        
    section Production Ready (45 minutes)
        Polish & Testing: Cross-browser compatibility
                        : Error handling
                        : User experience
                        : Performance validation
        
    section Advanced Features (1 week)
        Extension Ecosystem: Chrome Web Store
                           : User feedback
                           : Analytics integration
                           : Update management
        
    section Professional Development (2 weeks)
        Enterprise Extensions: Team collaboration
                             : Code reviews
                             : CI/CD pipelines
                             : Security audits
        
    section Expert Mastery (1 month)
        Platform Expertise: Advanced Chrome APIs
                          : Performance optimization
                          : Architecture patterns
                          : Open source contribution
```

### 🛠️ Extension Development Toolkit အပြည့်အစုံ

ဤ trilogy ကို ပြီးမြောက်ပြီးနောက် သင်သည် ကျွမ်းကျင်ထားသောအရာများ:
- **Browser Architecture**: Extensions များသည် browser systems နှင့် ဘယ်လိုပေါင်းစပ်ထားသည်ကို နက်နက်ရှိုင်းရှိုင်း နားလည်မှု
- **Performance Profiling**: Developer tools များကို အသုံးပြု၍ bottlenecks များကို ရှာဖွေပြီး ပြင်ဆင်နိုင်မှု
- **Async Programming**: Responsive, non-blocking operations အတွက် modern JavaScript patterns
- **API Integration**: Authentication နှင့် error handling ပါဝင်သော external data fetching
- **Visual Design**: Dynamic UI updates နှင့် Canvas-based graphics generation
- **Message Passing**: Extension architectures တွင် inter-script communication
- **User Experience**: Loading states, error handling, နှင့် intuitive interactions
- **Production Skills**: Testing, debugging, နှင့် real-world deployment အတွက် optimization

**အမှန်တကယ်အသုံးဝင်သော Applications**: သင့် extension development ကျွမ်းကျင်မှုများသည် တိုက်ရိုက်အသုံးဝင်သည်:
- **Progressive Web Apps**: Architecture နှင့် performance patterns တူသော application များ
- **Electron Desktop Apps**: Web technologies အသုံးပြုသော cross-platform applications
- **Mobile Hybrid Apps**: Cordova/PhoneGap development အသုံးပြုသော web APIs
- **Enterprise Web Applications**: Dashboard နှင့် productivity tools များ
- **Chrome DevTools Extensions**: Developer tooling နှင့် debugging အဆင့်မြင့်
- **Web API Integration**: External services နှင့် ဆက်သွယ်သော application များ

**Professional Impact**: သင်သည် ယခု:
- **Build** concept မှ deployment အထိ production-ready browser extensions များကို တည်ဆောက်နိုင်သည်
- **Optimize** industry-standard profiling tools များကို အသုံးပြု၍ web application performance ကို မြှင့်တင်နိုင်သည်
- **Architect** proper separation of concerns ပါဝင်သော scalable systems များကို တည်ဆောက်နိုင်သည်
- **Debug** complex async operations နှင့် cross-context communication များကို ပြုလုပ်နိုင်သည်
- **Contribute** open source extension projects နှင့် browser standards များတွင် ပါဝင်နိုင်သည်

**Next Level Opportunities**:
- **Chrome Web Store Developer**: သန်းပေါင်းများစွာသော user များအတွက် extensions များကို ထုတ်ဝေပါ
- **Web Performance Engineer**: Optimization နှင့် user experience အပေါ် အထူးကျွမ်းကျင်မှု
- **Browser Platform Developer**: Browser engine development တွင် ပါဝင်ပါ
- **Extension Framework Creator**: အခြား developer များကို ကူညီပေးသော tools များကို ဖန်တီးပါ
- **Developer Relations**: သင်ကြားမှုနှင့် အကြောင်းအရာဖန်တီးမှုမှတစ်ဆင့် အသိပညာမျှဝေပါ

🌟 **Achievement Unlocked**: သင်သည် professional development practices နှင့် modern web standards များကို ပြသသော complete, functional browser extension တစ်ခုကို တည်ဆောက်ပြီးဖြစ်ပါပြီ!

## Assignment

[Analyze a site for performance](assignment.md)

---

**အကြောင်းကြားချက်**:  
ဤစာရွက်စာတမ်းကို AI ဘာသာပြန်ဝန်ဆောင်မှု [Co-op Translator](https://github.com/Azure/co-op-translator) ကို အသုံးပြု၍ ဘာသာပြန်ထားပါသည်။ ကျွန်ုပ်တို့သည် တိကျမှုအတွက် ကြိုးစားနေသော်လည်း အလိုအလျောက် ဘာသာပြန်ခြင်းတွင် အမှားများ သို့မဟုတ် မမှန်ကန်မှုများ ပါဝင်နိုင်သည်ကို သတိပြုပါ။ မူရင်းဘာသာစကားဖြင့် ရေးသားထားသော စာရွက်စာတမ်းကို အာဏာတရားရှိသော အရင်းအမြစ်အဖြစ် သတ်မှတ်သင့်ပါသည်။ အရေးကြီးသော အချက်အလက်များအတွက် လူ့ဘာသာပြန်ပညာရှင်များကို အသုံးပြုရန် အကြံပြုပါသည်။ ဤဘာသာပြန်ကို အသုံးပြုခြင်းမှ ဖြစ်ပေါ်လာသော အလွဲအမှားများ သို့မဟုတ် အနားယူမှုများအတွက် ကျွန်ုပ်တို့သည် တာဝန်မယူပါ။