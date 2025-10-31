<!--
CO_OP_TRANSLATOR_METADATA:
{
  "original_hash": "00aa85715e1efd4930c17a23e3012e69",
  "translation_date": "2025-10-31T01:41:24+00:00",
  "source_file": "5-browser-extension/1-about-browsers/README.md",
  "language_code": "my"
}
-->
# Browser Extension Project Part 1: Browser များအကြောင်း

```mermaid
journey
    title Your Browser Extension Development Journey
    section Foundation
      Understand browsers: 3: Student
      Learn extension types: 4: Student
      Setup development: 4: Student
    section Development
      Build interface: 4: Student
      Add functionality: 5: Student
      Handle data: 5: Student
    section Integration
      Test in browser: 5: Student
      Debug issues: 4: Student
      Polish experience: 5: Student
```

![Browser sketchnote](../../../../translated_images/browser.60317c9be8b7f84adce43e30bff8d47a1ae15793beab762317b2bc6b74337c1a.my.jpg)
> Sketchnote by [Wassim Chegham](https://dev.to/wassimchegham/ever-wondered-what-happens-when-you-type-in-a-url-in-an-address-bar-in-a-browser-3dob)

## မိမိကိုယ်ကိုစမ်းမေးမေးခွန်း

[Pre-lecture quiz](https://ff-quizzes.netlify.app/web/quiz/23)

### အကျဉ်းချုပ်

Browser extension များသည် သင့်ရဲ့ web browsing အတွေ့အကြုံကို တိုးတက်စေသော mini application များဖြစ်သည်။ Tim Berners-Lee ၏ အင်တာနက်ကို interactive ဖြစ်စေချင်သော မူလရည်ရွယ်ချက်အတိုင်း extension များသည် browser ၏စွမ်းရည်များကို ရှေ့ဆက်တိုးတက်စေသည်။ Password manager များက သင့်အကောင့်များကို လုံခြုံစေပြီး၊ color picker များက designer များအတွက် အကောင်းဆုံးအရောင်များကို ရယူနိုင်စေသည်။ Extension များသည် နေ့စဉ်ဘဝတွင် ကြုံတွေ့ရသော browsing အခက်အခဲများကို ဖြေရှင်းပေးသည်။

သင့်ရဲ့ ပထမဆုံး extension ကို တည်ဆောက်မည်မတိုင်မီ browser များအလုပ်လုပ်ပုံကို နားလည်ရန်လိုအပ်သည်။ Alexander Graham Bell သည် တယ်လီဖုန်းကို တီထွင်မည်မတိုင်မီ အသံပျံ့နှံ့မှုကို နားလည်ရန်လိုအပ်သလို browser များ၏ အခြေခံအချက်များကို သိရှိထားခြင်းက သင့် extension ကို ရှိပြီးသား browser စနစ်များနှင့် အဆင်ပြေစွာ ပေါင်းစည်းနိုင်စေမည်ဖြစ်သည်။

ဒီသင်ခန်းစာအဆုံးတွင် သင်သည် browser architecture ကို နားလည်ပြီး သင့်ရဲ့ ပထမဆုံး extension ကို တည်ဆောက်ခြင်းကို စတင်ထားမည်ဖြစ်သည်။

```mermaid
mindmap
  root((Browser Architecture))
    Core Components
      Rendering Engine
      JavaScript Engine
      Network Stack
      Storage APIs
    User Interface
      Address Bar
      Tab Management
      Bookmarks
      Extension Icons
    Extension System
      Manifest Files
      Content Scripts
      Background Pages
      Popup Windows
    Security Model
      Same-Origin Policy
      Permissions API
      Content Security
      Isolated Worlds
    Development Tools
      DevTools Integration
      Debug Console
      Performance Monitor
      Extension Inspector
```

## Web Browser များကို နားလည်ခြင်း

Web browser သည် အလွန်တိုးတက်သော စာရွက်အဓိပ္ပာယ်ဖော်ဆောင်သူတစ်ခုဖြစ်သည်။ "google.com" ကို address bar တွင် ရိုက်ထည့်လိုက်သောအခါ browser သည် ကမ္ဘာတစ်ဝှမ်းရှိ server များမှ အကြောင်းအရာများကို တောင်းဆိုပြီး၊ code ကို parse လုပ်ပြီး interactive web page များအဖြစ် ပြသရန် အဆင့်ဆင့်လုပ်ဆောင်သည်။

ဒီလုပ်ငန်းစဉ်သည် Tim Berners-Lee က ၁၉၉၀ ခုနှစ်တွင် hyperlinked document များကို လူတိုင်းရောက်ရှိနိုင်စေရန် WorldWideWeb ဟုခေါ်သော ပထမဆုံး web browser ကို တီထွင်ခဲ့သည့် နည်းလမ်းနှင့် တူသည်။

✅ **သမိုင်းကြောင်းအနည်းငယ်**: ပထမဆုံး browser ကို 'WorldWideWeb' ဟုခေါ်ပြီး Sir Timothy Berners-Lee က ၁၉၉၀ ခုနှစ်တွင် တီထွင်ခဲ့သည်။

![early browsers](../../../../translated_images/earlybrowsers.d984b711cdf3a42ddac919d46c4b5ca7232f68ccfbd81395e04e5a64c0015277.my.jpg)
> Some early browsers, via [Karen McGrane](https://www.slideshare.net/KMcGrane/week-4-ixd-history-personal-computing)

### Browser များသည် Web Content ကို အလုပ်လုပ်စေခြင်း

URL ကို ရိုက်ထည့်ပြီး webpage ကို မြင်ရသည်အထိ အချိန်အနည်းငယ်အတွင်း အဆင့်ဆင့်လုပ်ဆောင်မှုများကို browser တွင် လုပ်ဆောင်သည်။

```mermaid
sequenceDiagram
    participant User
    participant Browser
    participant Extension
    participant DNS
    participant Server
    
    User->>Browser: Types URL and presses Enter
    Browser->>Extension: Trigger beforeRequest event
    Extension->>Extension: Check if URL needs modification
    Browser->>DNS: Looks up server IP address
    DNS->>Browser: Returns IP address
    Browser->>Server: Requests web page content
    Server->>Browser: Sends HTML, CSS, and JavaScript
    Browser->>Extension: Trigger beforeResponse event
    Extension->>Extension: Modify content if needed
    Browser->>User: Renders complete web page
    Extension->>User: Show extension UI updates
```

**ဒီလုပ်ဆောင်မှုက ဘာတွေကို ပြီးမြောက်စေသလဲဆိုရင်**:
- **ဘာသာပြန်**: DNS lookup မှတဆင့် လူသားများဖတ်နိုင်သော URL ကို server IP address သို့ ပြောင်းလဲသည်
- **ချိတ်ဆက်**: HTTP သို့မဟုတ် HTTPS protocol များကို အသုံးပြု၍ web server နှင့် လုံခြုံသောချိတ်ဆက်မှုကို တည်ဆောက်သည်
- **တောင်းဆို**: server မှ web page content ကို တောင်းဆိုသည်
- **လက်ခံ**: server မှ HTML markup, CSS styling, JavaScript code ကို လက်ခံသည်
- **ပြသ**: အကြောင်းအရာအားလုံးကို interactive web page အဖြစ် ပြသသည်

### Browser ၏ အဓိက Features

ခေတ်မီ browser များတွင် extension developer များအတွက် အသုံးဝင်သော feature များစွာပါဝင်သည်။

| Feature | ရည်ရွယ်ချက် | Extension အခွင့်အလမ်းများ |
|---------|---------|------------------------|
| **Rendering Engine** | HTML, CSS, JavaScript ကို ပြသသည် | Content ပြောင်းလဲခြင်း၊ styling ထည့်သွင်းခြင်း |
| **JavaScript Engine** | JavaScript code ကို အလုပ်လုပ်စေသည် | Custom scripts, API interaction |
| **Local Storage** | ဒေတာကို locally မှာ သိမ်းဆည်းသည် | User preferences, cached data |
| **Network Stack** | Web request များကို ကိုင်တွယ်သည် | Request monitoring, data analysis |
| **Security Model** | မကောင်းသော content များမှ user များကို ကာကွယ်သည် | Content filtering, security တိုးတက်မှုများ |

**ဒီ feature များကို နားလည်ခြင်းက**:
- **သတ်မှတ်**: သင့် extension က ဘယ်နေရာမှာ အတန်ဆုံးတန်ဖိုးကို ထည့်သွင်းနိုင်မလဲဆိုတာ သိနိုင်စေသည်
- **ရွေးချယ်**: Extension ၏ functionality အတွက် browser API များကို ရွေးချယ်နိုင်စေသည်
- **ဒီဇိုင်းဆွဲ**: Browser system များနှင့် အဆင်ပြေစွာ အလုပ်လုပ်နိုင်သော extension များကို ဒီဇိုင်းဆွဲနိုင်စေသည်
- **သေချာစေ**: Browser security အကောင်းဆုံးအလေ့အထများကို လိုက်နာသော extension ကို ဖန်တီးနိုင်စေသည်

### Cross-Browser Development အတွက် စဉ်းစားရန်

Browser များသည် standard များကို အနည်းငယ်ကွဲပြားစွာ အကောင်အထည်ဖော်သည်။ Chrome, Firefox, Safari တို့သည် extension development အတွက် developer များစဉ်းစားရမည့် ထူးခြားချက်များရှိသည်။

> 💡 **Pro Tip**: [caniuse.com](https://www.caniuse.com) ကို အသုံးပြု၍ web technologies များကို ဘယ် browser တွေ support လုပ်နိုင်သလဲဆိုတာ စစ်ဆေးပါ။ သင့် extension ၏ feature များကို စီမံခန့်ခွဲရာတွင် အလွန်အသုံးဝင်သည်။

**Extension Development အတွက် အဓိကစဉ်းစားရန်များ**:
- **စမ်းသပ်**: Chrome, Firefox, Edge browser များတွင် extension ကို စမ်းသပ်ပါ
- **အလျောက်ပြောင်းလဲ**: Browser extension API များနှင့် manifest format များကို အလျောက်ပြောင်းလဲပါ
- **ကိုင်တွယ်**: Performance characteristics များနှင့် ကန့်သတ်ချက်များကို ကိုင်တွယ်ပါ
- **Fallback ပေး**: Browser-specific feature များမရှိပါက fallback များကို ပေးပါ

✅ **Analytics Insight**: Web development project များတွင် analytics package များကို ထည့်သွင်းခြင်းဖြင့် သင့် user များအကြိုက်ဆုံး browser များကို သိနိုင်သည်။ ဒီဒေတာက သင့် extension ကို ဘယ် browser တွေမှာ အရင်ဆုံး support လုပ်မလဲဆိုတာကို ဦးစားပေးစီမံခန့်ခွဲနိုင်စေသည်။

## Browser Extension များကို နားလည်ခြင်း

Browser extension များသည် web browsing အခက်အခဲများကို ဖြေရှင်းပေးပြီး browser interface တွင် functionality ကို တိုက်ရိုက်ထည့်သွင်းပေးသည်။ အခြား application များ သို့မဟုတ် ရှုပ်ထွေးသော workflow များမလိုအပ်ဘဲ extension များက tools နှင့် feature များကို ချက်ချင်းရရှိစေသည်။

ဒီအယူအဆသည် လူ့စွမ်းရည်များကို နည်းပညာဖြင့် တိုးတက်စေချင်သော Douglas Engelbart ကဲ့သို့သော computer pioneer များ၏ အမြင်နှင့် တူသည် - extension များသည် browser ၏ အခြေခံစွမ်းရည်ကို တိုးတက်စေသည်။

```mermaid
quadrantChart
    title Browser Extension Categories
    x-axis Simple --> Complex
    y-axis Personal Use --> Professional Tools
    quadrant-1 Developer Tools
    quadrant-2 Enterprise Solutions
    quadrant-3 Personal Utilities
    quadrant-4 Productivity Apps
    
    Ad Blockers: [0.3, 0.2]
    Password Managers: [0.7, 0.3]
    Color Pickers: [0.4, 0.8]
    Code Formatters: [0.8, 0.9]
    Note Taking: [0.6, 0.5]
    Video Downloaders: [0.5, 0.2]
    Time Trackers: [0.7, 0.6]
    Screenshot Tools: [0.4, 0.4]
```

**Extension အမျိုးအစားများနှင့် အကျိုးကျေးဇူးများ**:
- **Productivity Tools**: Task manager, note-taking app, time tracker များက သင့်ကို စီမံခန့်ခွဲမှုအတွက် အကူအညီပေးသည်
- **Security Enhancements**: Password manager, ad blocker, privacy tool များက သင့်ဒေတာကို ကာကွယ်ပေးသည်
- **Developer Tools**: Code formatter, color picker, debugging utility များက development ကို လွယ်ကူစေသည်
- **Content Enhancement**: Reading mode, video downloader, screenshot tool များက သင့် web experience ကို တိုးတက်စေသည်

✅ **Reflection Question**: သင့်အကြိုက်ဆုံး browser extension များက ဘာတွေလုပ်ပေးနိုင်သလဲ။ အတိအကျ ဘယ်အလုပ်တွေကို လုပ်ပေးပြီး browsing အတွေ့အကြုံကို ဘယ်လိုတိုးတက်စေသလဲ?

### 🔄 **ပညာရေးဆိုင်ရာ စစ်ဆေးမှု**
**Browser Architecture ကို နားလည်မှု**: Extension development ကို စတင်မည်မတိုင်မီ သေချာစွာ နားလည်ထားပါ:
- ✅ Browser များသည် web request များကို အလုပ်လုပ်စေပြီး content ကို render လုပ်ပုံကို ရှင်းပြနိုင်ပါစေ
- ✅ Browser architecture ၏ အဓိက component များကို သတ်မှတ်နိုင်ပါစေ
- ✅ Extension များသည် browser functionality နှင့် ဘယ်လိုပေါင်းစည်းထားသည်ကို နားလည်ပါစေ
- ✅ User များကို ကာကွယ်ပေးသော security model ကို သိရှိပါစေ

**Quick Self-Test**: URL ကို ရိုက်ထည့်ပြီး webpage ကို မြင်ရသည်အထိ လမ်းကြောင်းကို ရှင်းပြနိုင်ပါသလား?
1. **DNS lookup** URL ကို IP address သို့ ပြောင်းလဲသည်
2. **HTTP request** server မှ content ကို fetch လုပ်သည်
3. **Parsing** HTML, CSS, JavaScript ကို process လုပ်သည်
4. **Rendering** အဆုံးသတ် webpage ကို ပြသသည်
5. **Extensions** content ကို အဆင့်ဆင့် ပြောင်းလဲနိုင်သည်

## Extension များကို Install လုပ်ခြင်းနှင့် စီမံခြင်း

Extension installation လုပ်ငန်းစဉ်ကို နားလည်ခြင်းက သင့် extension ကို install လုပ်သောအခါ user experience ကို ခန့်မှန်းနိုင်စေသည်။ Installation လုပ်ငန်းစဉ်သည် ခေတ်မီ browser များတွင် interface design အနည်းငယ်ကွဲပြားမှုများရှိသော်လည်း standard ဖြစ်သည်။

![screenshot of the Edge browser showing the open edge://extensions page and open settings menu](../../../../translated_images/install-on-edge.d68781acaf0b3d3dada8b7507cde7a64bf74b7040d9818baaa9070668e819f90.my.png)

> **အရေးကြီး**: Developer mode ကို toggle လုပ်ပြီး သင့်ကိုယ်တိုင်တီထွင်သော extension များကို စမ်းသပ်သောအခါ အခြား store များမှ extension များကို ခွင့်ပြုပါ။

### Development Extension Installation လုပ်ငန်းစဉ်

သင့်ကိုယ်တိုင်တီထွင်ပြီး စမ်းသပ်နေသော extension များအတွက် ဒီလုပ်ငန်းစဉ်ကို လိုက်နာပါ:

```mermaid
flowchart TD
    A[Write Code] --> B[Build Extension]
    B --> C{First Install?}
    C -->|Yes| D[Load Unpacked]
    C -->|No| E[Reload Extension]
    D --> F[Test Functionality]
    E --> F
    F --> G{Working Correctly?}
    G -->|No| H[Debug Issues]
    G -->|Yes| I[Ready for Users]
    H --> A
    I --> J[Publish to Store]
    
    style A fill:#e1f5fe
    style F fill:#e8f5e8
    style I fill:#f3e5f5
    style J fill:#fff3e0
```

```bash
# Step 1: Build your extension
npm run build
```

**ဒီ command က ဘာတွေကို ပြီးမြောက်စေသလဲဆိုရင်**:
- **Compiles** သင့် source code ကို browser-ready file များအဖြစ် ပြုလုပ်သည်
- **Bundles** JavaScript module များကို optimized package များအဖြစ် ပြုလုပ်သည်
- **Generates** အဆုံးသတ် extension file များကို `/dist` folder တွင် ဖန်တီးသည်
- **Prepares** သင့် extension ကို installation နှင့် testing အတွက် ပြင်ဆင်သည်

**Step 2: Browser Extension များသို့ သွားပါ**
1. **Open** သင့် browser ၏ extension management page ကို ဖွင့်ပါ
2. **Click** "Settings and more" button (the `...` icon) ကို အပေါ်ယာဘက်တွင် နှိပ်ပါ
3. **Select** Dropdown menu မှ "Extensions" ကို ရွေးပါ

**Step 3: သင့် Extension ကို Load လုပ်ပါ**
- **အသစ် install လုပ်ရန်**: `load unpacked` ကို ရွေးပြီး သင့် `/dist` folder ကို ရွေးပါ
- **Update များအတွက်**: Install လုပ်ပြီးသား extension အနားရှိ `reload` ကို နှိပ်ပါ
- **Testing အတွက်**: "Developer mode" ကို enable လုပ်ပြီး debugging feature များကို အသုံးပြုပါ

### Production Extension Installation

> ✅ **Note**: ဒီ development instruction များသည် သင့်ကိုယ်တိုင်တီထွင်သော extension များအတွက်သာ ဖြစ်သည်။ Published extension များကို install လုပ်ရန် [Microsoft Edge Add-ons store](https://microsoftedge.microsoft.com/addons/Microsoft-Edge-Extensions-Home) ကဲ့သို့သော official browser extension store များသို့ သွားပါ။

**ကွဲပြားချက်ကို နားလည်ပါ**:
- **Development installation** များက unpublished extension များကို development အတွင်း စမ်းသပ်နိုင်စေသည်
- **Store installation** များက vetted, published extension များကို automatic update များနှင့်အတူ ပေးသည်
- **Sideloading** က official store များအပြင်မှ extension များကို install လုပ်နိုင်စေသည် (developer mode လိုအပ်သည်)

## Carbon Footprint Extension တည်ဆောက်ခြင်း

သင့်ဒေသ၏ energy usage ၏ carbon footprint ကို ပြသသော browser extension ကို တည်ဆောက်မည်ဖြစ်သည်။ ဒီ project သည် extension development အခြေခံအချက်များကို သင်ကြားပေးပြီး သဘာဝပတ်ဝန်းကျင်အတွက် အသုံးဝင်သော tool တစ်ခုကို ဖန်တီးပေးမည်ဖြစ်သည်။

ဒီနည်းလမ်းသည် John Dewey ၏ ပညာရေးအယူအဆအတိုင်း "လုပ်ရင်းလေ့လာခြင်း" ကို လိုက်နာသည် - နည်းပညာကျွမ်းကျင်မှုများနှင့် အဓိကကျသော အကောင်အထည်ဖော်မှုများကို ပေါင်းစည်းထားသည်။

### Project Requirements

Development ကို စတင်မည်မတိုင်မီ လိုအပ်သော resource များနှင့် dependency များကို စုဆောင်းပါ:

**လိုအပ်သော API Access**:
- **[CO2 Signal API key](https://www.co2signal.com/)**: သင့် email address ကို ထည့်ပြီး free API key ကို ရယူပါ
- **[Region code](http://api.electricitymap.org/v3/zones)**: [Electricity Map](https://www.electricitymap.org/map) ကို အသုံးပြု၍ region code ကို ရှာပါ (ဥပမာ - Boston သည် 'US-NEISO' ကို အသုံးပြုသည်)

**Development Tools**:
- **[Node.js and NPM](https://www.npmjs.com)**: Project dependency များကို install လုပ်ရန် package management tool
- **[Starter code](../../../../5-browser-extension/start)**: Development စတင်ရန် `start` folder ကို download လုပ်ပါ

✅ **Learn More**: [comprehensive Learn module](https://docs.microsoft.com/learn/modules/create-nodejs-project-dependencies/?WT.mc_id=academic-77807-sagibbon) ကို အသုံးပြု၍ သင့် package management ကျွမ်းကျင်မှုကို တိုးတက်စေပါ

### Project Structure ကို နားလည်ခြင်း

Project structure ကို နားလည်ခြင်းက development အလုပ်များကို အဆင်ပြေစွာ စီမံခန့်ခွဲနိုင်စေသည်။ Alexandria Library ကို easy knowledge retrieval အတွက် စီမံထားသည့်နည်းလမ်းကဲ့သို့ structured codebase က development ကို ပိုမိုလွယ်ကူစေသည်။

```
project-root/
├── dist/                    # Built extension files
│   ├── manifest.json        # Extension configuration
│   ├── index.html           # User interface markup
│   ├── background.js        # Background script functionality
│   └── main.js              # Compiled JavaScript bundle
├── src/                     # Source development files
│   └── index.js             # Your main JavaScript code
├── package.json             # Project dependencies and scripts
└── webpack.config.js        # Build configuration
```

**File တစ်ခုချင်းစီ၏ ရည်ရွယ်ချက်**:
- **`manifest.json`**: Extension metadata, permission, entry point များကို **သတ်မှတ်**သည်
- **`index.html`**: User interface ကို **ဖန်တီး**သည်
- **`background.js`**: Background task များနှင့် browser event listener များကို **ကိုင်တွယ်**သည်
- **`main.js`**: Build ပြီးနောက် bundled JavaScript ကို **ပါဝင်**သည်
- **`src/index.js`**: Development code ကို **ထားရှိ**ပြီး `main.js` သို့ compile လုပ်သည်

> 💡 **Organization Tip**: API key နှင့် region code ကို development အတွင်း reference လုပ်ရန် secure note တွင် သိမ်းဆည်းထားပါ။ Extension ၏ functionality ကို စမ်းသပ်ရန် ဒီ
1. **အမိန့်ကို အလုပ်လုပ်ရန်** သင့်ကုဒ်ကို compile လုပ်ရန် build command ကို run လုပ်ပါ။
2. **Extension ကို Load လုပ်ရန်** developer mode ကို အသုံးပြု၍ သင့် browser ထဲသို့ load လုပ်ပါ။
3. **Form ကို စစ်ဆေးရန်** အဆင်ပြေစွာ ပြသထားပြီး professional ဖြစ်ကြောင်း သေချာပါစေ။
4. **Form elements အားလုံးကို စစ်ဆေးရန်** alignment မှန်ကန်ပြီး အလုပ်လုပ်နိုင်မှုရှိကြောင်း သေချာပါစေ။

**သင်အောင်မြင်စွာ ပြုလုပ်ပြီးသောအရာများ:**
- **Extension အတွက် HTML အခြေခံဖွဲ့စည်းမှုကို တည်ဆောက်ခဲ့သည်။**
- **Configuration နှင့် Results interfaces ကို semantic markup ဖြင့် ဖန်တီးခဲ့သည်။**
- **စက်မှုလုပ်ငန်းစံ tools များကို အသုံးပြု၍ ခေတ်မီသော development workflow ကို စတင်ခဲ့သည်။**
- **Interactive JavaScript functionality ထည့်သွင်းရန်အတွက် အခြေခံကို ပြင်ဆင်ခဲ့သည်။**

### 🔄 **ပညာရေးဆိုင်ရာ စစ်ဆေးမှု**
**Extension Development Progress**: ဆက်လက်လုပ်ဆောင်ရန်မတိုင်မီ သင့်နားလည်မှုကို စစ်ဆေးပါ:
- ✅ Project structure ထဲရှိ ဖိုင်တစ်ခုချင်းစီ၏ ရည်ရွယ်ချက်ကို ရှင်းပြနိုင်ပါသလား?
- ✅ Source code ကို build process က ဘယ်လိုပြောင်းလဲသွားတယ်ဆိုတာ နားလည်ပါသလား?
- ✅ Configuration နှင့် Results ကို UI sections များအဖြစ် ခွဲခြားထားရတဲ့အကြောင်းရင်းကို နားလည်ပါသလား?
- ✅ Form structure က usability နှင့် accessibility နှစ်ခုလုံးကို ဘယ်လိုထောက်ပံ့ပေးနိုင်တယ်ဆိုတာ နားလည်ပါသလား?

**Development Workflow နားလည်မှု**: အခုအချိန်မှာ သင်လုပ်နိုင်သင့်တာတွေက:
1. **HTML နှင့် CSS ကို ပြင်ဆင်ရန်** သင့် extension interface အတွက်
2. **Build command ကို run လုပ်ရန်** သင့်ပြင်ဆင်မှုများကို compile လုပ်ရန်
3. **Extension ကို reload လုပ်ရန်** browser ထဲမှာ update များကို စမ်းသပ်ရန်
4. **Issues များကို Debug လုပ်ရန်** browser developer tools ကို အသုံးပြု၍

Browser extension development ရဲ့ ပထမအဆင့်ကို သင်ပြီးစီးခဲ့ပါပြီ။ Wright Brothers တွေဟာ လေထွက်မှုကို နားလည်ရမယ်ဆိုတာကို သိရှိပြီးမှ ပျံသန်းမှုကို အောင်မြင်ခဲ့သလို၊ ဒီအခြေခံအယူအဆများကို နားလည်ခြင်းက သင့်ကို နောက်ဆုံးအဆင့်မှာ ပိုမိုရှုပ်ထွေးသော interactive features များကို တည်ဆောက်နိုင်ရန် ပြင်ဆင်ပေးပါသည်။

## GitHub Copilot Agent Challenge 🚀

Agent mode ကို အသုံးပြု၍ အောက်ပါ challenge ကို ပြီးမြောက်ပါစေ:

**ဖော်ပြချက်:** Browser extension ကို API key နှင့် region code များထည့်သွင်းစဉ် user experience ကို တိုးတက်စေရန် form validation နှင့် user feedback features များ ထည့်သွင်းပါ။

**Prompt:** API key field မှာ အနည်းဆုံး 20 characters ရှိကြောင်း စစ်ဆေးပေးမယ့် JavaScript validation functions များ ဖန်တီးပါ။ Region code က 'US-NEISO' လို format ကို လိုက်နာကြောင်း စစ်ဆေးပါ။ Valid inputs အတွက် input border color ကို အစိမ်းဖြစ်အောင် ပြောင်းပေးပြီး invalid inputs အတွက် အနီဖြစ်အောင် ပြောင်းပေးပါ။ လုံခြုံရေးအတွက် API key ကို ပြ/ပိတ်နိုင်တဲ့ toggle feature ကိုလည်း ထည့်သွင်းပါ။

Agent mode အကြောင်းပိုမိုလေ့လာရန် [ဒီမှာ](https://code.visualstudio.com/blogs/2025/02/24/introducing-copilot-agent-mode) ကြည့်ပါ။

## 🚀 Challenge

Browser extension store ကို ကြည့်ပြီး သင့် browser မှာ တစ်ခု install လုပ်ပါ။ အဲဒီ extension ရဲ့ ဖိုင်တွေကို စူးစမ်းကြည့်ပါ။ သင်ဘာတွေ ရှာဖွေတွေ့ရှိနိုင်ပါသလဲ?

## Post-Lecture Quiz

[Post-lecture quiz](https://ff-quizzes.netlify.app/web/quiz/24)

## Review & Self Study

ဒီသင်ခန်းစာမှာ သင် web browser ရဲ့ သမိုင်းအကြောင်းကို အနည်းငယ်လေ့လာခဲ့ပါတယ်။ World Wide Web ရဲ့ တီထွင်သူများက ဘယ်လိုအသုံးပြုဖို့ ရည်ရွယ်ခဲ့တယ်ဆိုတာကို သမိုင်းအကြောင်းပိုမိုလေ့လာရန် အခွင့်အရေးကို ယူပါ။ အသုံးဝင်သော site များမှာ:

[The History of Web Browsers](https://www.mozilla.org/firefox/browsers/browser-history/)

[History of the Web](https://webfoundation.org/about/vision/history-of-the-web/)

[An interview with Tim Berners-Lee](https://www.theguardian.com/technology/2019/mar/12/tim-berners-lee-on-30-years-of-the-web-if-we-dream-a-little-we-can-get-the-web-we-want)

### ⚡ **နောက် ၅ မိနစ်အတွင်း သင်လုပ်နိုင်သောအရာများ**
- [ ] Chrome/Edge extensions page (chrome://extensions) ကို ဖွင့်ပြီး သင် install လုပ်ထားသော extension များကို စူးစမ်းကြည့်ပါ။
- [ ] Browser ရဲ့ DevTools Network tab ကို webpage load လုပ်စဉ် ကြည့်ပါ။
- [ ] Page source (Ctrl+U) ကို ကြည့်ပြီး HTML structure ကို စစ်ဆေးပါ။
- [ ] Webpage element တစ်ခုခုကို inspect လုပ်ပြီး DevTools မှာ CSS ကို ပြင်ဆင်ကြည့်ပါ။

### 🎯 **နာရီတစ်ခုအတွင်း သင်အောင်မြင်နိုင်သောအရာများ**
- [ ] Post-lesson quiz ကို ပြီးမြောက်ပြီး browser fundamentals ကို နားလည်ပါ။
- [ ] Browser extension အတွက် basic manifest.json ဖိုင်တစ်ခု ဖန်တီးပါ။
- [ ] Popup ပြသနိုင်သော simple "Hello World" extension တစ်ခု တည်ဆောက်ပါ။
- [ ] Developer mode မှာ သင့် extension ကို စမ်းသပ်ပါ။
- [ ] သင့်ရည်ရွယ်ထားသော browser အတွက် extension documentation ကို စူးစမ်းပါ။

### 📅 **သင့်ရဲ့ တစ်ပတ်တာ Extension ခရီး**
- [ ] အကျိုးရှိသော browser extension တစ်ခုကို ပြီးမြောက်ပါစေ။
- [ ] Content scripts, background scripts, နှင့် popup interactions အကြောင်းကို လေ့လာပါ။
- [ ] Browser APIs (storage, tabs, messaging) ကို ကျွမ်းကျင်ပါ။
- [ ] Extension အတွက် user-friendly interfaces များကို ဒီဇိုင်းဆွဲပါ။
- [ ] အခြား website များနှင့် အခြေအနေများတွင် သင့် extension ကို စမ်းသပ်ပါ။
- [ ] Browser extension store တွင် သင့် extension ကို publish လုပ်ပါ။

### 🌟 **တစ်လတာ Browser Development**
- [ ] အသုံးပြုသူများ၏ ပြဿနာများကို ဖြေရှင်းပေးသော extension များစွာ တည်ဆောက်ပါ။
- [ ] Browser APIs နှင့် လုံခြုံရေးအကောင်းဆုံးအလေ့အကျင့်များကို လေ့လာပါ။
- [ ] Open source browser extension projects တွင် ပါဝင်ပါ။
- [ ] Cross-browser compatibility နှင့် progressive enhancement ကို ကျွမ်းကျင်ပါ။
- [ ] အခြား developer များအတွက် extension development tools နှင့် templates များ ဖန်တီးပါ။
- [ ] Browser extension အကျွမ်းတဝင်ဖြစ်ပြီး အခြား developer များကို ကူညီပါ။

## 🎯 Browser Extension Mastery Timeline

```mermaid
timeline
    title Browser Extension Development Progression
    
    section Foundation (15 minutes)
        Browser Understanding: Core architecture
                              : Rendering process
                              : Extension integration points
        
    section Setup (20 minutes)
        Development Environment: Project structure
                               : Build tools configuration
                               : Browser developer mode
                               : Extension loading process
        
    section Interface Design (25 minutes)
        User Experience: HTML structure
                       : CSS styling
                       : Form validation
                       : Responsive design
        
    section Core Functionality (35 minutes)
        JavaScript Integration: Event handling
                              : API interactions
                              : Data storage
                              : Error handling
        
    section Browser APIs (45 minutes)
        Platform Integration: Permissions system
                            : Storage APIs
                            : Tab management
                            : Context menus
        
    section Advanced Features (1 week)
        Professional Extensions: Background scripts
                               : Content scripts
                               : Cross-browser compatibility
                               : Performance optimization
        
    section Publishing (2 weeks)
        Distribution: Store submission
                   : Review process
                   : User feedback
                   : Update management
        
    section Expert Level (1 month)
        Extension Ecosystem: Advanced APIs
                           : Security best practices
                           : Enterprise features
                           : Framework integration
```

### 🛠️ Extension Development Toolkit အကျဉ်းချုပ်

ဒီသင်ခန်းစာပြီးဆုံးပြီးနောက် သင်မှာ:
- **Browser Architecture Knowledge**: Rendering engines, security models, နှင့် extension integration ကို နားလည်မှု
- **Development Environment**: Webpack, NPM, နှင့် debugging capabilities ပါဝင်သော ခေတ်မီ toolchain
- **UI/UX Foundation**: Semantic HTML structure နှင့် progressive disclosure patterns
- **Security Awareness**: Browser permissions နှင့် လုံခြုံစွာ development လုပ်နိုင်မှု
- **Cross-Browser Concepts**: Compatibility considerations နှင့် testing approaches
- **API Integration**: External data sources နှင့် အလုပ်လုပ်နိုင်မှုအခြေခံ
- **Professional Workflow**: စက်မှုလုပ်ငန်းစံ development နှင့် testing လုပ်ငန်းစဉ်များ

**အမှန်တကယ်အသုံးဝင်မှုများ**: ဒီကျွမ်းကျင်မှုများသည် တိုက်ရိုက်အသုံးဝင်သည်:
- **Web Development**: Single-page applications နှင့် progressive web apps
- **Desktop Applications**: Electron နှင့် web-based desktop software
- **Mobile Development**: Hybrid apps နှင့် web-based mobile solutions
- **Enterprise Tools**: Internal productivity applications နှင့် workflow automation
- **Open Source**: Browser extension projects နှင့် web standards တွင် ပါဝင်မှု

**Next Level**: သင် interactive functionality ထည့်သွင်းနိုင်ပြီး browser APIs နှင့် အလုပ်လုပ်နိုင်သော extension များကို ဖန်တီးနိုင်ရန် ပြင်ဆင်ထားပါပြီ!

## Assignment 

[Restyle your extension](assignment.md)

---

**အကြောင်းကြားချက်**:  
ဤစာရွက်စာတမ်းကို AI ဘာသာပြန်ဝန်ဆောင်မှု [Co-op Translator](https://github.com/Azure/co-op-translator) ကို အသုံးပြု၍ ဘာသာပြန်ထားပါသည်။ ကျွန်ုပ်တို့သည် တိကျမှုအတွက် ကြိုးစားနေသော်လည်း အလိုအလျောက် ဘာသာပြန်မှုများတွင် အမှားများ သို့မဟုတ် မမှန်ကန်မှုများ ပါဝင်နိုင်သည်ကို သတိပြုပါ။ မူရင်းဘာသာစကားဖြင့် ရေးသားထားသော စာရွက်စာတမ်းကို အာဏာတရားရှိသော အရင်းအမြစ်အဖြစ် သတ်မှတ်သင့်ပါသည်။ အရေးကြီးသော အချက်အလက်များအတွက် လူက ဘာသာပြန်မှုကို အကြံပြုပါသည်။ ဤဘာသာပြန်မှုကို အသုံးပြုခြင်းမှ ဖြစ်ပေါ်လာသော အလွဲအမှားများ သို့မဟုတ် အနားလွဲမှုများအတွက် ကျွန်ုပ်တို့သည် တာဝန်မယူပါ။