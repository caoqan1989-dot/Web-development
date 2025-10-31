<!--
CO_OP_TRANSLATOR_METADATA:
{
  "original_hash": "3fcfa99c4897e051b558b5eaf1e8cc74",
  "translation_date": "2025-10-31T01:12:00+00:00",
  "source_file": "3-terrarium/1-intro-to-html/README.md",
  "language_code": "my"
}
-->
# Terrarium Project Part 1: HTML အကြောင်းအရာ

```mermaid
journey
    title Your HTML Learning Journey
    section Foundation
      Create HTML file: 3: Student
      Add DOCTYPE: 4: Student
      Structure document: 5: Student
    section Content
      Add metadata: 4: Student
      Include images: 5: Student
      Organize layout: 5: Student
    section Semantics
      Use proper tags: 4: Student
      Enhance accessibility: 5: Student
      Build terrarium: 5: Student
```

![HTML အကြောင်းအရာ](../../../../translated_images/webdev101-html.4389c2067af68e98280c1bde52b6c6269f399eaae3659b7c846018d8a7b0bbd9.my.png)
> Sketchnote by [Tomomi Imura](https://twitter.com/girlie_mac)

HTML သည် HyperText Markup Language ဟုခေါ်ပြီး သင်ဘဝတစ်လျှောက်လုံး သွားရောက်လည်ပတ်ခဲ့သော ဝက်ဘ်ဆိုဒ်များ၏ အခြေခံဖြစ်သည်။ HTML ကို ဝက်ဘ်စာမျက်နှာများကို ဖွဲ့စည်းပုံပေးသော အရိုးတစ်ခုအဖြစ် စဉ်းစားပါ – ၎င်းသည် အကြောင်းအရာများကို ဘယ်မှာထားရမည်၊ ဘယ်လိုစီစဉ်ရမည်၊ အပိုင်းတစ်ခုချင်းစီသည် ဘာကို ကိုယ်စားပြုသည်ကို သတ်မှတ်ပေးသည်။ CSS သည် နောက်ပိုင်းတွင် သင်၏ HTML ကို အရောင်များနှင့် အပြင်အဆင်များဖြင့် "အလှဆင်" ပေးမည်ဖြစ်ပြီး၊ JavaScript သည် အပြန်အလှန်လုပ်ဆောင်မှုများဖြင့် အသက်သွင်းပေးမည်ဖြစ်သော်လည်း HTML သည် အခြေခံဖွဲ့စည်းပုံကို ပေးပြီး အခြားအရာများကို ဖြစ်နိုင်စေသည်။

ဒီသင်ခန်းစာမှာ သင်သည် အွန်လိုင်း terrarium interface အတွက် HTML ဖွဲ့စည်းပုံကို ဖန်တီးမည်ဖြစ်သည်။ ဒီလက်တွေ့လုပ်ငန်းစဉ်သည် HTML အခြေခံအယူအဆများကို သင်ကြားပေးမည်ဖြစ်ပြီး၊ အမြင်အာရုံကို ဆွဲဆောင်သော အရာတစ်ခုကို ဖန်တီးရန် ကူညီပေးမည်ဖြစ်သည်။ သင်သည် အဓိကအကြောင်းအရာများကို semantic elements အသုံးပြု၍ စီစဉ်ပုံ၊ ပုံများနှင့်အလုပ်လုပ်ပုံ၊ အွန်လိုင်း application အတွက် အခြေခံဖွဲ့စည်းပုံကို ဖန်တီးပုံကို သင်ယူမည်ဖြစ်သည်။

ဒီသင်ခန်းစာအဆုံးတွင် သင်သည် အစီအစဉ်တကျ စီစဉ်ထားသော စက်ရုပ်ပုံများကို ပြသထားသော HTML စာမျက်နှာတစ်ခုကို ရရှိမည်ဖြစ်ပြီး၊ CSS ဖြင့် အလှဆင်ရန် နောက်ထပ်သင်ခန်းစာတွင် ဆက်လက်လုပ်ဆောင်မည်ဖြစ်သည်။ အစပိုင်းတွင် အခြေခံပုံစံဖြစ်နေသည်ကို စိတ်မပူပါနှင့် – CSS သည် အလှဆင်မှုများကို ထည့်သွင်းမီ HTML သည် အတိအကျ အခြေခံပုံစံဖြစ်ရမည်။

```mermaid
mindmap
  root((HTML Fundamentals))
    Structure
      DOCTYPE Declaration
      HTML Element
      Head Section
      Body Content
    Elements
      Tags & Attributes
      Self-closing Tags
      Nested Elements
      Block vs Inline
    Content
      Text Elements
      Images
      Containers (div)
      Lists
    Semantics
      Meaningful Tags
      Accessibility
      Screen Readers
      SEO Benefits
    Best Practices
      Proper Nesting
      Valid Markup
      Descriptive Alt Text
      Organized Structure
```

## သင်ခန်းစာမတိုင်မီ စမ်းမေးခွန်း

[သင်ခန်းစာမတိုင်မီ စမ်းမေးခွန်း](https://ff-quizzes.netlify.app/web/quiz/15)

> 📺 **ကြည့်ပြီး သင်ယူပါ**: ဒီအကျိုးရှိသော ဗီဒီယိုအကျဉ်းချုပ်ကို ကြည့်ပါ
> 
> [![HTML အခြေခံဗီဒီယို](https://img.youtube.com/vi/1TvxJKBzhyQ/0.jpg)](https://www.youtube.com/watch?v=1TvxJKBzhyQ)

## သင်၏ Project ကို စတင်တည်ဆောက်ခြင်း

HTML ကုဒ်ကို စတင်မလုပ်မီ သင်၏ terrarium project အတွက် workspace ကို သေချာစွာ စီစဉ်ထားရန်လိုအပ်သည်။ စတင်ချိန်တွင် ဖိုင်ဖွဲ့စည်းပုံကို စနစ်တကျ ဖန်တီးထားခြင်းသည် သင်၏ ဝက်ဘ်ဖွံ့ဖြိုးရေးခရီးလမ်းတစ်လျှောက် အကျိုးရှိသော အလေ့အကျင့်တစ်ခုဖြစ်သည်။

### Task: သင်၏ Project ဖွဲ့စည်းပုံကို ဖန်တီးပါ

သင်သည် သင်၏ terrarium project အတွက် folder တစ်ခုကို ဖန်တီးပြီး သင်၏ ပထမဆုံး HTML ဖိုင်ကို ထည့်သွင်းမည်ဖြစ်သည်။ သင်အသုံးပြုနိုင်သော နည်းလမ်းနှစ်ခုရှိသည်-

**Option 1: Visual Studio Code အသုံးပြုခြင်း**
1. Visual Studio Code ကို ဖွင့်ပါ
2. "File" → "Open Folder" ကို နှိပ်ပါ သို့မဟုတ် `Ctrl+K, Ctrl+O` (Windows/Linux) သို့မဟုတ် `Cmd+K, Cmd+O` (Mac) ကို အသုံးပြုပါ
3. `terrarium` ဟု folder အသစ်တစ်ခု ဖန်တီးပြီး ၎င်းကို ရွေးပါ
4. Explorer pane တွင် "New File" icon ကို နှိပ်ပါ
5. သင်၏ဖိုင်ကို `index.html` ဟု အမည်ပေးပါ

![VS Code Explorer တွင် ဖိုင်အသစ် ဖန်တီးနေမှု](../../../../translated_images/vs-code-index.e2986cf919471eb984a0afef231380c8b132b000635105f2397bd2754d1b689c.my.png)

**Option 2: Terminal Commands အသုံးပြုခြင်း**
```bash
mkdir terrarium
cd terrarium
touch index.html
code index.html
```

**ဒီ commands တွေက ဘာလုပ်ဆောင်သလဲဆိုရင်-**
- **ဖန်တီးသည်** `terrarium` ဟု အမည်ရှိ directory အသစ်
- **သွားရောက်သည်** terrarium directory ထဲသို့
- **ဖန်တီးသည်** `index.html` ဟု အမည်ရှိ အလွတ်ဖိုင်
- **ဖွင့်သည်** Visual Studio Code တွင် ဖိုင်ကို ပြင်ဆင်ရန်

> 💡 **Pro Tip**: ဝက်ဘ်ဖွံ့ဖြိုးရေးတွင် `index.html` ဟု filename သည် အထူးဖြစ်သည်။ ဝက်ဘ်ဆိုဒ်ကို သွားရောက်လည်ပတ်သောအခါ browser များသည် `index.html` ကို default page အဖြစ် ပြသရန် အလိုအလျောက် ရှာဖွေသည်။ ဥပမာ `https://mysite.com/projects/` ဟု URL သည် `projects` folder ထဲမှ `index.html` ဖိုင်ကို filename မသတ်မှတ်ဘဲ အလိုအလျောက် ပြသမည်။

## HTML Document ဖွဲ့စည်းပုံကို နားလည်ခြင်း

HTML document တစ်ခုသည် browser များမှ နားလည်ပြီး မှန်ကန်စွာ ပြသနိုင်ရန် အတိအကျ ဖွဲ့စည်းပုံတစ်ခုကို လိုအပ်သည်။ ဒီဖွဲ့စည်းပုံကို တရားဝင်စာတစ်စောင်လိုမျိုး စဉ်းစားပါ – ၎င်းတွင် အတိအကျ အစီအစဉ်ဖြင့် လိုအပ်သော အစိတ်အပိုင်းများပါရှိပြီး browser သည် အကြောင်းအရာကို မှန်ကန်စွာ အဆင်ပြေစွာ လုပ်ဆောင်နိုင်ရန် ကူညီပေးသည်။

```mermaid
flowchart TD
    A["<!DOCTYPE html>"] --> B["<html>"]
    B --> C["<head>"]
    C --> D["<title>"]
    C --> E["<meta charset>"]
    C --> F["<meta viewport>"]
    B --> G["<body>"]
    G --> H["<h1> Heading"]
    G --> I["<div> Containers"]
    G --> J["<img> Images"]
    
    style A fill:#e1f5fe
    style B fill:#f3e5f5
    style C fill:#fff3e0
    style G fill:#e8f5e8
```

အခြေခံ HTML document တစ်ခုအတွက် လိုအပ်သော အခြေခံကို စတင်ထည့်သွင်းပါ။

### DOCTYPE ကြေညာချက်နှင့် Root Element

HTML ဖိုင်တစ်ခု၏ ပထမဆုံးလိုင်းနှစ်ခုသည် browser အတွက် document ၏ "မိတ်ဆက်" အဖြစ် လုပ်ဆောင်သည်-

```html
<!DOCTYPE html>
<html></html>
```

**ဒီကုဒ်က ဘာလုပ်ဆောင်သလဲဆိုရင်-**
- **ကြေညာသည်** document type ကို HTML5 အဖြစ် `<!DOCTYPE html>` ဖြင့်
- **ဖန်တီးသည်** page content အားလုံးကို ပါဝင်မည့် root `<html>` element
- **တည်ဆောက်သည်** ဝက်ဘ် standard များကို browser မှန်ကန်စွာ rendering လုပ်နိုင်ရန်
- **သေချာစေသည်** browser များနှင့် device များအကြား အဆင်ပြေစွာ ပြသနိုင်ရန်

> 💡 **VS Code Tip**: VS Code တွင် HTML tag များကို hover လုပ်ပါက MDN Web Docs မှ အသုံးပြုမှု ဥပမာများနှင့် browser compatibility အချက်အလက်များကို ကြည့်နိုင်သည်။

> 📚 **Learn More**: DOCTYPE ကြေညာချက်သည် browser များကို "quirks mode" သို့မဝင်စေရန် ကူညီပေးသည်။ "quirks mode" သည် အရမ်းဟောင်းနေသော ဝက်ဘ်ဆိုဒ်များကို ပံ့ပိုးရန် အသုံးပြုခဲ့သည်။ ခေတ်မီဝက်ဘ်ဖွံ့ဖြိုးရေးတွင် `<!DOCTYPE html>` ကြေညာချက်ကို အသုံးပြု၍ [standards-compliant rendering](https://developer.mozilla.org/docs/Web/HTML/Quirks_Mode_and_Standards_Mode) ကို သေချာစေသည်။

### 🔄 **သင်ကြားမှုအခြေခံအချက်**
**ရပ်ပြီး ပြန်လည်စဉ်းစားပါ**: ဆက်လက်လုပ်ဆောင်မီ သင်သည် နားလည်ထားရမည့်အချက်များ-
- ✅ HTML document တစ်ခုအတွက် DOCTYPE ကြေညာချက် လိုအပ်သောအကြောင်းရင်း
- ✅ `<html>` root element အတွင်း ပါဝင်သောအရာများ
- ✅ ဒီဖွဲ့စည်းပုံသည် browser များကို စနစ်တကျ rendering လုပ်နိုင်ရန် ဘယ်လိုကူညီပေးသလဲ

**Quick Self-Test**: "standards-compliant rendering" ဆိုတာ ဘာကိုဆိုလိုတာလဲဆိုတာ သင်၏စကားလုံးများဖြင့် ရှင်းပြနိုင်ပါသလား?

## အရေးပါသော Document Metadata ထည့်သွင်းခြင်း

HTML document ၏ `<head>` အပိုင်းသည် browser များနှင့် search engine များအတွက် အရေးကြီးသော အချက်အလက်များကို ပါဝင်သည်။ သို့သော် visitor များသည် စာမျက်နှာပေါ်တွင် တိုက်ရိုက်မမြင်နိုင်ပါ။ ၎င်းသည် သင်၏ဝက်ဘ်စာမျက်နှာကို မှန်ကန်စွာ အလုပ်လုပ်စေပြီး device များနှင့် platform များအကြား မှန်ကန်စွာ ပြသနိုင်ရန် ကူညီပေးသော "နောက်ကွယ်မှ" အချက်အလက်များဖြစ်သည်။

ဒီ metadata သည် browser များကို သင်၏စာမျက်နှာကို ဘယ်လိုပြသရမည်၊ ဘယ် character encoding ကို အသုံးပြုရမည်၊ ဘယ်လို screen size များကို ကိုင်တွယ်ရမည်ဆိုတာကို ပြောပြပေးသည် – အကျိုးရှိသော၊ ဝင်ရောက်နိုင်သော ဝက်ဘ်စာမျက်နှာများ ဖန်တီးရန် အရေးပါသည်။

### Task: Document Head ကို ထည့်သွင်းပါ

သင်၏ `<html>` tag များ၏ အစနှင့် အဆုံးအကြားတွင် ဒီ `<head>` အပိုင်းကို ထည့်သွင်းပါ-

```html
<head>
	<title>Welcome to my Virtual Terrarium</title>
	<meta charset="utf-8" />
	<meta http-equiv="X-UA-Compatible" content="IE=edge" />
	<meta name="viewport" content="width=device-width, initial-scale=1" />
</head>
```

**ဒီ element တစ်ခုချင်းစီ၏ လုပ်ဆောင်မှုကို ခွဲခြမ်းရှင်းလင်းခြင်း-**
- **သတ်မှတ်သည်** browser tabs နှင့် search results တွင် ပြသမည့် page title
- **သတ်မှတ်သည်** UTF-8 character encoding ကို အသုံးပြု၍ ကမ္ဘာတစ်ဝှမ်း text display မှန်ကန်စေသည်
- **သေချာစေသည်** Internet Explorer ၏ ခေတ်မီ version များနှင့် compatibility
- **ပြင်ဆင်သည်** responsive design ကို device width နှင့် ကိုက်ညီစေသည်
- **ထိန်းချုပ်သည်** initial zoom level ကို natural size ဖြင့် content ကို display ပြုလုပ်ရန်

> 🤔 **ဒီအကြောင်းကို စဉ်းစားပါ**: `<meta name="viewport" content="width=600">` ဟု viewport meta tag ကို သတ်မှတ်ပါက ဘာဖြစ်မည်လဲ? ၎င်းသည် page ကို အမြဲ 600 pixels အကျယ်ရှိအတိုင်း ပြသမည်ဖြစ်ပြီး responsive design ကို ဖျက်ဆီးမည်! [viewport configuration မှန်ကန်စွာ](https://developer.mozilla.org/docs/Web/HTML/Viewport_meta_tag) အကြောင်းပိုမိုလေ့လာပါ။

## Document Body ကို တည်ဆောက်ခြင်း

HTML document ၏ `<body>` element သည် ဝက်ဘ်စာမျက်နှာ၏ မြင်နိုင်သော အကြောင်းအရာအားလုံး – user များမြင်နိုင်ပြီး အပြန်အလှန်လုပ်ဆောင်နိုင်သော အရာများကို ပါဝင်သည်။ `<head>` အပိုင်းသည် browser ကို အညွှန်းပေးခဲ့သော်လည်း `<body>` အပိုင်းသည် တကယ့် content ကို ပါဝင်သည် – text, images, buttons, နှင့် user interface ဖန်တီးသော အခြား element များ။

Body ဖွဲ့စည်းပုံကို ထည့်သွင်းပြီး HTML tag များသည် အတူတကွ ဘယ်လို အဓိပ္ပာယ်ရှိ content ကို ဖန်တီးပေးသည်ကို နားလည်ပါ။

### HTML Tag ဖွဲ့စည်းပုံကို နားလည်ခြင်း

HTML သည် paired tags ကို အသုံးပြု၍ element များကို သတ်မှတ်သည်။ အများဆုံး tag များတွင် `<p>` ကဲ့သို့ opening tag နှင့် `</p>` ကဲ့သို့ closing tag ရှိပြီး အကြားတွင် content ပါဝင်သည် – `<p>Hello, world!</p>`။ ၎င်းသည် "Hello, world!" ဟု text ပါဝင်သော paragraph element ကို ဖန်တီးပေးသည်။

### Task: Body Element ကို ထည့်သွင်းပါ

သင်၏ HTML ဖိုင်ကို `<body>` element ပါဝင်ရန် update လုပ်ပါ-

```html
<!DOCTYPE html>
<html>
	<head>
		<title>Welcome to my Virtual Terrarium</title>
		<meta charset="utf-8" />
		<meta http-equiv="X-UA-Compatible" content="IE=edge" />
		<meta name="viewport" content="width=device-width, initial-scale=1" />
	</head>
	<body></body>
</html>
```

**ဒီဖွဲ့စည်းပုံသည် ဘာကို ပေးသလဲဆိုရင်-**
- **တည်ဆောက်သည်** HTML5 document framework အခြေခံ
- **ထည့်သွင်းသည်** browser rendering မှန်ကန်စွာလုပ်ဆောင်ရန် metadata အရေးပါသောအချက်များ
- **ဖန်တီးသည်** မြင်နိုင်သော content အတွက် အလွတ် body
- **လိုက်နာသည်** ခေတ်မီဝက်ဘ်ဖွံ့ဖြိုးရေးအကောင်းဆုံးအလေ့အကျင့်

ယခု သင်၏ terrarium ၏ မြင်နိုင်သော element များကို ထည့်သွင်းရန် ပြင်ဆင်ထားပါ။ Content အပိုင်းများကို စီစဉ်ရန် container အဖြစ် `<div>` element များကို အသုံးပြုမည်ဖြစ်ပြီး၊ plant images များကို ပြသရန် `<img>` element များကို အသုံးပြုမည်ဖြစ်သည်။

### Images နှင့် Layout Containers ကို အသုံးပြုခြင်း

HTML တွင် images သည် "self-closing" tag များဖြစ်သည်။ `<p></p>` ကဲ့သို့ content ကို wrap လုပ်သော element များနှင့် မတူဘဲ `<img>` tag သည် `src` attribute ဖြင့် image file path နှင့် `alt` attribute ဖြင့် accessibility အချက်အလက်များကို tag အတွင်းမှာပင် ပါဝင်သည်။

Images များကို HTML တွင် ထည့်သွင်းမည်မတိုင်မီ project files များကို သေချာစွာ စီစဉ်ထားရန်လိုအပ်သည်။ images folder ကို ဖန်တီးပြီး plant graphics များကို ထည့်သွင်းပါ။

**ပထမဆုံး images များကို စီစဉ်ပါ-**
1. သင်၏ terrarium project folder အတွင်း `images` folder ကို ဖန်တီးပါ
2. [solution folder](../../../../3-terrarium/solution/images) မှ plant images များကို download လုပ်ပါ (ပုံ 14 ပုံ)
3. plant images များအားလုံးကို သင်၏ `images` folder ထဲသို့ copy လုပ်ပါ

### Task: Plant Display Layout ကို ဖန်တီးပါ

ယခု သင်၏ `<body></body>` tag များအကြား plant images များကို စီစဉ်ထားသော column နှစ်ခုအတွင်း ထည့်သွင်းပါ-

```html
<div id="page">
	<div id="left-container" class="container">
		<div class="plant-holder">
			<img class="plant" alt="plant" id="plant1" src="../../../../translated_images/plant1.d87946a2ca70cc4316bda6e6c3af7210fbe9ada5539a7885141a9ce0efaf7be3.my.png" />
		</div>
		<div class="plant-holder">
			<img class="plant" alt="plant" id="plant2" src="../../../../translated_images/plant2.8daa1606c9c1ad896bb171212c7d1d882e504b76b8ec3a2d1c337d775cf50dc3.my.png" />
		</div>
		<div class="plant-holder">
			<img class="plant" alt="plant" id="plant3" src="../../../../translated_images/plant3.8b0d484381a2a2a77c5c06ad97ab6ae5b7023da8c6c7678b0183bc0e46ea17a7.my.png" />
		</div>
		<div class="plant-holder">
			<img class="plant" alt="plant" id="plant4" src="../../../../translated_images/plant4.656e16ae1df37be2af5f4e7b5ab6c5decc432c3d3ec2eb98b904ddbecad49db0.my.png" />
		</div>
		<div class="plant-holder">
			<img class="plant" alt="plant" id="plant5" src="../../../../translated_images/plant5.2b41b9355f11ebccd62d327f5f14e56531ecda9c6f970bc89e386ee9f0273bb0.my.png" />
		</div>
		<div class="plant-holder">
			<img class="plant" alt="plant" id="plant6" src="../../../../translated_images/plant6.3d1827d03b6569946be13ae5da1f32947ae56732638a43757a7c616a6adccc5d.my.png" />
		</div>
		<div class="plant-holder">
			<img class="plant" alt="plant" id="plant7" src="../../../../translated_images/plant7.8152c302ac97f621a6c595bdf3939103568f9efc7d3b06a0f02a1ea66f479de0.my.png" />
		</div>
	</div>
	<div id="right-container" class="container">
		<div class="plant-holder">
			<img class="plant" alt="plant" id="plant8" src="../../../../translated_images/plant8.38d6428174ffa850a47cd1b81d528fa528adda7d23f3ae0bb42f4a27356ca5e6.my.png" />
		</div>
		<div class="plant-holder">
			<img class="plant" alt="plant" id="plant9" src="../../../../translated_images/plant9.f0e38d3327c37fc29cd2734d48d20c2cf69300898ece6d46708829e02ce540e3.my.png" />
		</div>
		<div class="plant-holder">
			<img class="plant" alt="plant" id="plant10" src="../../../../translated_images/plant10.b159d6d6e985595f56d86b4b38061b8e7b4c9969c210c199fe967269cf935e7f.my.png" />
		</div>
		<div class="plant-holder">
			<img class="plant" alt="plant" id="plant11" src="../../../../translated_images/plant11.2a03a1c2ec8ea84ef3a80c06cc6883f3960fbb669f2c0b0bd824ba33d7eb7d32.my.png" />
		</div>
		<div class="plant-holder">
			<img class="plant" alt="plant" id="plant12" src="../../../../translated_images/plant12.60e9b53e538fbaf3e5797ebf800acb483baf5639e6cf378292ac2321ab8a5ea9.my.png" />
		</div>
		<div class="plant-holder">
			<img class="plant" alt="plant" id="plant13" src="../../../../translated_images/plant13.07a51543c820bcf57f67a9a6c0acbd6211ff795e2e67a42a9718224534e95fab.my.png" />
		</div>
		<div class="plant-holder">
			<img class="plant" alt="plant" id="plant14" src="../../../../translated_images/plant14.6e486371ba7d36ba3520d9828887993cb4c3edad8bdd8ff9b1b315717ff8cb63.my.png" />
		</div>
	</div>
</div>
```

**ဒီကုဒ်တွင် ဘာတွေဖြစ်နေသလဲဆိုရင်-**
- **ဖန်တီးသည်** `id="page"` ဖြင့် content အားလုံးကို ထည့်သွင်းမည့် main page container
- **တည်ဆောက်သည်** column container နှစ်ခု – `left-container` နှင့် `right-container`
- **စီစဉ်သည်** left column တွင် plant 7 ခုနှင့် right column တွင် plant 7 ခု
- **wrap လုပ်သည်** plant image တစ်ခုချင်းစီကို `plant-holder` div အတွင်း
- **တူညီသော class name များကို အသုံးပြု၍** CSS styling အတွက် ပြင်ဆင်ထားသည်
- **unique ID များကို သတ်မှတ်သည်** plant image တစ်ခုချင်းစီအတွက် JavaScript interaction အတွက်
- **file path များကို သေချာစွာ ထည့်သွင်းထားသည်** images folder ကို ရည်ညွှန်းသည်

> 🤔 **ဒီအကြောင်းကို စဉ်းစားပါ**: အားလုံး images တွင် alt text "plant" တူညီသည်ကို သတိထားပါ။ ၎င်းသည် accessibility အတွက် မကောင်းပါ။ Screen reader အသုံးပြုသူများသည် "plant" ဟု 14 ကြိမ် ထပ်ခါတလ
- **အပိုင်းများ**ကို သီးခြားသတ်မှတ်ထားပြီး အမြင်အဆင်အစိတ်အပိုင်းများ (ထိပ်, နံရံ, မြေ, အောက်ခြေ) ကို ဖော်ပြထားသည်။
- **ပါဝင်မှု** အနက်တွင် မှန်ပြန်အကျိုးသက်ရောက်မှုများအတွက် အတွင်းပိုင်းအစိတ်အပိုင်းများ (တောက်ပသော အစိတ်အပိုင်းများ) ပါဝင်သည်။
- **အသုံးပြုမှု** အနက်တွင် အစိတ်အပိုင်းတစ်ခုချင်းစီ၏ ရည်ရွယ်ချက်ကို ရှင်းလင်းစွာ ဖော်ပြသော class name များကို အသုံးပြုသည်။
- **အဆောက်အအုံကို** CSS အလှဆင်မှုအတွက် ပြင်ဆင်ထားပြီး မှန်ထဲတွင် အပင်အိမ်ပုံစံကို ဖန်တီးရန်အတွက် အသုံးပြုမည်။

> 🤔 **တစ်ခုခု သတိထားမိပါသလား?**: သင်ဤ markup ကို ထည့်သွင်းပြီးနောက် စာမျက်နှာပေါ်တွင် အသစ်တစ်ခုခု မမြင်ရပါဘူး! ဤအချက်သည် HTML သည် အဆောက်အအုံကို ပေးစွမ်းပြီး CSS သည် အလှဆင်မှုကို ပေးစွမ်းသည်ကို ပြသပေးသည်။ ဤ `<div>` အစိတ်အပိုင်းများ ရှိနေသော်လည်း အလှဆင်မှုမရှိသေးပါ – အလှဆင်မှုကို နောက်အတန်းတွင် လေ့လာမည်။

```mermaid
flowchart TD
    A[HTML Document] --> B[Document Head]
    A --> C[Document Body]
    B --> D[Title Element]
    B --> E[Meta Charset]
    B --> F[Meta Viewport]
    C --> G[Main Heading]
    C --> H[Page Container]
    H --> I[Left Container with 7 plants]
    H --> J[Right Container with 7 plants]
    H --> K[Terrarium Structure]
    
    style A fill:#e1f5fe
    style B fill:#fff3e0
    style C fill:#e8f5e8
    style H fill:#f3e5f5
```

### 🔄 **ပညာရေးဆိုင်ရာ စစ်ဆေးမှု**
**HTML အဆောက်အအုံ ကျွမ်းကျင်မှု**: ဆက်လက်တိုးတက်မည်မီ သင်သည် အောက်ပါအချက်များကို ကျွမ်းကျင်နိုင်ရန် သေချာပါစေ:
- ✅ HTML အဆောက်အအုံနှင့် အမြင်အလှဆင်မှု၏ ကွာခြားချက်ကို ရှင်းပြနိုင်သည်။
- ✅ အဓိပ္ပါယ်ရှိသော HTML အစိတ်အပိုင်းများနှင့် အဓိပ္ပါယ်မရှိသော HTML အစိတ်အပိုင်းများကို ခွဲခြားနိုင်သည်။
- ✅ သင့်တော်သော markup သည် အနားယူမှုအတွက် အကျိုးကျေးဇူးများပေးစွမ်းပုံကို ဖော်ပြနိုင်သည်။
- ✅ စာရွက်စည်းအပြည့်အစုံကို မှတ်မိနိုင်သည်။

**သင်၏နားလည်မှုကို စစ်ဆေးခြင်း**: သင်၏ HTML ဖိုင်ကို JavaScript ပိတ်ထားပြီး CSS ကို ဖယ်ရှားထားသောအခြေအနေတွင် browser တွင် ဖွင့်ကြည့်ပါ။ သင်ဖန်တီးထားသော အဓိပ္ပါယ်ရှိသော အဆောက်အအုံကို သာမြင်ရမည်။

---

## GitHub Copilot Agent စိန်ခေါ်မှု

Agent mode ကို အသုံးပြု၍ အောက်ပါ စိန်ခေါ်မှုကို ပြီးမြောက်ပါစေ:

**ဖော်ပြချက်:** terrarium project အတွက် ထည့်သွင်းနိုင်သော အပင်စောင့်ရှောက်မှုလမ်းညွှန် အပိုင်းအတွက် semantic HTML အဆောက်အအုံကို ဖန်တီးပါ။

**Prompt:** "Plant Care Guide" ဟူသော အဓိကခေါင်းစဉ်နှင့် "Watering", "Light Requirements", "Soil Care" ဟူသော ခေါင်းစဉ်များပါဝင်သော အပိုင်းသုံးခု၊ အပင်စောင့်ရှောက်မှုအချက်အလက်များပါဝင်သော စာပိုဒ်တစ်ခုစီပါဝင်သော semantic HTML အပိုင်းကို ဖန်တီးပါ။ `<section>`, `<h2>`, `<h3>`, `<p>` ကဲ့သို့သော semantic HTML tag များကို အသုံးပြု၍ အဆောက်အအုံကို သင့်တော်စွာ ဖန်တီးပါ။

Agent mode အကြောင်းကို [ဒီမှာ](https://code.visualstudio.com/blogs/2025/02/24/introducing-copilot-agent-mode) ပိုမိုလေ့လာပါ။

## HTML သမိုင်း စိန်ခေါ်မှု

**ဝဘ်၏ တိုးတက်မှုကို လေ့လာခြင်း**

HTML သည် Tim Berners-Lee က 1990 ခုနှစ်တွင် CERN တွင် ပထမဆုံး ဝဘ်ဘရောက်ဆာကို ဖန်တီးခဲ့ပြီးနောက် အလွန်တိုးတက်လာခဲ့သည်။ `<marquee>` ကဲ့သို့သော အဟောင်း tag များသည် ယခုအခါ မသင့်တော်သော အနားယူမှုစံနှုန်းများနှင့် တုံ့ပြန်မှုရှိသော ဒီဇိုင်းအခြေခံများကြောင့် ဖယ်ရှားထားသည်။

**ဤအတွေ့အကြုံကို စမ်းကြည့်ပါ**:
1. သင့် `<h1>` ခေါင်းစဉ်ကို `<marquee>` tag ဖြင့် အချိန်ပိုင်းအတွင်း ပတ်ပတ်လည်ထားပါ: `<marquee><h1>My Terrarium</h1></marquee>`
2. သင့်စာမျက်နှာကို browser တွင် ဖွင့်ပြီး လှိမ့်မှုအကျိုးသက်ရောက်မှုကို ကြည့်ပါ။
3. ဤ tag ကို ဘာကြောင့် ဖယ်ရှားခဲ့သည်ကို စဉ်းစားပါ (အကြံပြုချက်: အသုံးပြုသူအတွေ့အကြုံနှင့် အနားယူမှုကို စဉ်းစားပါ)။
4. `<marquee>` tag ကို ဖယ်ရှားပြီး semantic markup သို့ ပြန်လည်ရောက်ပါ။

**အတွေးအမြင်မေးခွန်းများ**:
- လှိမ့်နေသော ခေါင်းစဉ်သည် အမြင်အာရုံချို့ယွင်းမှုရှိသူများ သို့မဟုတ် လှုပ်ရှားမှုအာရုံခံမှုရှိသူများကို ဘယ်လို သက်ရောက်နိုင်မလဲ?
- အလှဆင်မှုကို ပိုမိုသင့်တော်သော CSS နည်းလမ်းများဖြင့် ဘယ်လိုရနိုင်မလဲ?
- အဟောင်း tag များကို အသုံးမပြုဘဲ ယခုပေါ်ဝဘ်စံနှုန်းများကို အသုံးပြုရခြင်းက ဘာကြောင့် အရေးကြီးသနည်း?

[အဟောင်းနှင့် ဖယ်ရှားထားသော HTML အစိတ်အပိုင်းများ](https://developer.mozilla.org/docs/Web/HTML/Element#Obsolete_and_deprecated_elements) အကြောင်း ပိုမိုလေ့လာပြီး ဝဘ်စံနှုန်းများသည် အသုံးပြုသူအတွေ့အကြုံကို ဘယ်လိုတိုးတက်စေသလဲဆိုတာ နားလည်ပါ။

## အတန်းပြီးဆုံး စမ်းမေးခွန်း

[အတန်းပြီးဆုံး စမ်းမေးခွန်း](https://ff-quizzes.netlify.app/web/quiz/16)

## ပြန်လည်သုံးသပ်ခြင်းနှင့် ကိုယ်တိုင်လေ့လာခြင်း

**HTML အကြောင်း ပိုမိုနက်ရှိုင်းစွာ နားလည်ပါ**

HTML သည် ၃၀ နှစ်ကျော်အတွင်း ဝဘ်၏ အခြေခံအဆောက်အအုံအဖြစ် ရပ်တည်ခဲ့ပြီး ရိုးရှင်းသော စာရွက်အမှတ်အသားဘာသာစကားမှ အဆင့်မြင့် interactive application များ ဖန်တီးရန်အတွက် အဆင့်မြှင့်တင်လာခဲ့သည်။ ဤတိုးတက်မှုကို နားလည်ခြင်းသည် ယခုပေါ်ဝဘ်စံနှုန်းများကို ကျေးဇူးတင်စေပြီး ပိုမိုကောင်းမွန်သော ဖွံ့ဖြိုးတိုးတက်မှု ဆုံးဖြတ်ချက်များကို ချမှတ်နိုင်စေသည်။

**အကြံပြုထားသော လေ့လာမှုလမ်းကြောင်းများ**:

1. **HTML သမိုင်းနှင့် တိုးတက်မှု**
   - HTML 1.0 မှ HTML5 အထိ အချိန်ဇယားကို လေ့လာပါ။
   - tag အချို့ကို ဘာကြောင့် ဖယ်ရှားခဲ့သည်ကို လေ့လာပါ (အနားယူမှု, မိုဘိုင်းအဆင်ပြေမှု, ပြုပြင်ထိန်းသိမ်းမှု)
   - HTML အင်္ဂါရပ်အသစ်များနှင့် အဆိုပြုချက်များကို စုံစမ်းပါ။

2. **Semantic HTML နက်ရှိုင်းစွာ လေ့လာခြင်း**
   - [HTML5 semantic အစိတ်အပိုင်းများ](https://developer.mozilla.org/docs/Web/HTML/Element) စာရင်းအပြည့်အစုံကို လေ့လာပါ။
   - `<article>`, `<section>`, `<aside>`, `<main>` ကို ဘယ်အချိန်တွင် အသုံးပြုရမည်ကို သတ်မှတ်နိုင်ပါ။
   - အနားယူမှုကို တိုးတက်စေရန် ARIA attributes အကြောင်း လေ့လာပါ။

3. **ခေတ်မီ ဝဘ်ဖွံ့ဖြိုးမှု**
   - [responsive website ဖန်တီးခြင်း](https://docs.microsoft.com/learn/modules/build-simple-website/?WT.mc_id=academic-77807-sagibbon) ကို Microsoft Learn တွင် လေ့လာပါ။
   - HTML သည် CSS နှင့် JavaScript နှင့် ဘယ်လိုပေါင်းစပ်ရမည်ကို နားလည်ပါ။
   - ဝဘ်စွမ်းဆောင်ရည်နှင့် SEO အကောင်းဆုံးအလေ့အကျင့်များကို လေ့လာပါ။

**အတွေးအမြင်မေးခွန်းများ**:
- သင်တွေ့ရှိခဲ့သော ဖယ်ရှားထားသော HTML tag များက ဘာတွေလဲ၊ ဘာကြောင့် ဖယ်ရှားခဲ့သလဲ?
- HTML အင်္ဂါရပ်အသစ်များကို အနာဂတ်အတွက် အဆိုပြုထားသလဲ?
- Semantic HTML သည် ဝဘ်အနားယူမှုနှင့် SEO အတွက် ဘယ်လို အကျိုးသက်ရောက်မှုရှိသလဲ?

### ⚡ **နောက် ၅ မိနစ်အတွင်း သင်လုပ်နိုင်သော အရာများ**
- [ ] DevTools (F12) ကို ဖွင့်ပြီး သင့်အကြိုက်ဆုံး ဝဘ်ဆိုဒ်၏ HTML အဆောက်အအုံကို စစ်ဆေးပါ။
- [ ] `<h1>`, `<p>`, `<img>` tag များပါဝင်သော HTML ဖိုင်ရိုးရိုးကို ဖန်တီးပါ။
- [ ] W3C HTML Validator online ကို အသုံးပြု၍ သင့် HTML ကို အတည်ပြုပါ။
- [ ] `<!-- comment -->` ကို အသုံးပြု၍ HTML တွင် မှတ်ချက်ထည့်ပါ။

### 🎯 **ဤနာရီအတွင်း သင်အောင်မြင်နိုင်သော အရာများ**
- [ ] အတန်းပြီးဆုံး စမ်းမေးခွန်းကို ပြီးမြောက်ပြီး semantic HTML အယူအဆများကို ပြန်လည်သုံးသပ်ပါ။
- [ ] သင့်ကိုယ်တိုင်အကြောင်းကို ရှင်းလင်းသော HTML အဆောက်အအုံဖြင့် ဝဘ်စာမျက်နှာတစ်ခု ဖန်တီးပါ။
- [ ] ခေါင်းစဉ်အဆင့်များနှင့် စာသားပုံစံ tag များကို စမ်းသပ်ပါ။
- [ ] မီဒီယာပေါင်းစပ်မှုကို လေ့ကျင့်ရန် ပုံများနှင့် link များကို ထည့်ပါ။
- [ ] သင်မစမ်းသပ်ရသေးသော HTML5 အင်္ဂါရပ်များကို စုံစမ်းပါ။

### 📅 **သင့်ရဲ့ တစ်ပတ်တာ HTML ခရီး**
- [ ] semantic markup ဖြင့် terrarium project assignment ကို ပြီးမြောက်ပါ။
- [ ] ARIA label နှင့် role များကို အသုံးပြု၍ အနားယူမှုအဆင်ပြေသော ဝဘ်စာမျက်နှာတစ်ခု ဖန်တီးပါ။
- [ ] input type များစွာဖြင့် form ဖန်တီးမှုကို လေ့ကျင့်ပါ။
- [ ] localStorage သို့မဟုတ် geolocation ကဲ့သို့သော HTML5 API များကို စုံစမ်းပါ။
- [ ] responsive HTML ပုံစံများနှင့် mobile-first design ကို လေ့လာပါ။
- [ ] အခြား developer များ၏ HTML code ကို ပြန်လည်သုံးသပ်ပြီး အကောင်းဆုံးအလေ့အကျင့်များကို လေ့လာပါ။

### 🌟 **သင့်ရဲ့ တစ်လတာ ဝဘ်အခြေခံ**
- [ ] HTML ကျွမ်းကျင်မှုကို ပြသသော portfolio ဝဘ်ဆိုဒ်တစ်ခု ဖန်တီးပါ။
- [ ] Handlebars ကဲ့သို့သော framework ဖြင့် HTML templating ကို လေ့လာပါ။
- [ ] HTML documentation ကို တိုးတက်စေရန် open source project များတွင် ပါဝင်ပါ။
- [ ] custom elements ကဲ့သို့သော HTML အဆင့်မြင့်အယူအဆများကို ကျွမ်းကျင်ပါ။
- [ ] HTML ကို CSS framework များနှင့် JavaScript library များနှင့် ပေါင်းစပ်ပါ။
- [ ] HTML အခြေခံကို လေ့လာနေသူများကို အကြံပေးပါ။

## 🎯 HTML ကျွမ်းကျင်မှု အချိန်ဇယား

```mermaid
timeline
    title HTML Learning Progression
    
    section Foundation (5 minutes)
        Document Structure: DOCTYPE declaration
                         : HTML root element
                         : Head vs Body understanding
        
    section Metadata (10 minutes)
        Essential Meta Tags: Character encoding
                           : Viewport configuration
                           : Browser compatibility
        
    section Content Creation (15 minutes)
        Image Integration: Proper file paths
                         : Alt text importance
                         : Self-closing tags
        
    section Layout Organization (20 minutes)
        Container Strategy: Div elements for structure
                          : Class and ID naming
                          : Nested element hierarchy
        
    section Semantic Mastery (30 minutes)
        Meaningful Markup: Heading hierarchy
                         : Screen reader navigation
                         : Accessibility best practices
        
    section Advanced Concepts (1 hour)
        HTML5 Features: Modern semantic elements
                      : ARIA attributes
                      : Performance considerations
        
    section Professional Skills (1 week)
        Code Organization: File structure patterns
                         : Maintainable markup
                         : Team collaboration
        
    section Expert Level (1 month)
        Modern Web Standards: Progressive enhancement
                            : Cross-browser compatibility
                            : HTML specification updates
```

### 🛠️ HTML Toolkit အကျဉ်းချုပ်

ဤအတန်းကို ပြီးမြောက်ပြီးနောက် သင်သည်:
- **စာရွက်စည်းအဆောက်အအုံ**: DOCTYPE မှန်ကန်သော HTML5 အခြေခံအဆောက်အအုံ
- **Semantic Markup**: အနားယူမှုနှင့် SEO ကို တိုးတက်စေသော အဓိပ္ပါယ်ရှိသော tag များ
- **ပုံပေါင်းစပ်မှု**: ဖိုင်အဖွဲ့စည်းမှန်ကန်မှုနှင့် alt text အလေ့အကျင့်များ
- **Layout Containers**: ရည်ရွယ်ချက်ရှင်းလင်းသော class name များဖြင့် div များကို သုံးစွဲမှု
- **အနားယူမှုသတိထားမှု**: screen reader navigation ကို နားလည်မှု
- **ခေတ်မီစံနှုန်းများ**: ယခုပေါ် HTML5 အလေ့အကျင့်များနှင့် ဖယ်ရှားထားသော tag အကြောင်း
- **Project Foundation**: CSS အလှဆင်မှုနှင့် JavaScript interactivity အတွက် အခြေခံအဆောက်အအုံ

**နောက်တစ်ဆင့်များ**: သင့် HTML အဆောက်အအုံသည် CSS အလှဆင်မှုအတွက် ပြင်ဆင်ပြီးပါပြီ! သင်တည်ဆောက်ထားသော semantic foundation သည် နောက်အတန်းကို ပိုမိုလွယ်ကူစွာ နားလည်စေမည်။

## လုပ်ငန်းတာဝန်

[သင်၏ HTML ကို လေ့ကျင့်ပါ: Blog mockup တစ်ခု ဖန်တီးပါ](assignment.md)

---

**အကြောင်းကြားချက်**:  
ဤစာရွက်စာတမ်းကို AI ဘာသာပြန်ဝန်ဆောင်မှု [Co-op Translator](https://github.com/Azure/co-op-translator) ကို အသုံးပြု၍ ဘာသာပြန်ထားပါသည်။ ကျွန်ုပ်တို့သည် တိကျမှုအတွက် ကြိုးစားနေသော်လည်း အလိုအလျောက် ဘာသာပြန်မှုများတွင် အမှားများ သို့မဟုတ် မမှန်ကန်မှုများ ပါဝင်နိုင်သည်ကို သတိပြုပါ။ မူရင်းဘာသာစကားဖြင့် ရေးသားထားသော စာရွက်စာတမ်းကို အာဏာတရ အရင်းအမြစ်အဖြစ် သတ်မှတ်သင့်ပါသည်။ အရေးကြီးသော အချက်အလက်များအတွက် လူက ဘာသာပြန်မှုကို အသုံးပြုရန် အကြံပြုပါသည်။ ဤဘာသာပြန်မှုကို အသုံးပြုခြင်းမှ ဖြစ်ပေါ်လာသော အလွဲအမှားများ သို့မဟုတ် အနားယူမှုများအတွက် ကျွန်ုပ်တို့သည် တာဝန်မယူပါ။