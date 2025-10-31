<!--
CO_OP_TRANSLATOR_METADATA:
{
  "original_hash": "a6332a7bb4d0be3bfd24199c83993777",
  "translation_date": "2025-10-31T01:34:47+00:00",
  "source_file": "6-space-game/1-introduction/README.md",
  "language_code": "my"
}
-->
# အာကာသဂိမ်းတည်ဆောက်ခြင်း အပိုင်း ၁: အကျဉ်းချုပ်

```mermaid
journey
    title Your Game Development Journey
    section Foundation
      Learn game architecture: 3: Student
      Understand inheritance: 4: Student
      Explore composition: 4: Student
    section Communication
      Build pub/sub system: 4: Student
      Design event flow: 5: Student
      Connect components: 5: Student
    section Application
      Create game objects: 5: Student
      Implement patterns: 5: Student
      Plan game structure: 5: Student
```

![Space game animation showing gameplay](../../../../6-space-game/images/pewpew.gif)

NASA ရဲ့မစ်ရှင်ထိန်းချုပ်မှုက အာကာသပျံသန်းမှုအတွင်းစနစ်များစွာကို ညှိနှိုင်းသလိုပဲ၊ အစီအစဉ်ရဲ့အပိုင်းအစများကိုချောမွေ့စွာအလုပ်လုပ်စေတဲ့အတိုင်းပြုလုပ်ထားတဲ့ အာကာသဂိမ်းတစ်ခုကိုတည်ဆောက်မယ်။ သင်ကစားနိုင်တဲ့အရာတစ်ခုကိုဖန်တီးရင်း၊ ဘယ်လို software project မဆို အသုံးဝင်တဲ့ အခြေခံ programming အယူအဆများကို သင်ယူနိုင်မယ်။

code ကိုစီမံခန့်ခွဲဖို့အတွက် အခြေခံနည်းလမ်းနှစ်ခုဖြစ်တဲ့ inheritance နဲ့ composition ကိုလေ့လာမယ်။ ဒါတွေက သာမန်အယူအဆတွေမဟုတ်ဘဲ video game ကနေ banking system အထိ အားလုံးကို အလုပ်လုပ်စေတဲ့ pattern တွေပါ။ spacecraft တွေမှာ အသုံးပြုတဲ့ communcation network လိုပဲ pub/sub လို့ခေါ်တဲ့ communcation system ကိုလည်း implement လုပ်မယ်။ ဒါက အပိုင်းအစတွေကို dependency မရှိဘဲ အချက်အလက်တွေကိုမျှဝေစေမှာပါ။

ဒီ series ရဲ့အဆုံးမှာ သင်ဟာ game တွေ၊ web application တွေ၊ ဒါမှမဟုတ် software system များကို scale လုပ်နိုင်ပြီး တိုးတက်အောင်လုပ်နိုင်တဲ့ application တွေကိုဘယ်လိုတည်ဆောက်ရမယ်ဆိုတာနားလည်နိုင်ပါလိမ့်မယ်။

```mermaid
mindmap
  root((Game Architecture))
    Object Organization
      Inheritance
      Composition
      Class Hierarchies
      Behavior Mixing
    Communication Patterns
      Pub/Sub System
      Event Emitters
      Message Passing
      Loose Coupling
    Game Objects
      Properties (x, y)
      Behaviors (move, collide)
      Lifecycle Management
      State Management
    Design Patterns
      Factory Functions
      Observer Pattern
      Component System
      Event-Driven Architecture
    Scalability
      Modular Design
      Maintainable Code
      Testing Strategies
      Performance Optimization
```

## မိန့်ခွန်းမတိုင်မီ စမ်းမေးခွန်း

