<!--
CO_OP_TRANSLATOR_METADATA:
{
  "original_hash": "2b6203a48c48d8234e0948353b47d84e",
  "translation_date": "2025-10-31T01:39:38+00:00",
  "source_file": "5-browser-extension/2-forms-browsers-local-storage/README.md",
  "language_code": "my"
}
-->
# Browser Extension Project Part 2: API ကိုခေါ်ယူခြင်း၊ Local Storage ကိုအသုံးပြုခြင်း

```mermaid
journey
    title Your API Integration & Storage Journey
    section Foundation
      Setup DOM references: 3: Student
      Add event listeners: 4: Student
      Handle form submission: 4: Student
    section Data Management
      Implement local storage: 4: Student
      Build API calls: 5: Student
      Handle async operations: 5: Student
    section User Experience
      Add error handling: 5: Student
      Create loading states: 4: Student
      Polish interactions: 5: Student
```

## မိမိကိုယ်ကိုစစ်ဆေးမေးခွန်း

[Pre-lecture quiz](https://ff-quizzes.netlify.app/web/quiz/25)

## အကျဉ်းချုပ်

သင်စတင်တည်ဆောက်ခဲ့တဲ့ browser extension ကိုသတိရပါသလား။ အခုအချိန်မှာ သင်မှာ form လှပတဲ့ပုံစံတစ်ခုရှိပြီးသားဖြစ်ပေမယ့် အဓိကအားဖြင့် static ဖြစ်နေပါတယ်။ ဒီနေ့မှာတော့ အစစ်အမှန် data တွေကိုချိတ်ဆက်ပြီး memory ရှိအောင်လုပ်ပေးမယ်။

Apollo mission control computer တွေကိုစဉ်းစားကြည့်ပါ - အဲဒီကွန်ပျူတာတွေဟာ အတိအကျသောအချက်အလက်တွေကိုသာပြသတာမဟုတ်ပါဘူး။ spacecraft တွေနဲ့အမြဲဆက်သွယ်ပြီး telemetry data တွေကို update လုပ်ပေးကာ mission parameters အရေးကြီးတွေကိုမှတ်မိထားပါတယ်။ ဒီလို dynamic ဖြစ်ရပ်ကို ဒီနေ့မှာတည်ဆောက်မှာဖြစ်ပါတယ်။ သင့် extension ဟာ အင်တာနက်ကိုချိတ်ဆက်ပြီး အစစ်အမှန် environmental data တွေကိုယူပြီး သင့်ရဲ့ settings တွေကို နောက်တစ်ခါအတွက်မှတ်မိထားနိုင်ပါလိမ့်မယ်။

API integration ဟာရှုပ်ထွေးတဲ့အရာလိုထင်ရပေမယ့် အခြေခံအားဖြင့် သင့် code ကို အခြားသော services တွေနဲ့ဆက်သွယ်ပုံကို သင်ပေးရုံပါပဲ။ သင် weather data, social media feeds, သို့မဟုတ် carbon footprint အချက်အလက်တွေကိုယူချင်တယ်ဆိုရင် ဒီ digital connections တွေကိုတည်ဆောက်ပုံကိုသင်ယူရမှာဖြစ်ပါတယ်။ Browser တွေက အချက်အလက်တွေကိုဘယ်လိုမှတ်မိထားနိုင်တယ်ဆိုတာကိုလည်းလေ့လာနိုင်ပါမယ် - library တွေက book catalog တွေကိုအသုံးပြုပြီးစာအုပ်တွေဘယ်မှာရှိတယ်ဆိုတာမှတ်မိထားတဲ့နည်းလမ်းနဲ့တူပါတယ်။

ဒီသင်ခန်းစာအဆုံးမှာ သင့်မှာ အစစ်အမှန် data တွေကိုယူနိုင်တဲ့ browser extension တစ်ခု၊ user preferences တွေကိုသိမ်းဆည်းထားနိုင်တဲ့ extension တစ်ခု၊ user တွေအတွက် smooth ဖြစ်တဲ့အတွေ့အကြုံကိုပေးနိုင်တဲ့ extension တစ်ခုရှိပါလိမ့်မယ်။ စတင်လိုက်ရအောင်!

```mermaid
mindmap
  root((Dynamic Extensions))
    DOM Manipulation
      Element Selection
      Event Handling
      State Management
      UI Updates
    Local Storage
      Data Persistence
      Key-Value Pairs
      Session Management
      User Preferences
    API Integration
      HTTP Requests
      Authentication
      Data Parsing
      Error Handling
    Async Programming
      Promises
      Async/Await
      Error Catching
      Non-blocking Code
    User Experience
      Loading States
      Error Messages
      Smooth Transitions
      Data Validation
```

✅ သင့် code ကိုဘယ်နေရာမှာထည့်ရမယ်ဆိုတာကိုသိရန် ဖိုင်တွေထဲမှာနံပါတ်အမှတ်အတိုင်းလိုက်ပါ

## Extension ထဲမှာ manipulate လုပ်နိုင်ဖို့ elements တွေကို set up လုပ်ပါ

JavaScript က interface ကို manipulate လုပ်နိုင်ဖို့အတွက် HTML elements တွေကို reference လုပ်ဖို့လိုပါတယ်။ Galileo က Jupiter ရဲ့လမင်းတွေကိုလေ့လာနိုင်ဖို့ Jupiter ကိုရှာပြီး focus လုပ်ရသလိုပဲ telescope ကို particular stars တွေကိုညွှန်ဖို့လိုပါတယ်။

သင့်ရဲ့ `index.js` ဖိုင်ထဲမှာ form element အရေးကြီးတွေကို capture လုပ်ဖို့ `const` variables တွေကိုဖန်တီးပါမယ်။ ဒါဟာ သိပ္ပံပညာရှင်တွေက သူတို့ရဲ့ပစ္စည်းတွေကို label လုပ်တဲ့နည်းနဲ့တူပါတယ် - laboratory တစ်ခုလုံးကိုရှာဖွေရန်မလိုဘဲ သူတို့လိုအပ်တဲ့အရာကိုတိုက်ရိုက်ရနိုင်ပါတယ်။

```mermaid
flowchart LR
    A[JavaScript Code] --> B[document.querySelector]
    B --> C[CSS Selectors]
    C --> D[HTML Elements]
    
    D --> E[".form-data"]
    D --> F[".region-name"]
    D --> G[".api-key"]
    D --> H[".loading"]
    D --> I[".errors"]
    D --> J[".result-container"]
    
    E --> K[Form Element]
    F --> L[Input Field]
    G --> M[Input Field]
    H --> N[UI Element]
    I --> O[UI Element]
    J --> P[UI Element]
    
    style A fill:#e1f5fe
    style D fill:#e8f5e8
    style K fill:#fff3e0
    style L fill:#fff3e0
    style M fill:#fff3e0
```

```javascript
// form fields
const form = document.querySelector('.form-data');
const region = document.querySelector('.region-name');
const apiKey = document.querySelector('.api-key');

// results
const errors = document.querySelector('.errors');
const loading = document.querySelector('.loading');
const results = document.querySelector('.result-container');
const usage = document.querySelector('.carbon-usage');
const fossilfuel = document.querySelector('.fossil-fuel');
const myregion = document.querySelector('.my-region');
const clearBtn = document.querySelector('.clear-btn');
```

**ဒီ code ကဘာလုပ်သလဲဆိုရင်:**
- **Capture** လုပ်တယ် form elements တွေကို `document.querySelector()` နဲ့ CSS class selectors တွေကိုအသုံးပြုပြီး
- **Reference** တွေဖန်တီးတယ် region name နဲ့ API key input fields တွေအတွက်
- **Connection** တွေတည်ဆောက်တယ် carbon usage data ရဲ့ result display elements တွေအတွက်
- **Access** ကို set up လုပ်တယ် UI elements တွေအတွက် loading indicators နဲ့ error messages
- **Store** လုပ်တယ် element reference တစ်ခုချင်းစီကို `const` variable ထဲမှာ code တစ်ခုလုံးမှာ reuse လုပ်နိုင်ဖို့

## Event listeners တွေထည့်ပါ

အခုတော့ သင့် extension ကို user action တွေကိုတုံ့ပြန်နိုင်အောင်လုပ်ပါမယ်။ Event listeners တွေဟာ user interaction တွေကိုကြည့်ရှုဖို့သင့် code ရဲ့နည်းလမ်းဖြစ်ပါတယ်။ အဲဒါဟာ telephone exchanges ရဲ့ operator တွေလိုပဲ - သူတို့ဟာ incoming calls တွေကိုနားထောင်ပြီး connection လိုချင်တဲ့အခါ circuit တွေကိုချိတ်ဆက်ပေးပါတယ်။

```mermaid
sequenceDiagram
    participant User
    participant Form
    participant JavaScript
    participant API
    participant Storage
    
    User->>Form: Fills out region/API key
    User->>Form: Clicks submit
    Form->>JavaScript: Triggers submit event
    JavaScript->>JavaScript: handleSubmit(e)
    JavaScript->>Storage: Save user preferences
    JavaScript->>API: Fetch carbon data
    API->>JavaScript: Returns data
    JavaScript->>Form: Update UI with results
    
    User->>Form: Clicks clear button
    Form->>JavaScript: Triggers click event
    JavaScript->>Storage: Clear saved data
    JavaScript->>Form: Reset to initial state
```

```javascript
form.addEventListener('submit', (e) => handleSubmit(e));
clearBtn.addEventListener('click', (e) => reset(e));
init();
```

**ဒီ concept တွေကိုနားလည်ပါ:**
- **Attach** လုပ်တယ် submit listener ကို form မှာ user တွေ Enter နှိပ်တဲ့အခါ သို့မဟုတ် submit ကိုနှိပ်တဲ့အခါ trigger ဖြစ်အောင်
- **Connect** လုပ်တယ် clear button ကို click listener နဲ့ form ကို reset လုပ်ဖို့
- **Pass** လုပ်တယ် event object `(e)` ကို handler functions တွေကို ထည့်ပေးဖို့
- **Call** လုပ်တယ် `init()` function ကို ချက်ချင်း extension ရဲ့ initial state ကို set up လုပ်ဖို့

✅ ဒီမှာ shorthand arrow function syntax ကိုအသုံးပြုထားတာကိုသတိထားပါ။ ဒီ modern JavaScript နည်းလမ်းဟာ traditional function expressions တွေထက် သန့်ရှင်းပြီး သေချာပါတယ်၊ ဒါပေမယ့် နှစ်ခုစလုံးအလုပ်လုပ်နိုင်ပါတယ်။

### 🔄 **ပညာရေးဆိုင်ရာ Check-in**
**Event Handling နားလည်မှု**: Initialization ကိုစတင်မတိုင်မီ သင်နားလည်နိုင်ဖို့သေချာပါစေ:
- ✅ `addEventListener` က user action တွေကို JavaScript functions တွေနဲ့ဘယ်လိုချိတ်ဆက်ပေးတယ်ဆိုတာရှင်းပြနိုင်ပါစေ
- ✅ event object `(e)` ကို handler functions တွေကိုဘယ်လို pass လုပ်တယ်ဆိုတာနားလည်နိုင်ပါစေ
- ✅ `submit` နဲ့ `click` events တွေကြားကကွာခြားချက်ကိုသိနိုင်ပါစေ
- ✅ `init()` function ဘယ်အချိန်မှာ run လုပ်တယ်၊ ဘာကြောင့် run လုပ်ရတယ်ဆိုတာဖော်ပြနိုင်ပါစေ

**Quick Self-Test**: form submission မှာ `e.preventDefault()` ကိုမထည့်မိရင် ဘာဖြစ်မလဲ?
*အဖြေ: Page ဟာ reload ဖြစ်ပြီး JavaScript state အားလုံးကိုဆုံးရှုံးပြီး user experience ကိုနှောင့်ယှက်မည်*

## Initialization နဲ့ reset functions တွေကိုတည်ဆောက်ပါ

အခုတော့ သင့် extension အတွက် initialization logic ကိုဖန်တီးပါမယ်။ `init()` function ဟာ သင်္ဘောရဲ့ navigation system လိုပါပဲ - အခြေအနေကိုစစ်ဆေးပြီး interface ကိုလိုအပ်သလိုပြင်ဆင်ပေးပါတယ်။ သင့် extension ကိုအရင်တစ်ခါအသုံးပြုထားတဲ့သူလား၊ ပထမဆုံးအသုံးပြုသူလားဆိုတာကိုစစ်ဆေးပြီး သူတို့ရဲ့ settings တွေကို load လုပ်ပေးပါတယ်။

`reset()` function ဟာ user တွေကိုအသစ်စတင်နိုင်ဖို့ပေးစွမ်းပါတယ် - သိပ္ပံပညာရှင်တွေဟာ data သန့်ရှင်းစေရန် experiment တွေကြားမှာ instruments တွေကို reset လုပ်တဲ့နည်းနဲ့တူပါတယ်။

```javascript
function init() {
	// Check if user has previously saved API credentials
	const storedApiKey = localStorage.getItem('apiKey');
	const storedRegion = localStorage.getItem('regionName');

	// Set extension icon to generic green (placeholder for future lesson)
	// TODO: Implement icon update in next lesson

	if (storedApiKey === null || storedRegion === null) {
		// First-time user: show the setup form
		form.style.display = 'block';
		results.style.display = 'none';
		loading.style.display = 'none';
		clearBtn.style.display = 'none';
		errors.textContent = '';
	} else {
		// Returning user: load their saved data automatically
		displayCarbonUsage(storedApiKey, storedRegion);
		results.style.display = 'none';
		form.style.display = 'none';
		clearBtn.style.display = 'block';
	}
}

function reset(e) {
	e.preventDefault();
	// Clear stored region to allow user to choose a new location
	localStorage.removeItem('regionName');
	// Restart the initialization process
	init();
}
```

**ဒီမှာဖြစ်ပျက်တာတွေကိုခွဲခြမ်းရှင်းလင်းပါ:**
- **Retrieve** လုပ်တယ် browser ရဲ့ local storage ထဲက stored API key နဲ့ region ကို
- **Check** လုပ်တယ် ပထမဆုံးအသုံးပြုသူလား (stored credentials မရှိ) သို့မဟုတ် ပြန်လာတဲ့ user လား
- **Show** လုပ်တယ် setup form ကို အသစ် user တွေအတွက်၊ အခြား interface elements တွေကို hide လုပ်တယ်
- **Load** လုပ်တယ် stored data ကို auto အလိုအလျောက် ပြန်လာတဲ့ user တွေအတွက်၊ reset option ကိုပြသတယ်
- **Manage** လုပ်တယ် available data အပေါ်မူတည်ပြီး user interface state ကို

**Local Storage အကြောင်းအရာများ:**
- **Persist** လုပ်တယ် browser sessions တွေကြားမှာ data တွေကို (session storage နဲ့မတူ)
- **Store** လုပ်တယ် key-value pairs အနေနဲ့ `getItem()` နဲ့ `setItem()` ကိုအသုံးပြုပြီး
- **Return** လုပ်တယ် `null` ကို data မရှိတဲ့ key အတွက်
- **Provide** လုပ်တယ် user preferences နဲ့ settings တွေကိုမှတ်မိထားနိုင်ဖို့နည်းလမ်းတစ်ခု

> 💡 **Browser Storage ကိုနားလည်ခြင်း**: [LocalStorage](https://developer.mozilla.org/docs/Web/API/Window/localStorage) ဟာ သင့် extension ကို memory ရှိအောင်လုပ်ပေးပါတယ်။ Alexandria Library ဟာ scrolls တွေကိုသိမ်းဆည်းထားတဲ့နည်းနဲ့တူပါတယ် - အချက်အလက်တွေဟာ scholar တွေထွက်သွားပြီးပြန်လာတဲ့အခါမှာလည်းရရှိနိုင်ပါတယ်။
>
> **အဓိကလက္ခဏာများ:**
> - **Persist** လုပ်တယ် browser ကိုပိတ်ပြီးနောက် data တွေကို
> - **Survive** လုပ်တယ် computer restart နဲ့ browser crash တွေမှာ
> - **Provide** လုပ်တယ် user preferences အတွက် storage space အများကြီး
> - **Instant access** ပေးတယ် network delay မရှိဘဲ

> **အရေးကြီးသောမှတ်ချက်**: သင့် browser extension ဟာ regular web pages တွေနဲ့မတူတဲ့ local storage ကိုသီးသန့်ပိုင်ဆိုင်ထားပါတယ်။ ဒါဟာ security ကိုပေးစွမ်းပြီး အခြား websites တွေနဲ့ conflict ဖြစ်တာကိုကာကွယ်ပေးပါတယ်။

Browser Developer Tools (F12) ကိုဖွင့်ပြီး **Application** tab ကိုသွားကာ **Local Storage** section ကို expand လုပ်ပြီး stored data ကိုကြည့်နိုင်ပါတယ်။

```mermaid
stateDiagram-v2
    [*] --> CheckStorage: Extension starts
    CheckStorage --> FirstTime: No stored data
    CheckStorage --> Returning: Data found
    
    FirstTime --> ShowForm: Display setup form
    ShowForm --> UserInput: User enters data
    UserInput --> SaveData: Store in localStorage
    SaveData --> FetchAPI: Get carbon data
    
    Returning --> LoadData: Read from localStorage
    LoadData --> FetchAPI: Get carbon data
    
    FetchAPI --> ShowResults: Display data
    ShowResults --> UserAction: User interacts
    
    UserAction --> Reset: Clear button clicked
    UserAction --> ShowResults: View data
    
    Reset --> ClearStorage: Remove saved data
    ClearStorage --> FirstTime: Back to setup
```

![Local storage pane](../../../../translated_images/localstorage.472f8147b6a3f8d141d9551c95a2da610ac9a3c6a73d4a1c224081c98bae09d9.my.png)

> ⚠️ **Security Consideration**: Production applications တွေမှာ LocalStorage ထဲမှာ API keys တွေကိုသိမ်းဆည်းထားတာဟာ security risk တွေရှိပါတယ်။ JavaScript ကဒီ data ကို access လုပ်နိုင်တဲ့အတွက်ပါ။ သင်ယူမှုအတွက်တော့ ဒီနည်းလမ်းကအဆင်ပြေပါတယ်၊ ဒါပေမယ့် အစစ်အမှန် application တွေမှာ sensitive credentials တွေအတွက် secure server-side storage ကိုအသုံးပြုသင့်ပါတယ်။

## Form submission ကို handle လုပ်ပါ

အခုတော့ form ကို submit လုပ်တဲ့အခါ ဘာဖြစ်မယ်ဆိုတာ handle လုပ်ပါမယ်။ Default အနေဖြင့် browser တွေဟာ form တွေကို submit လုပ်တဲ့အခါ page ကို reload လုပ်ပေမယ့် ဒီအပြုအမူကို intercept လုပ်ပြီး smooth ဖြစ်တဲ့အတွေ့အကြုံကိုဖန်တီးပေးပါမယ်။

ဒီနည်းလမ်းဟာ mission control က spacecraft တွေနဲ့ဆက်သွယ်ပုံနဲ့တူပါတယ် - transmission တစ်ခုစီအတွက် system အားလုံးကို reset လုပ်တာမဟုတ်ဘဲ continuous operation ကိုထိန်းသိမ်းပြီး အချက်အလက်အသစ်တွေကို process လုပ်ပါတယ်။

Form submission event ကို capture လုပ်ပြီး user input ကို extract လုပ်တဲ့ function တစ်ခုကိုဖန်တီးပါ:

```javascript
function handleSubmit(e) {
	e.preventDefault();
	setUpUser(apiKey.value, region.value);
}
```

**အထက်မှာ:**
- **Prevent** လုပ်တယ် default form submission behavior ကို page refresh ဖြစ်တာကိုတားဆီးဖို့
- **Extract** လုပ်တယ် user input values တွေကို API key နဲ့ region fields ထဲကနေ
- **Pass** လုပ်တယ် form data ကို `setUpUser()` function ကို process လုပ်ဖို့
- **Maintain** လုပ်တယ် single-page application behavior ကို page reload မဖြစ်အောင်

✅ သင့် HTML form fields တွေမှာ `required` attribute ပါဝင်ပြီးသားဖြစ်တဲ့အတွက် ဒီ function run မလုပ်ခင်မှာ user တွေ API key နဲ့ region ကို provide လုပ်ထားဖို့ browser က auto validate လုပ်ပေးပါလိမ့်မယ်။

## User preferences တွေကို set up လုပ်ပါ

`setUpUser` function ဟာ user ရဲ့ credentials တွေကိုသိမ်းဆည်းပြီး ပထမဆုံး API call ကိုစတင်ဖို့တာဝန်ယူပါတယ်။ ဒီဟာက setup ကနေ result တွေကိုပြသတဲ့အဆင့်ကို smooth transition ဖြစ်အောင်လုပ်ပေးပါတယ်။

```javascript
function setUpUser(apiKey, regionName) {
	// Save user credentials for future sessions
	localStorage.setItem('apiKey', apiKey);
	localStorage.setItem('regionName', regionName);
	
	// Update UI to show loading state
	loading.style.display = 'block';
	errors.textContent = '';
	clearBtn.style.display = 'block';
	
	// Fetch carbon usage data with user's credentials
	displayCarbonUsage(apiKey, regionName);
}
```

**အဆင့်ဆင့်ဖြင့်ဖြစ်ပျက်တာတွေ:**
- **Save** လုပ်တယ် API key နဲ့ region name ကို local storage ထဲမှာ နောက်တစ်ခါအတွက်သိမ်းဆည်းဖို့
- **Show** လုပ်တယ် loading indicator ကို user တွေ data ကို fetch လုပ်နေတယ်ဆိုတာသိအောင်
- **Clear** လုပ်တယ် display ထဲက previous error messages တွေကို
- **Reveal** လုပ်တယ် clear button ကို user တွေ settings တွေကို reset လုပ်နိုင်ဖို့
- **Initiate** လုပ်တယ် API call ကိုအစစ်အမှန် carbon usage data ကို fetch လုပ်ဖို့

ဒီ function ဟာ data persistence နဲ့ user interface update တွေကို coordinated action တစ်ခုအနေနဲ့ manage လုပ်ပေးပြီး seamless user experience ကိုဖန်တီးပေးပါတယ်။

## Carbon usage data ကိုပြသပါ

အခုတော့ APIs တွေကနေ data တွေကိုချိတ်ဆက်ပြီး သင့် extension ကို internet ကနေ real-time information တွေကို access လုပ်နိုင်တဲ့အဆင့်တက်အောင်လုပ်ပါမယ်။

**APIs ကိုနားလည်ခြင်း**

[APIs](https://www.webopedia.com/TERM/A/API.html) တွေဟာ application တွေကြားမှာ data တွေကိုဆက်သွယ်ပေးတဲ့နည်းလမ်းဖြစ်ပါတယ်။ ၁၉ ရာစုမှာ telegraph system ကမြို့ကြီးတွေကိုချိတ်ဆက်ပေးတဲ့နည်းလမ်းနဲ့တူပါတယ် - operators တွေဟာ request တွေကိုပို့ပြီး requested information နဲ့ response တွေကိုရရှိပါတယ်။ သင် social media ကိုစစ်ဆေးတဲ့အခါ၊ voice assistant ကိုမေးခွန်းမေးတဲ့အခါ၊ သို့မဟုတ် delivery app ကိုအသုံးပြုတဲ့အခါမှာ APIs တွေဟာ data exchange တွေကို facilitation လုပ်ပေးနေပါတယ်။

```mermaid
flowchart TD
    A[Your Extension] --> B[HTTP Request]
    B --> C[CO2 Signal API]
    C --> D{Valid Request?}
    D -->|Yes| E[Query Database]
    D -->|No| F[Return Error]
    E --> G[Carbon Data]
    G --> H[JSON Response]
    H --> I[Your Extension]
    F --> I
    I --> J[Update UI]
    
    subgraph "API Request"
        K[Headers: auth-token]
        L[Parameters: countryCode]
        M[Method: GET]
    end
    
    subgraph "API Response"
        N[Carbon Intensity]
        O[Fossil Fuel %]
        P[Timestamp]
    end
    
    style C fill:#e8f5e8
    style G fill:#fff3e0
    style I fill:#e1f5fe
```

**REST APIs အကြောင်းအရာများ:**
- **REST** ဟာ 'Representational State Transfer' ကိုဆိုလိုပါတယ်
- **Standard HTTP methods** (GET, POST, PUT, DELETE) ကို data တွေနဲ့ interaction လုပ်ဖို့အသုံးပြုပါတယ်
- **Data** ကို JSON format အတိုင်း return လုပ်ပါတယ်
- **Consistent** URL-based endpoints တွေကို request အမျိုးမျိုးအတွက်ပေးပါတယ်

✅ [CO2 Signal API](https://www.co2signal.com/) ဟာ electrical grids တွေက real-time carbon intensity data တွေကိုပေးပါတယ်။ ဒါဟာ electricity usage ရဲ့ environmental impact ကို user တွေသိနိုင်အောင်ကူညီပေးပါတယ်!

> 💡 **Asynchronous JavaScript ကိုနားလည်ခြင်း**: [`async` keyword](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/async_function) ဟာ သင့် code ကို operations အများကြီးကိုတစ်ပြိုင်နက်လုပ်နိုင်အောင်လုပ်ပေးပါတယ်။ Server က data ကို request လုပ်တဲ့အခါမှာ extension အားလုံးကိုရပ်တန့်စေချင်တာမဟုတ်ပါဘူး - အဲဒါဟာ air traffic control က plane တစ်စင်းကိုတုံ့ပြန်ဖို့အတွက် operation အားလုံးကိုရပ်တန့်ထားတာနဲ့တူပါတယ်။
>
> **အဓိကအကျိုးကျေးဇူးများ:**
> - **Maintain** လုပ်တယ် extension responsiveness ကို data load ဖြစ်နေတဲ့အချိန်မှာ
> - **Allow** လုပ်တယ် network requests တွေဖြစ်နေတဲ့အချိန်မှာ အခြား code တွေကို run လုပ်နိုင်ဖို့
> - **Improve** လုပ်တယ် traditional callback patterns တွေနဲ့မတူ code readability ကို
> - **Enable** လုပ်တယ် network issues တွေအတွက် error handling ကို graceful ဖြစ်အောင်

ဒီမှာ `async` အကြောင်း video တစ်ခုရှိပါတယ်:

[![Async and Await for managing promises](https://img.youtube.com/vi/YwmlRkrxvkk/0.jpg)](https://youtube.com/watch?v=YwmlRkrxvkk "Async and Await for managing promises")

> 🎥 အထက်ကပုံကိုနှိပ်ပြီး async/await အကြောင်း video ကိုကြည့်ပါ။

### 🔄 **ပညာရေးဆိုင်ရာ Check-in**
**Async Programming နားလည်မှု**: API function ကိုစတင်မတိုင်မီ သင်နားလည်နိုင်ဖို့သေချာပါစေ:
- ✅ ဘာကြောင့် `async/await` ကို extension freeze ဖြစ်တာမဖြစ်အောင်အသုံးပြုရတယ်ဆိုတာ
- ✅ `try/catch
**ဖော်ပြချက်:** Browser extension ကို error handling အဆင့်မြှင့်တင်မှုများနှင့် user experience အင်္ဂါရပ်များထည့်သွင်းခြင်းဖြင့် တိုးတက်အောင်လုပ်ဆောင်ပါ။ ဒီ challenge က API, local storage, နဲ့ DOM ကို modern JavaScript patterns အသုံးပြုပြီး လေ့ကျင့်ရန် အထောက်အကူဖြစ်စေပါမည်။

**အလုပ်ပေးစာ:** displayCarbonUsage function ကို အဆင့်မြှင့်တင်ပြီး အောက်ပါအင်္ဂါရပ်များပါဝင်စေရန် ဖန်တီးပါ။ ၁) API call မအောင်မြင်ပါက exponential backoff ဖြင့် retry mechanism ထည့်သွင်းပါ။ ၂) API call မလုပ်မီ region code အတွက် input validation ပြုလုပ်ပါ။ ၃) loading animation နှင့် progress indicators ထည့်ပါ။ ၄) API response များကို localStorage တွင် ၃၀ မိနစ်အထိ cache လုပ်ပါ။ ၅) အရင် API call များမှ historical data ကို ပြသနိုင်သော feature ထည့်ပါ။ function parameters နှင့် return types အားလုံးကို TypeScript-style JSDoc comments ဖြင့် မှတ်တမ်းတင်ပါ။

[agent mode](https://code.visualstudio.com/blogs/2025/02/24/introducing-copilot-agent-mode) အကြောင်းပိုမိုလေ့လာရန် ဒီမှာကြည့်ပါ။

## 🚀 Challenge

API များကို အသုံးပြုခြင်းအပေါ် သင်၏နားလည်မှုကို တိုးတက်စေရန် web development အတွက် browser-based APIs များကို စူးစမ်းပါ။ အောက်ပါ browser APIs များထဲမှ တစ်ခုကို ရွေးပြီး အသေးစား demonstration တစ်ခု ဖန်တီးပါ။

- [Geolocation API](https://developer.mozilla.org/docs/Web/API/Geolocation_API) - အသုံးပြုသူ၏ လက်ရှိတည်နေရာကို ရယူပါ
- [Notification API](https://developer.mozilla.org/docs/Web/API/Notifications_API) - Desktop notifications ပေးပို့ပါ
- [HTML Drag and Drop API](https://developer.mozilla.org/docs/Web/API/HTML_Drag_and_Drop_API) - အပြန်အလှန် drag interface များ ဖန်တီးပါ
- [Web Storage API](https://developer.mozilla.org/docs/Web/API/Web_Storage_API) - Advanced local storage နည်းလမ်းများ
- [Fetch API](https://developer.mozilla.org/docs/Web/API/Fetch_API) - XMLHttpRequest အတွက် modern alternative

**သုတေသနမေးခွန်းများစဉ်းစားရန်:**
- ဒီ API က အမှန်တကယ် ဘယ်လိုပြဿနာတွေကို ဖြေရှင်းပေးနိုင်သလဲ?
- API က error နဲ့ edge cases တွေကို ဘယ်လိုကိုင်တွယ်သလဲ?
- ဒီ API ကို အသုံးပြုတဲ့အခါ ဘာ security အခြေအနေတွေ ရှိနေလဲ?
- ဒီ API ကို browser များအနက် ဘယ်လောက်ထိ အကျယ်အပြန့် အသုံးပြုနိုင်သလဲ?

သုတေသနပြီးနောက် API တစ်ခုကို developer-friendly နဲ့ ယုံကြည်စိတ်ချရစေတဲ့ အချက်တွေကို သတ်မှတ်ပါ။

## Post-Lecture Quiz

[Post-lecture quiz](https://ff-quizzes.netlify.app/web/quiz/26)

## Review & Self Study

ဒီသင်ခန်းစာမှာ LocalStorage နဲ့ APIs အကြောင်းကို သင်လေ့လာခဲ့ပြီး professional web developer အတွက် အလွန်အသုံးဝင်ပါတယ်။ ဒီအရာနှစ်ခု ဘယ်လိုပေါင်းစပ်ပြီး အလုပ်လုပ်နိုင်မလဲ စဉ်းစားကြည့်ပါ။ API ကို အသုံးပြုမယ့် website တစ်ခုကို ဘယ်လို architect လုပ်မလဲ စဉ်းစားပါ။

### ⚡ **နောက် ၅ မိနစ်အတွင်း သင်လုပ်နိုင်သောအရာများ**
- [ ] DevTools Application tab ကို ဖွင့်ပြီး website တစ်ခုမှာ localStorage ကို စူးစမ်းပါ
- [ ] ရိုးရှင်းတဲ့ HTML form တစ်ခု ဖန်တီးပြီး browser မှာ form validation ကို စမ်းသပ်ပါ
- [ ] browser console မှာ localStorage ကို အသုံးပြုပြီး data ကို သိမ်းဆည်းခြင်းနှင့် ပြန်ယူခြင်းကို စမ်းသပ်ပါ
- [ ] Network tab ကို အသုံးပြုပြီး form data submit ဖြစ်ပုံကို စစ်ဆေးပါ

### 🎯 **ဒီတစ်နာရီအတွင်း သင်ရနိုင်သောအရာများ**
- [ ] post-lesson quiz ကို ပြီးမြောက်စေပြီး form handling concepts ကို နားလည်ပါ
- [ ] user preferences ကို save လုပ်နိုင်တဲ့ browser extension form တစ်ခု ဖန်တီးပါ
- [ ] helpful error messages ဖြင့် client-side form validation ကို အကောင်အထည်ဖော်ပါ
- [ ] extension data persistence အတွက် chrome.storage API ကို အသုံးပြုပါ
- [ ] saved user settings အပေါ် အတုပြု user interface တစ်ခု ဖန်တီးပါ

### 📅 **သင်၏ တစ်ပတ်တာ Extension ဖန်တီးခြင်း**
- [ ] form functionality ပါဝင်တဲ့ full-featured browser extension တစ်ခု ပြီးမြောက်စေပါ
- [ ] storage options များကို ကျွမ်းကျင်ပါ: local, sync, နဲ့ session storage
- [ ] autocomplete နဲ့ validation ကဲ့သို့ advanced form features များကို ထည့်သွင်းပါ
- [ ] user data အတွက် import/export functionality ထည့်ပါ
- [ ] extension ကို browser များအနက် စမ်းသပ်ပါ
- [ ] extension ရဲ့ user experience နဲ့ error handling ကို ပြုပြင်ပါ

### 🌟 **သင်၏ တစ်လတာ Web API ကျွမ်းကျင်မှု**
- [ ] browser storage APIs များကို အသုံးပြုပြီး ရှုပ်ထွေးတဲ့ application များ ဖန်တီးပါ
- [ ] offline-first development patterns အကြောင်းကို လေ့လာပါ
- [ ] data persistence ပါဝင်တဲ့ open source project များတွင် ပါဝင်ပါ
- [ ] privacy-focused development နဲ့ GDPR compliance ကို ကျွမ်းကျင်ပါ
- [ ] form handling နဲ့ data management အတွက် reusable libraries များ ဖန်တီးပါ
- [ ] web APIs နဲ့ extension development အကြောင်းကို knowledge မျှဝေပါ

## 🎯 Extension Development ကျွမ်းကျင်မှု အချိန်ဇယား

```mermaid
timeline
    title API Integration & Storage Learning Progression
    
    section DOM Fundamentals (15 minutes)
        Element References: querySelector mastery
                          : Event listener setup
                          : State management basics
        
    section Local Storage (20 minutes)
        Data Persistence: Key-value storage
                        : Session management
                        : User preference handling
                        : Storage inspection tools
        
    section Form Handling (25 minutes)
        User Input: Form validation
                  : Event prevention
                  : Data extraction
                  : UI state transitions
        
    section API Integration (35 minutes)
        External Communication: HTTP requests
                              : Authentication patterns
                              : JSON data parsing
                              : Response handling
        
    section Async Programming (40 minutes)
        Modern JavaScript: Promise handling
                         : Async/await patterns
                         : Error management
                         : Non-blocking operations
        
    section Error Handling (30 minutes)
        Robust Applications: Try/catch blocks
                           : User-friendly messages
                           : Graceful degradation
                           : Debugging techniques
        
    section Advanced Patterns (1 week)
        Professional Development: Caching strategies
                                : Rate limiting
                                : Retry mechanisms
                                : Performance optimization
        
    section Production Skills (1 month)
        Enterprise Features: Security best practices
                           : API versioning
                           : Monitoring & logging
                           : Scalable architecture
```

### 🛠️ Full-Stack Development Toolkit အကျဉ်းချုပ်

ဒီသင်ခန်းစာကို ပြီးမြောက်ပြီးနောက် သင်မှာ:
- **DOM ကျွမ်းကျင်မှု**: element targeting နဲ့ manipulation ကို တိကျစွာလုပ်နိုင်ခြင်း
- **Storage ကျွမ်းကျင်မှု**: localStorage ဖြင့် data ကို အမြဲတမ်း စီမံနိုင်ခြင်း
- **API ပေါင်းစည်းမှု**: အချိန်နှင့်တပြေးညီ data fetching နဲ့ authentication
- **Async Programming**: modern JavaScript ဖြင့် non-blocking operations
- **Error Handling**: အဆင်ပြေစွာ error ကို ကိုင်တွယ်နိုင်သော application များ
- **User Experience**: loading states, validation, နဲ့ smooth interactions
- **Modern Patterns**: fetch API, async/await, နဲ့ ES6+ features

**Professional Skills ရရှိမှု**: သင်သည် အောက်ပါအရာများတွင် အသုံးပြုသော patterns များကို အကောင်အထည်ဖော်ထားပါသည်:
- **Web Applications**: external data sources ပါဝင်သော single-page apps
- **Mobile Development**: offline capabilities ပါဝင်သော API-driven apps
- **Desktop Software**: persistent storage ပါဝင်သော Electron apps
- **Enterprise Systems**: authentication, caching, နဲ့ error handling
- **Modern Frameworks**: React/Vue/Angular data management patterns

**Next Level**: caching strategies, real-time WebSocket connections, ဒါမှမဟုတ် ရှုပ်ထွေးသော state management ကဲ့သို့သော အဆင့်မြင့်အကြောင်းအရာများကို စူးစမ်းရန် သင်အဆင်သင့်ဖြစ်နေပါပြီ!

## Assignment

[Adopt an API](assignment.md)

---

**အကြောင်းကြားချက်**:  
ဤစာရွက်စာတမ်းကို AI ဘာသာပြန်ဝန်ဆောင်မှု [Co-op Translator](https://github.com/Azure/co-op-translator) ကို အသုံးပြု၍ ဘာသာပြန်ထားပါသည်။ ကျွန်ုပ်တို့သည် တိကျမှုအတွက် ကြိုးစားနေသော်လည်း အလိုအလျောက် ဘာသာပြန်မှုများတွင် အမှားများ သို့မဟုတ် မမှန်ကန်မှုများ ပါဝင်နိုင်သည်ကို သတိပြုပါ။ မူရင်းဘာသာစကားဖြင့် ရေးသားထားသော စာရွက်စာတမ်းကို အာဏာတရ အရင်းအမြစ်အဖြစ် သတ်မှတ်သင့်ပါသည်။ အရေးကြီးသော အချက်အလက်များအတွက် လူက ဘာသာပြန်မှုကို အကြံပြုပါသည်။ ဤဘာသာပြန်မှုကို အသုံးပြုခြင်းမှ ဖြစ်ပေါ်လာသော အလွဲအမှားများ သို့မဟုတ် အနားယူမှုများအတွက် ကျွန်ုပ်တို့သည် တာဝန်မယူပါ။