[Pre-lecture quiz](https://ff-quizzes.netlify.app/web/quiz/29)

## Game Development မှာ Inheritance နဲ့ Composition

Project တွေက ပိုမိုရှုပ်ထွေးလာတာနဲ့အမျှ code စီမံခန့်ခွဲမှုက အရေးကြီးလာပါတယ်။ ရိုးရှင်းတဲ့ script တစ်ခုက structure မရှိရင် maintain လုပ်ဖို့ခက်ခဲလာနိုင်ပါတယ်။ Apollo mission တွေက အစိတ်အပိုင်းထောင်ပေါင်းများစွာကို ညှိနှိုင်းခဲ့သလိုပဲ။

code ကိုစီမံခန့်ခွဲဖို့အတွက် အခြေခံနည်းလမ်းနှစ်ခုကိုလေ့လာမယ်။ တစ်ခုချင်းစီမှာ အားသာချက်တွေရှိပြီး အခြေအနေအမျိုးမျိုးအတွက် သင့်တော်တဲ့နည်းလမ်းကိုရွေးချယ်နိုင်ဖို့နားလည်မှုရရှိစေပါတယ်။ hero တွေ၊ ရန်သူတွေ၊ power-up တွေ၊ အခြား object တွေက အကျိုးရှိစွာ interaction လုပ်နိုင်ဖို့အတွက် ဒီအယူအဆတွေကို space game မှာပြသမယ်။

✅ အတော်လေးကျော်ကြားတဲ့ programming စာအုပ်တစ်အုပ်က [design patterns](https://en.wikipedia.org/wiki/Design_Patterns) နဲ့ပတ်သက်ပါတယ်။

Game တစ်ခုမှာ `game objects` တွေရှိပါတယ်။ Game world ကိုဖြည့်စွက်ထားတဲ့ interactive element တွေပါ။ Hero တွေ၊ ရန်သူတွေ၊ power-up တွေ၊ visual effect တွေက game object တွေပါ။ Screen coordinate တွေမှာ `x` နဲ့ `y` value တွေသုံးပြီး point တွေကို plot လုပ်သလိုပဲ။

ဒီ object တွေက visual အနေနဲ့ကွဲပြားနေသော်လည်း အခြေခံအပြုအမူတွေကိုမျှဝေတတ်ပါတယ်။

- **တစ်နေရာမှာရှိတယ်** – Object တစ်ခုစီမှာ x နဲ့ y coordinate တွေရှိပြီး game က ဘယ်မှာ draw လုပ်ရမယ်ဆိုတာသိတယ်
- **အများစုကရွေ့လျားနိုင်တယ်** – Hero တွေပြေးတယ်၊ ရန်သူတွေလိုက်တယ်၊ bullet တွေ screen ပေါ်မှာပျံတယ်
- **သက်တမ်းရှိတယ်** – တချို့ကအမြဲတမ်းရှိတယ်၊ တချို့ (ဥပမာ-ပေါက်ကွဲမှု) က အချိန်တိုအတွင်းပေါ်လာပြီးပျောက်သွားတယ်
- **တုံ့ပြန်တယ်** – Collision ဖြစ်တဲ့အခါ power-up တွေကိုစုဆောင်းတယ်၊ health bar တွေ update လုပ်တယ်

✅ Pac-Man လို game တစ်ခုကိုစဉ်းစားပါ။ ဒီ game မှာ object type လေးခုကိုသတ်မှတ်နိုင်မလား?

```mermaid
classDiagram
    class GameObject {
        +x: number
        +y: number
        +type: string
        +exists_somewhere()
    }
    
    class MovableObject {
        +moveTo(x, y)
        +can_move_around()
    }
    
    class TemporaryObject {
        +lifespan: number
        +has_lifespan()
    }
    
    class InteractiveObject {
        +onCollision()
        +reacts_to_stuff()
    }
    
    GameObject <|-- MovableObject
    GameObject <|-- TemporaryObject
    GameObject <|-- InteractiveObject
    
    MovableObject <|-- Hero
    MovableObject <|-- Enemy
    MovableObject <|-- Bullet
    
    TemporaryObject <|-- PowerUp
    TemporaryObject <|-- Explosion
    
    InteractiveObject <|-- Collectible
    InteractiveObject <|-- Obstacle
```

### အပြုအမူကို Code မှာဖော်ပြခြင်း

Game object တွေမျှဝေတဲ့အပြုအမူတွေကိုနားလည်ပြီးရင်၊ JavaScript မှာဒီအပြုအမူတွေကိုဘယ်လို implement လုပ်မယ်ဆိုတာလေ့လာကြမယ်။ Object အပြုအမူကို class တွေသို့မဟုတ် individual object တွေမှာ method တွေတပ်ဆင်ပြီးဖော်ပြနိုင်ပြီး၊ ရွေးချယ်စရာအနည်းအများရှိပါတယ်။

**Class-Based Approach**

Class တွေနဲ့ inheritance က game object တွေကိုစီမံခန့်ခွဲဖို့ structured approach တစ်ခုပေးပါတယ်။ Carl Linnaeus ရဲ့ taxonomic classification system လိုပဲ၊ common property တွေပါဝင်တဲ့ base class တစ်ခုနဲ့စပြီး၊ အထူးပြုစွမ်းရည်တွေကိုထည့်သွင်းထားတဲ့ specialized class တွေကိုဖန်တီးပါတယ်။

✅ Inheritance က အရေးကြီးတဲ့အယူအဆတစ်ခုပါ။ [MDN ရဲ့ inheritance](https://developer.mozilla.org/docs/Web/JavaScript/Inheritance_and_the_prototype_chain) ဆောင်းပါးကိုပိုမိုလေ့လာပါ။

Class တွေနဲ့ inheritance ကိုသုံးပြီး game object တွေကိုဘယ်လို implement လုပ်မယ်ဆိုတာကဒီလိုပါ:

```javascript
// Step 1: Create the base GameObject class
class GameObject {
  constructor(x, y, type) {
    this.x = x;
    this.y = y;
    this.type = type;
  }
}
```

**Step by step ဖြေရှင်းခြင်း:**
- Game object တစ်ခုစီအတွက် base template တစ်ခုဖန်တီးနေပါတယ်
- Constructor က object ရဲ့နေရာ (`x`, `y`) နဲ့အမျိုးအစားကိုသိမ်းဆည်းပါတယ်
- ဒီဟာက game object တွေကိုတည်ဆောက်ဖို့အခြေခံအဆောက်အအုံဖြစ်လာပါတယ်

```javascript
// Step 2: Add movement capability through inheritance
class Movable extends GameObject {
  constructor(x, y, type) {
    super(x, y, type); // Call parent constructor
  }

  // Add the ability to move to a new position
  moveTo(x, y) {
    this.x = x;
    this.y = y;
  }
}
```

**အထက်ပါ code မှာ:**
- GameObject class ကို **extend** လုပ်ပြီးရွေ့လျားနိုင်စွမ်းထည့်သွင်းထားပါတယ်
- Parent constructor ကို `super()` သုံးပြီး inherited property တွေကို initialize လုပ်ထားပါတယ်
- Object ရဲ့နေရာကို update လုပ်တဲ့ `moveTo()` method ကို **add** လုပ်ထားပါတယ်

```javascript
// Step 3: Create specific game object types
class Hero extends Movable {
  constructor(x, y) {
    super(x, y, 'Hero'); // Set type automatically
  }
}

class Tree extends GameObject {
  constructor(x, y) {
    super(x, y, 'Tree'); // Trees don't need movement
  }
}

// Step 4: Use your game objects
const hero = new Hero(0, 0);
hero.moveTo(5, 5); // Hero can move!

const tree = new Tree(10, 15);
// tree.moveTo() would cause an error - trees can't move
```

**ဒီအယူအဆတွေကိုနားလည်ခြင်း:**
- **အထူးပြု object type တွေကိုဖန်တီး**ပြီး သင့်တော်တဲ့အပြုအမူတွေကို inheritance လုပ်ထားပါတယ်
- **Inheritance က feature တွေကိုရွေးချယ်ပြီးထည့်သွင်းနိုင်စွမ်းကိုပြသ**ပါတယ်
- **Hero တွေရွေ့လျားနိုင်ပြီး သစ်ပင်တွေ stationary ဖြစ်နေတဲ့အခြေအနေကိုပြသ**ပါတယ်
- **Class hierarchy က မသင့်တော်တဲ့အပြုအမူတွေကိုကာကွယ်**ပါတယ်

✅ Pac-Man hero (ဥပမာ- Inky, Pinky, Blinky) ကို JavaScript မှာဘယ်လိုရေးမယ်ဆိုတာကိုပြန်စဉ်းစားပါ။

**Composition Approach**

Composition က modular design philosophy ကိုလိုက်နာပါတယ်။ Spacecraft တွေကို engineer တွေက interchangeable component တွေနဲ့ဒီဇိုင်းဆွဲသလိုပဲ၊ parent class ကို inheritance လုပ်တာမဟုတ်ဘဲ၊ specific behavior တွေကိုပေါင်းစပ်ပြီး object တွေကိုလိုအပ်တဲ့ functionality တွေကိုပေးပါတယ်။ ဒီနည်းလမ်းက flexibility ပိုမိုပေးပြီး rigid hierarchical constraint တွေမရှိပါဘူး။

```javascript
// Step 1: Create base behavior objects
const gameObject = {
  x: 0,
  y: 0,
  type: ''
};

const movable = {
  moveTo(x, y) {
    this.x = x;
    this.y = y;
  }
};
```

**ဒီ code ကဘာလုပ်သလဲဆိုရင်:**
- Position နဲ့ type property တွေပါဝင်တဲ့ base `gameObject` ကို **define** လုပ်ထားပါတယ်
- Movement functionality ပါဝင်တဲ့ `movable` behavior object ကို **create** လုပ်ထားပါတယ်
- Position data နဲ့ movement logic ကို **separate** လုပ်ထားပါတယ်

```javascript
// Step 2: Compose objects by combining behaviors
const movableObject = { ...gameObject, ...movable };

// Step 3: Create factory functions for different object types
function createHero(x, y) {
  return {
    ...movableObject,
    x,
    y,
    type: 'Hero'
  };
}

function createStatic(x, y, type) {
  return {
    ...gameObject,
    x,
    y,
    type
  };
}
```

**အထက်ပါ code မှာ:**
- Base object property တွေကို movement behavior နဲ့ **combine** လုပ်ထားပါတယ်
- Customized object တွေကို return လုပ်တဲ့ factory function တွေကို **create** လုပ်ထားပါတယ်
- Rigid class hierarchy မရှိဘဲ flexible object creation ကို **enable** လုပ်ထားပါတယ်
- Object တွေကိုလိုအပ်တဲ့အပြုအမူတွေကို **ပေးထားပါတယ်**

```javascript
// Step 4: Create and use your composed objects
const hero = createHero(10, 10);
hero.moveTo(5, 5); // Works perfectly!

const tree = createStatic(0, 0, 'Tree');
// tree.moveTo() is undefined - no movement behavior was composed
```

**သတိထားရမယ့်အချက်တွေ:**
- Object တွေကို inheritance လုပ်တာမဟုတ်ဘဲ behavior တွေကို **compose** လုပ်ထားပါတယ်
- Rigid inheritance hierarchy တွေထက် **ပိုမို flexible** ဖြစ်စေပါတယ်
- Object တွေကိုလိုအပ်တဲ့ feature တွေကို **ပေးနိုင်စွမ်းရှိပါတယ်**
- Object combination ကိုသန့်ရှင်းစွာလုပ်နိုင်ဖို့ modern JavaScript spread syntax ကို **အသုံးပြု**ထားပါတယ်
```

**Which Pattern Should You Choose?**

**Which Pattern Should You Choose?**

```mermaid
quadrantChart
    title Code Organization Patterns
    x-axis Simple --> Complex
    y-axis Rigid --> Flexible
    quadrant-1 Advanced Composition
    quadrant-2 Hybrid Approaches
    quadrant-3 Basic Inheritance
    quadrant-4 Modern Composition
    
    Class Inheritance: [0.3, 0.2]
    Interface Implementation: [0.6, 0.4]
    Mixin Patterns: [0.7, 0.7]
    Pure Composition: [0.8, 0.9]
    Factory Functions: [0.5, 0.8]
    Prototype Chain: [0.4, 0.3]
```

> 💡 **Pro Tip**: Modern JavaScript development မှာ pattern နှစ်ခုစလုံးအသုံးပြုနိုင်ပါတယ်။ Hierarchy တွေကိုရှင်းလင်းစွာသတ်မှတ်ထားတဲ့အခါမှာ class တွေကအထူးသင့်တော်ပြီး၊ composition က maximum flexibility လိုအပ်တဲ့အခါမှာအထူးသင့်တော်ပါတယ်။
> 
**Pattern တစ်ခုချင်းစီကိုဘယ်အခါအသုံးပြုမလဲ:**
- **Inheritance ကိုရွေးချယ်ပါ** "is-a" relationship ရှိတဲ့အခါ (ဥပမာ- Hero *is-a* Movable object)
- **Composition ကိုရွေးချယ်ပါ** "has-a" relationship ရှိတဲ့အခါ (ဥပမာ- Hero *has* movement abilities)
- **Team ရဲ့နှစ်သက်မှုနဲ့ project လိုအပ်ချက်တွေကိုစဉ်းစားပါ**
- **Application တစ်ခုမှာ pattern နှစ်ခုစလုံးကိုပေါင်းစပ်အသုံးပြုနိုင်ပါတယ်**

### 🔄 **ပညာရေးဆိုင်ရာစစ်ဆေးမှု**
**Object Organization နားလည်မှု**: Communication pattern တွေကိုလေ့လာမယ့်အခါ မိမိကိုယ်ကိုစစ်ဆေးပါ:
- ✅ Inheritance နဲ့ composition ရဲ့ကွာခြားချက်ကိုရှင်းပြနိုင်ပါသလား
- ✅ Class တွေကို factory function တွေနဲ့ဘယ်အခါအသုံးပြုမယ်ဆိုတာသတ်မှတ်နိုင်ပါသလား
- ✅ Inheritance မှာ `super()` keyword ရဲ့အလုပ်လုပ်ပုံကိုနားလည်ပါသလား
- ✅ Game development အတွက် pattern တစ်ခုချင်းစီရဲ့အားသာချက်တွေကိုသိပါသလား

**Quick Self-Test**: Flying Enemy တစ်ခုကိုရွေ့လျားနိုင်ပြီး ပျံနိုင်စွမ်းရှိအောင်ဘယ်လိုဖန်တီးမယ်ဆိုတာစဉ်းစားပါ။
- **Inheritance approach**: `class FlyingEnemy extends Movable`
- **Composition approach**: `{ ...movable, ...flyable, ...gameObject }`

**အမှန်တကယ်ဆက်နွှယ်မှု**: ဒီ pattern တွေကနေရာအများကြီးမှာတွေ့ရပါတယ်:
- **React Component**: Props (composition) vs class inheritance
- **Game Engine**: Entity-component system တွေက composition ကိုအသုံးပြုတယ်
- **Mobile App**: UI framework တွေက often inheritance hierarchy တွေကိုအသုံးပြုတယ်

## Communication Pattern: Pub/Sub System

Application တွေရှုပ်ထွေးလာတာနဲ့အမျှ component တွေကြား communcation ကိုစီမံခန့်ခွဲဖို့အခက်အခဲရှိလာပါတယ်။ Publish-subscribe pattern (pub/sub) က radio broadcasting principle တွေလိုပဲ ဒီပြဿနာကိုဖြေရှင်းပေးပါတယ် – transmitter တစ်ခုက receiver အများအပြားကိုသိမနေဘဲရောက်နိုင်ပါတယ်။

Hero တစ်ယောက်ဒဏ်ရာရတဲ့အခါမှာဘာတွေဖြစ်မလဲဆိုရင် – health bar update လုပ်တယ်၊ အသံထွက်တယ်၊ visual feedback ပေါ်တယ်။ Hero object ကိုဒီ system တွေနဲ့တိုက်ရိုက်ချိတ်ဆက်မထားဘဲ၊ pub/sub က "damage taken" message ကို broadcast လုပ်နိုင်စေပါတယ်။ တုံ့ပြန်ဖို့လိုအပ်တဲ့ system တစ်ခုခုက message type ကို subscribe လုပ်ပြီးလိုအပ်တဲ့အတိုင်းတုံ့ပြန်နိုင်ပါတယ်။

✅ **Pub/Sub** ဆိုတာ 'publish-subscribe' ကိုဆိုလိုပါတယ်

```mermaid
flowchart TD
    A[Hero Takes Damage] --> B[Publish: HERO_DAMAGED]
    B --> C[Event System]
    
    C --> D[Health Bar Subscriber]
    C --> E[Sound System Subscriber]
    C --> F[Visual Effects Subscriber]
    C --> G[Achievement System Subscriber]
    
    D --> H[Update Health Display]
    E --> I[Play Damage Sound]
    F --> J[Show Red Flash]
    G --> K[Check Survival Achievements]
    
    style A fill:#ffebee
    style B fill:#e1f5fe
    style C fill:#e8f5e8
    style H fill:#fff3e0
    style I fill:#fff3e0
    style J fill:#fff3e0
    style K fill:#fff3e0
```

### Pub/Sub Architecture ကိုနားလည်ခြင်း

Pub/sub pattern က application ရဲ့အပိုင်းအစတွေကို တိုက်ရိုက်ချိတ်ဆက်မှုမရှိဘဲ အလုပ်လုပ်နိုင်စေပါတယ်။ ဒီ separation က code ကို maintain လုပ်ဖို့၊ စမ်းသပ်ဖို့၊ ပြင်ဆင်ဖို့ပိုမိုလွယ်ကူစေပါတယ်။

**Pub/Sub ရဲ့အဓိကအပိုင်းတွေ:**
- **Message** – `'PLAYER_SCORED'` လိုပုံစံ message label တွေ (အခြားအချက်အလက်တွေနဲ့အတူ)
- **Publisher** – "တစ်ခုခုဖြစ်ပြီ!" လို့ကြေငြာတဲ့ object တွေ
- **Subscriber** – "ဒီ event ကိုဂရုစိုက်တယ်" လို့ပြောပြီးဖြစ်ရပ်တစ်ခုကိုတုံ့ပြန်တဲ့ object တွေ
- **Event System** – Message တွေကို listener တွေထံပို့ပေးတဲ့ intermediary

### Event System တစ်ခုတည်ဆောက်ခြင်း

ဒီအယူအဆတွေကိုပြသဖို့ simple event system တစ်ခုကိုတည်ဆောက်ကြမယ်:

```javascript
// Step 1: Create the EventEmitter class
class EventEmitter {
  constructor() {
    this.listeners = {}; // Store all event listeners
  }
  
  // Register a listener for a specific message type
  on(message, listener) {
    if (!this.listeners[message]) {
      this.listeners[message] = [];
    }
    this.listeners[message].push(listener);
  }
  
  // Send a message to all registered listeners
  emit(message, payload = null) {
    if (this.listeners[message]) {
      this.listeners[message].forEach(listener => {
        listener(message, payload);
      });
    }
  }
}
```

**ဒီမှာဖြစ်ပျက်တာတွေကိုရှင်းပြခြင်း:**
- **Simple class** ကိုအသုံးပြုပြီး central event management system တစ်ခုဖန်တီးထားပါတယ်
- Listener တွေကို message type အလိုက် object မှာ **store** လုပ်ထားပါတယ်
- `on()` method ကိုအသုံးပြုပြီး listener အသစ်တွေကို **register** လုပ်ထားပါတယ်
- Message တွေကို listener တွေထံ **broadcast** လုပ်ပါတယ်
- Optional data payload တွေကို support လုပ်ပြီးသက်ဆိုင်တဲ့အချက်အလက်တွေကိုပေးနိုင်ပါတယ်

### အားလုံးကိုပေါင်းစပ်ခြင်း: အကဲဖြတ်နိုင်တဲ့ဥပမာ

အခုတော့ဒီ pattern ရဲ့ clean နဲ့ flexible ဖြစ်စွမ်းကိုပြသတဲ့ simple movement system တစ်ခုကိုတည်ဆောက်ကြမယ်:

```javascript
// Step 1: Define your message types
const Messages = {
  HERO_MOVE_LEFT: 'HERO_MOVE_LEFT',
  HERO_MOVE_RIGHT: 'HERO_MOVE_RIGHT',
  ENEMY_SPOTTED: 'ENEMY_SPOTTED'
};

// Step 2: Create your event system and game objects
const eventEmitter = new EventEmitter();
const hero = createHero(0, 0);
```

**ဒီ code ကဘာလုပ်သလဲဆိုရင်:**
- Message name တွေမှာ typo မဖြစ်စေဖို့ constant object တစ်ခုကို **define** လုပ်ထားပါတယ်
- Communication အားလုံးကို handle လုပ်တဲ့ event emitter instance တစ်ခုကို **create** လုပ်ထားပါတယ်
- Hero object ကို starting position မှာ **initialize** လုပ်ထားပါတယ်

```javascript
// Step 3: Set up event listeners (subscribers)
eventEmitter.on(Messages.HERO_MOVE_LEFT, () => {
  hero.moveTo(hero.x - 5, hero.y);
  console.log(`Hero moved to position: ${hero.x}, ${hero.y}`);
});

eventEmitter.on(Messages.HERO_MOVE_RIGHT, () => {
  hero.moveTo(hero.x + 5, hero.y);
  console.log(`Hero moved to position: ${hero.x}, ${hero.y}`);
});
```

**အထက်ပါ code မှာ:**
- Movement message တွေကိုတုံ့ပြန်ဖို့ event listener တွေကို **register** လုပ်ထားပါတယ်
- Movement direction အရ hero ရဲ့နေရာကို update လုပ်ထားပါတယ်
- Hero ရဲ့နေရာပြောင်းလဲမှုတွေကို track လုပ်ဖို့ console logging ကို **add** လုပ်ထားပါတယ်
- Movement logic ကို input handling ကနေ **separate** လုပ်ထားပါတယ်

```javascript
// Step 4: Connect keyboard input to events (publishers)
window.addEventListener('keydown', (event) => {
  switch(event.key) {
    case 'ArrowLeft':
      eventEmitter.emit(Messages.HERO_MOVE_LEFT);
      break;
    case 'ArrowRight':
      eventEmitter.emit(Messages.HERO_MOVE_RIGHT);
      break;
  }
});
```

**ဒီအယူအဆတွေကိုနားလည်ခြင်း:**
- Keyboard input ကို game event တွေနဲ့ tight coupling မရှိဘဲ **connect** လုပ်ထားပါတယ်
- Input system က game object တွေနဲ့တိုက်ရိုက်မချိတ်ဆက်ဘဲ communcation လုပ်နိုင်စေပါတယ်
- Keyboard event တွေကို response လုပ်တဲ့ system အများအပြားကို **enable** လုပ်ထားပါတယ်
- Key binding တွေကိုပြောင်းလဲဖို့သို့မဟုတ် input method အသစ်တွေထည့်သွင်းဖို့လွယ်ကူစေပါတယ်

```mermaid
sequenceDiagram
    participant User
    participant Keyboard
    participant EventEmitter
    participant Hero
    participant SoundSystem
    participant Camera
    
    User->>Keyboard: Presses ArrowLeft
    Keyboard->>EventEmitter: emit('HERO_MOVE_LEFT')
    EventEmitter->>Hero: Move left 5 pixels
    EventEmitter->>SoundSystem: Play footstep sound
    EventEmitter->>Camera: Follow hero
    
    Hero->>Hero: Update position
    SoundSystem->>SoundSystem: Play audio
    Camera->>Camera: Adjust viewport
```

> 💡 **Pro Tip**: ဒီ pattern ရဲ့အလှတရားက flexibility ပါ! Sound effect, screen shake, particle effect တွေကို event listener အသစ်တွေထည့်သွင်းရုံနဲ့အလွယ်တကူထည့်နိုင်ပါတယ် – ရှိပြီးသား keyboard သို့မဟုတ် movement code ကိုပြောင်းလဲစရာမလိုပါဘူး။
> 
**ဒီနည်းလမ်းကိုသင်ကြိုက်မယ့်အကြောင်းအရင်း:**
- Feature အသစ်တွေထည့်သွင်းဖို့အလွန်လွယ်ကူပါတယ် – သင့်အကြိုက် event တွေကိုသာနားထောင်ပါ
- Event တစ်ခုကို response လုပ်တဲ့ system အများအပြားရှိနိုင်ပြီး တစ်ခုနဲ့တစ်ခုမထိခိုက်ပါ
-
pub-sub ပုံစံသည်ဂိမ်းအဆောက်အအုံကိုတိုးတက်စေသည့်နည်းလမ်းများကိုစဉ်းစားပါ။ အဖြစ်အပျက်များကိုထုတ်လွှင့်သင့်သောအစိတ်အပိုင်းများနှင့်စနစ်သည်ဘယ်လိုတုံ့ပြန်သင့်သည်ကိုသတ်မှတ်ပါ။ ဂိမ်းအကြံဉာဏ်တစ်ခုကိုဒီဇိုင်းဆွဲပြီး၎င်း၏အစိတ်အပိုင်းများအကြားဆက်သွယ်မှုပုံစံများကိုမြေပုံဆွဲပါ။

## သင်ခန်းစာပြီးဆုံးပြီးနောက်မေးခွန်းများ

[Post-lecture quiz](https://ff-quizzes.netlify.app/web/quiz/30)

## ပြန်လည်သုံးသပ်ခြင်းနှင့်ကိုယ်တိုင်လေ့လာခြင်း

Pub/Sub အကြောင်းကိုပိုမိုလေ့လာရန် [ဒီမှာဖတ်ရှုပါ](https://docs.microsoft.com/azure/architecture/patterns/publisher-subscriber/?WT.mc_id=academic-77807-sagibbon)။

### ⚡ **နောက် ၅ မိနစ်အတွင်းလုပ်နိုင်သောအရာများ**
- [ ] HTML5 ဂိမ်းတစ်ခုကိုအွန်လိုင်းတွင်ဖွင့်ပြီး DevTools အသုံးပြု၍၎င်း၏ကုဒ်ကိုကြည့်ရှုပါ
- [ ] HTML5 Canvas element တစ်ခုဖန်တီးပြီးပုံအခြေခံပုံတစ်ခုဆွဲပါ
- [ ] `setInterval` ကိုအသုံးပြု၍ animation loop အခြေခံတစ်ခုဖန်တီးကြည့်ပါ
- [ ] Canvas API documentation ကိုလေ့လာပြီးဆွဲခြင်းနည်းလမ်းတစ်ခုကိုစမ်းကြည့်ပါ

### 🎯 **ဒီတစ်နာရီအတွင်းအောင်မြင်နိုင်သောအရာများ**
- [ ] သင်ခန်းစာပြီးဆုံးပြီးနောက်မေးခွန်းကိုပြီးစီးပြီးဂိမ်းဖွံ့ဖြိုးရေးအကြောင်းအရာများကိုနားလည်ပါ
- [ ] HTML, CSS, JavaScript ဖိုင်များဖြင့်ဂိမ်းပရောဂျက်ဖွဲ့စည်းမှုကိုစတင်ပါ
- [ ] အမြဲတမ်း update နှင့် render လုပ်သောဂိမ်း loop အခြေခံတစ်ခုဖန်တီးပါ
- [ ] Canvas ပေါ်တွင်ဂိမ်း sprites ပထမဆုံးကိုဆွဲပါ
- [ ] ပုံများနှင့်အသံများအတွက် asset loading အခြေခံကိုအကောင်အထည်ဖော်ပါ

### 📅 **သင်၏တစ်ပတ်တာဂိမ်းဖန်တီးမှု**
- [ ] စီစဉ်ထားသောအင်္ဂါရပ်များအားလုံးပါဝင်သော space game အပြည့်အစုံကိုပြီးစီးပါ
- [ ] ရုပ်ပုံများ၊ အသံအကျိုးသက်ရောက်မှုများနှင့် animation များကိုချောမွေ့စွာထည့်ပါ
- [ ] ဂိမ်းအခြေအနေများ (start screen, gameplay, game over) ကိုအကောင်အထည်ဖော်ပါ
- [ ] အမှတ်ပေးစနစ်နှင့်ကစားသူတိုးတက်မှုကိုခြေရာခံပါ
- [ ] သင့်ဂိမ်းကိုစက်ပစ္စည်းအမျိုးမျိုးတွင်အသုံးပြုနိုင်ရန်နှင့်ရယူနိုင်ရန်ပြုလုပ်ပါ
- [ ] သင့်ဂိမ်းကိုအွန်လိုင်းတွင်မျှဝေပြီးကစားသူများထံမှတုံ့ပြန်မှုရယူပါ

### 🌟 **သင်၏တစ်လတာဂိမ်းဖွံ့ဖြိုးတိုးတက်မှု**
- [ ] အမျိုးအစားနှင့်စနစ်များကွဲပြားသောဂိမ်းများစွာကိုဖန်တီးပါ
- [ ] Phaser သို့မဟုတ် Three.js ကဲ့သို့သောဂိမ်းဖွံ့ဖြိုးရေး framework တစ်ခုကိုလေ့လာပါ
- [ ] open source ဂိမ်းဖွံ့ဖြိုးရေးပရောဂျက်များတွင်ပါဝင်ပါ
- [ ] ဂိမ်း programming ပုံစံများနှင့် optimization အဆင့်မြင့်ကိုကျွမ်းကျင်ပါ
- [ ] သင့်ဂိမ်းဖွံ့ဖြိုးရေးကျွမ်းကျင်မှုကိုပြသသော portfolio တစ်ခုဖန်တီးပါ
- [ ] ဂိမ်းဖွံ့ဖြိုးရေးနှင့် interactive media ကိုစိတ်ဝင်စားသူများကိုလမ်းညွှန်ပါ

## 🎯 သင်၏ဂိမ်းဖွံ့ဖြိုးရေးကျွမ်းကျင်မှုအချိန်ဇယား

```mermaid
timeline
    title Game Architecture Learning Progression
    
    section Object Patterns (20 minutes)
        Code Organization: Class inheritance
                         : Composition patterns
                         : Factory functions
                         : Behavior mixing
        
    section Communication Systems (25 minutes)
        Event Architecture: Pub/Sub implementation
                          : Message design
                          : Event emitters
                          : Loose coupling
        
    section Game Object Design (30 minutes)
        Entity Systems: Property management
                      : Behavior composition
                      : State handling
                      : Lifecycle management
        
    section Architecture Patterns (35 minutes)
        System Design: Component systems
                     : Observer pattern
                     : Command pattern
                     : State machines
        
    section Advanced Concepts (45 minutes)
        Scalable Architecture: Performance optimization
                             : Memory management
                             : Modular design
                             : Testing strategies
        
    section Game Engine Concepts (1 week)
        Professional Development: Scene graphs
                                 : Asset management
                                 : Rendering pipelines
                                 : Physics integration
        
    section Framework Mastery (2 weeks)
        Modern Game Development: React game patterns
                               : Canvas optimization
                               : WebGL basics
                               : PWA games
        
    section Industry Practices (1 month)
        Professional Skills: Team collaboration
                           : Code reviews
                           : Game design patterns
                           : Performance profiling
```

### 🛠️ သင်၏ဂိမ်းအဆောက်အအုံ Toolkit အကျဉ်းချုပ်

ဒီသင်ခန်းစာပြီးဆုံးပြီးနောက် သင်မှာရှိသည်မှာ:
- **Design Pattern ကျွမ်းကျင်မှု**: inheritance နှင့် composition အားသာချက်များနှင့်အားနည်းချက်များကိုနားလည်ခြင်း
- **Event-Driven Architecture**: scalable communication အတွက် pub/sub အကောင်အထည်ဖော်ခြင်း
- **Object-Oriented Design**: Class hierarchies နှင့် behavior composition
- **Modern JavaScript**: Factory functions, spread syntax, နှင့် ES6+ ပုံစံများ
- **Scalable Architecture**: Loose coupling နှင့် modular design principles
- **Game Development Foundation**: Entity systems နှင့် component patterns
- **Professional Patterns**: ကုဒ်စီစဉ်မှုအတွက်စက်မှုလုပ်ငန်းစံနမူနာများ

**အမှန်တကယ်အသုံးချမှုများ**: ဒီပုံစံများသည်တိုက်ရိုက်အသုံးချနိုင်သည်:
- **Frontend Frameworks**: React/Vue component architecture နှင့် state management
- **Backend Services**: Microservice communication နှင့် event-driven systems
- **Mobile Development**: iOS/Android app architecture နှင့် notification systems
- **Game Engines**: Unity, Unreal, နှင့် web-based game development
- **Enterprise Software**: Event sourcing နှင့် distributed system design
- **API Design**: RESTful services နှင့် real-time communication

**ကျွမ်းကျင်မှုများရရှိသည်**: သင်အခု:
- **Design**: အဆင့်မြင့် software architectures ကိုစီမံနိုင်သည်
- **Implement**: အဆင့်မြင့် interactions ကိုကိုင်တွယ်နိုင်သော event-driven systems ကိုအကောင်အထည်ဖော်နိုင်သည်
- **Choose**: အခြေအနေအမျိုးမျိုးအတွက် code organization strategies ကိုရွေးချယ်နိုင်သည်
- **Debug**: Loose coupling systems ကိုထိရောက်စွာပြုပြင်နိုင်သည်
- **Communicate**: စက်မှုလုပ်ငန်းစံနမူနာများကိုအသုံးပြု၍နည်းပညာဆိုင်ရာဆုံးဖြတ်ချက်များကိုဆွေးနွေးနိုင်သည်

**နောက်တစ်ဆင့်**: ဒီပုံစံများကိုအမှန်တကယ်ဂိမ်းတွင်အကောင်အထည်ဖော်ရန်၊ ဂိမ်းဖွံ့ဖြိုးရေးအဆင့်မြင့်အကြောင်းအရာများကိုလေ့လာရန်၊ သို့မဟုတ် web applications တွင်ဒီ architectural concepts များကိုအသုံးချရန်သင့်အဆင့်ရောက်နေပြီ!

🌟 **Achievement Unlocked**: သင်သည်ရိုးရှင်းသောဂိမ်းများမှစ၍ အဆင့်မြင့် enterprise systems များအထိအားလုံးကိုပါဝင်စွမ်းဆောင်စေသော software architecture patterns အခြေခံကျွမ်းကျင်မှုကိုကျော်လွန်ပြီးပါပြီ!

## Assignment

[Mock up a game](assignment.md)

---

**အကြောင်းကြားချက်**:  
ဤစာရွက်စာတမ်းကို AI ဘာသာပြန်ဝန်ဆောင်မှု [Co-op Translator](https://github.com/Azure/co-op-translator) ကို အသုံးပြု၍ ဘာသာပြန်ထားပါသည်။ ကျွန်ုပ်တို့သည် တိကျမှုအတွက် ကြိုးစားနေသော်လည်း အလိုအလျောက် ဘာသာပြန်မှုများတွင် အမှားများ သို့မဟုတ် မတိကျမှုများ ပါဝင်နိုင်သည်ကို သတိပြုပါ။ မူရင်းဘာသာစကားဖြင့် ရေးသားထားသော စာရွက်စာတမ်းကို အာဏာတရ အရင်းအမြစ်အဖြစ် သတ်မှတ်သင့်ပါသည်။ အရေးကြီးသော အချက်အလက်များအတွက် လူ့ဘာသာပြန်ပညာရှင်များကို အသုံးပြုရန် အကြံပြုပါသည်။ ဤဘာသာပြန်မှုကို အသုံးပြုခြင်းမှ ဖြစ်ပေါ်လာသော အလွဲအမှားများ သို့မဟုတ် အနားယူမှုများအတွက် ကျွန်ုပ်တို့သည် တာဝန်မယူပါ။