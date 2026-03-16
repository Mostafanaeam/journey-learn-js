
## **الفيديو 009: ما هو ECMAScript؟**

### 📌 العنوان  
**ECMAScript: المعيار العالمي لبرمجة JavaScript**

---

### 📖 **المحتوى والشرح**

#### **ما هو ECMAScript؟**

**ECMAScript** هو **المعيار الرسمي** الذي يحدد **لغة البرمجة JavaScript** وبنيتها وقواعدها. هو معيار يوضع من قبل **المنظمة الدولية للتوحيد (ISO)** و**منظمة ECMA الدولية (ECMA International)**.

-   **ECMA-262** هو الاسم الرسمي للمعيار.  
-   **ECMAScript** هو الاسم الذي يُستخدم عادةً للإشارة إلى المعيار.
-   **JavaScript** هو الاسم التجاري الذي استخدمناه من قبل شركة **Netscape Communications Corporation**، وهي الشركة التي اخترعت اللغة في الأصل. اليوم، تحكم شركة **Mozilla Foundation** و **ECMA International** وتطوير اللغة.

#### **لماذا يوجد معيار؟**

بدون معيار، قد تختلف لغة JavaScript من متصفح لآخر. على سبيل المثال، قد يعمل كود ما في متصفح Chrome ولا يعمل في متصفح Firefox. المعيار يضمن:

1.  **التوافقية بين المتصفحات:**  
    يجب على جميع المتصفحات أن تدعم المعيار بشكل كامل (أو على الأقل الجزء الأساسي منه)، مما يضمن أن الكود الذي تكتبه يعمل في أي متصفح حديث.

2.  **التطوير المستقبلي المنظم:**  
    كل عام (أو كل فترة) يتم إصدار نسخة جديدة من المعيار (إصدار سنوي منذ عام 2015). هذه الإصدارات الجديدة تضيف ميزات جديدة وتحسينات على اللغة.

3.  **الوضوح والتنبؤ:**  
    المطورين يمكنهم أن يعرفوا بالضبط ما هي الميزات المتاحة في كل إصدار وما هي القواعد التي يجب أن يتبعها الكود.

#### **إصدارات ECMAScript (ES)**

يتم إصدار إصدارات جديدة من ECMAScript سنوياً منذ عام 2015. إليك أبرز الإصدارات:

| الإصدار          | السنة | بعض المميزات الرئيسية                                                                 |
| :--------------- | :---- | :------------------------------------------------------------------------------------- |
| **ES1 (ECMA-262, 1st Ed.)** | 1997   | الإصدار الأول.                                                                           |
| **ES2 (ECMA-262, 2nd Ed.)** | 1998   | إصلاحات صغيرة.                                                                          |
| **ES3 (ECMA-262, 3rd Ed.)** | 1999   | إضافات رئيسية مثل `typeof`, `NaN`, `Infinity`, `with`.                                 |
| **ES5 (ECMA-262, 5th Ed.)** | 2009   | إضافات مهمة مثل `JSON`, `strict mode`, `let` (جزئياً)، `function.prototype.bind()`. |
| **ES6 / ES2015** | 2015   | الإصدار الكبير الذي غيّر وجه JavaScript.                                                |
| **ES7 / ES2016** | 2016   | `Array.prototype.includes()`, `ExponentiationOperator`.                                |
| **ES8 / ES2017** | 2017   | `Async/Await`, `Object.entries()`, `String.prototype.padStart()`, `String.prototype.padEnd()`. |
| **ES9 / ES2018** | 2018   | `Promise.prototype.finally()`, `Object.entries()`, `RegExp lookbehind assertions`.     |
| **ES10 / ES2019**| 2019   | `Array.prototype.flat()`, `Array.prototype.flatMap()`, `Object.fromEntries()`, `Symbol.prototype.description`, `Array.prototype.copyWithin()`, `Array.prototype.fill()`. |
| **ES11 / ES2020**| 2020   | `BigInt`, `Promise.allSettled()`, `globalThis`, `نظام التاريخ المُحسّن`.              |
| **ES12 / ES2021**| 2021   | `String.prototype.replaceAll()`, `Private fields and methods`, `Promise.any()`, `Numeric separators`. |
| **ES13 / ES2022**| 2022   | `Class fields`, `Class static blocks`, `تحسينات في الـ RegExp`.                      |
| **ES14 / ES2023**| 2023   | `Array find from`, `Hashbang grammar`, `Symbol as default export`, `Exponentiation assigning`. |
| **ES15 / ES2024**| 2024   | `Implicit block binding`, `RegExp V flag`, `Array at`, `Object hasOwn`.             |

#### **أهم مميزات إصدارات ECMAScript الحديثة (خاصة ES6)**

إصدار **ES6 (ES2015)** كان تحديثاً كبيراً أدى إلى تغيير طريقة كتابة وتطوير كود JavaScript. إليك بعض المميزات الرئيسية:

1.  **المتغيرات `let` و `const`:**

    *   `let` تتيح لك إعادة تعريف المتغير في نفس النطاق.
    *   `const` تُستخدم لتحديد متغير لا يمكن إعادة تعريفه أو تغيير قيمته.

    ```javascript
    let count = 10;
    count = 20; // مسموح

    const PI = 3.14;
    // PI = 3.1416; // هذا سيُسبب خطأ!
    ```

2.  **المتغيرات المسماة (Variables Scoping):**

    *   `var` تُصنع في **نطاق الوظيفة (Function Scope)**.
    *   `let` و `const` تُصنعان في **نطاق الكتلة (Block Scope)**.

    ```javascript
    if (true) {
        let blockVar = "أنا في الكتلة";
        var functionVar = "أنا في الوظيفة";
    }
    // console.log(blockVar); // خطأ: غير مُعرَّف!
    console.log(functionVar); // يعمل: أنا في الوظيفة (نطاق الوظيفة)
    ```

3.  **الـ Arrow Functions (الوظائف السهمية):**

    *   شكل مختصر لكتابة الدوال.
    *   تُربط بـ `this` من السياق المحيط بشكل مختلف عن الدوال العادية.

    ```javascript
    const add = (a, b) => a + b;
    console.log(add(5, 3)); // 8

    const users = [{ name: "أحمد" }, { name: "محمد" }];
    const names = users.map(user => user.name);
    console.log(names); // ["أحمد", "محمد"]
    ```

4.  **الـ Template Literals (النسق القالب):**

    *   تسمح بكتابة سلاسل نصية متعددة الأسطر بسهولة.
    *   تسمح بالاستبدال داخل السلاسل باستخدام `{{}}`.

    ```javascript
    const name = "مصطفى";
    const age = 25;
    const message = `مرحباً ${name}!
    عمرك هو ${age} سنة.
    هذا نص متعدد الأسطر.`;
    console.log(message);
    ```

5.  **الـ Destructuring (تفكيك الكائنات والمصفوفات):**

    *   تسمح بقراءة قيم من كائنات أو مصفوفات وإعطائها متغيرات بشكل مبسط.

    ```javascript
    const user = { name: "سارة", age: 30, city: "القاهرة" };
    const { name, age, city } = user;
    console.log(name, age, city); // سارة 30 القاهرة

    const colors = ["الأحمر", "الأزرق", "الأخضر"];
    const [first, second] = colors;
    console.log(first, second); // الأحمر الأزرق
    ```

6.  **الـ Default Parameters (المعلمات الإفتراضية):**

    *   تسمح لك بتحديد قيمة افتراضية للمعلمات في الدوال إذا لم يتم تمرير قيمة لها.

    ```javascript
    function greet(name = "زائر") {
        console.log(`مرحباً ${name}!`);
    }
    greet("أحمد"); // مرحباً أحمد!
    greet();        // مرحباً زائر!
    ```

7.  **الـ Rest Parameters (معلمات الباقي):**

    *   تسمح لك بجمع أي عدد من المعلمات الممررة كدالة في مصفوفة.

    ```javascript
    function sum(...numbers) {
        return numbers.reduce((acc, num) => acc + num, 0);
    }
    console.log(sum(1, 2, 3, 4)); // 10
    ```

8.  **الـ Spread Operator (`...`) و `Rest`:**

    *   `...` يمكن استخدامه لتفكيك مصفوفات أو كائنات.
    *   يمكن استخدامه أيضاً مع `Math` و `Array` للعمليات الجماعية.

    ```javascript
    const arr1 = [1, 2];
    const arr2 = [3, 4, 5];
    const mergedArray = [...arr1, ...arr2]; // [1, 2, 3, 4, 5]

    const original = [0, ...arr1, ...arr2];
    console.log(original); // [0, 1, 2, 3, 4, 5]

    const max = Math.max(...arr2); // 5
    console.log(max);
    ```

9.  **الـ Object Literals Shorthand (اختصار كائنات الكائنات):**

    *   عندما يكون اسم المتغير هو نفسه اسم الخاصية في الكائن، يمكنك استخدام شكل مختصر.

    ```javascript
    const name = "إسحاق";
    const age = 28;

    const user = { name, age }; // بدل { name: name, age: age }
    console.log(user); // { name: "إسحاق", age: 28 }
    ```

10. **الـ Classes (الصفوف):**

    *   توفر بناءً أكثر تنظيماً للـ OOP (البرمجة الموجهة بالكائنات) في JavaScript.

    ```javascript
    class Person {
        constructor(name, age) {
            this.name = name;
            this.age = age;
        }

        greet() {
            console.log(`مرحباً ${this.name}!`);
        }
    }

    const person1 = new Person("ليلى", 22);
    person1.greet(); // مرحباً ليلى!
    ```

11. **الـ Modules (الوحدات):**

    *   تسمح لك بتقسيم الكود إلى ملفات منفصلة واستيراد/تصدير الوحدات.

    ```javascript
    // file: utils.js
    export function add(a, b) {
        return a + b;
    }

    // file: app.js
    import { add } from './utils.js';
    console.log(add(5, 3)); // 8
    ```

12. **الـ Promises و `async/await`:**

    *   `$ Promises` تُستخدم لإدارة العمليات غير المتزامنة (مثل طلبات الشبكة).
    *   `async/await` توفر طريقة أسهل وأكثر قراءة لكتابة الكود غير المتزامن.

    ```javascript
    function fetchData() {
        return new Promise((resolve, reject) => {
            setTimeout(() => {
                resolve("البيانات المستردة!");
                // reject("حدث خطأ!");
            }, 2000);
        });
    }

    async function getData() {
        try {
            const data = await fetchData();
            console.log(data);
        } catch (error) {
            console.error("فشل في استرجاع البيانات:", error);
        }
    }

    getData(); // سيُظهر "البيانات المستردة!" بعد 2 ثانية
    ```

#### **التوافقية مع المتصفحات (Browser Compatibility)**

ليست كل المتصفحات تدعم كل ميزات ECMAScript الحديثة على الفور. بعض المتصفحات القديمة قد لا تدعم بعض الميزات.

*   **المتصفحات الحديثة (Chrome, Firefox, Safari, Edge الحديثة):** تدعم معظم ميزات ES6 وإصدارات أحدث بشكل جيد جداً.
*   **المتصفحات القديمة:** قد لا تدعم بعض الميزات.

**كيفية التعامل مع التوافقية:**

1.  **استخدام أدوات التحويل (Transpiling):**  
    أدوات مثل **Babel** يمكنها تحويل كودك المكتوب بإصدارات ECMAScript الحديثة إلى كود قديم (ES5) يمكن أن يعمل على المتصفحات القديمة.

    ```bash
    # تثبيت Babel كحزمة محلية
    npm install --save-dev @babel/core @babel/cli @babel/preset-env

    # تحويل الملفات
    npx babel src --out-dir dist
    ```

2.  **استخدام ميزات التوافق في المتصفح:**  
    بعض المتصفحات توفر إعدادات لتمكين أو تعطيل ميزات محددة.

3.  **استخدام مكتبات مساعدة (Polyfills):**  
    بعض الميزات مثل `Promise` أو `fetch` قد لا تكون مدعومة في المتصفحات القديمة. يمكن استخدام مكتبات مثل `core-js` لتوفير تنفيذات بديلة لهذه الميزات.

    ```bash
    # تثبيت core-js
    npm install core-js

    # في ملفك الرئيسي
    import "core-js/stable";
    import "regenerator-runtime/runtime"; // للـ async/await
    ```

#### **لماذا يجب أن تهتم بـ ECMAScript؟**

1.  **الكتابة بكفاءة:**  
    الميزات الحديثة تجعل كتابة الكود أسرع وأكثر وضوحاً وأقل عرضة للأخطاء.

2.  **التطوير المستقبلي:**  
    عندما تتعلم الإصدارات الحديثة، ستكون على دراية بالميزات الجديدة التي يمكنك استخدامها في المشاريع المستقبلية.

3.  **الاستخدام الأمثل للموارد:**  
    استخدام الميزات المناسبة يزيد من كفاءة الكود ويقلل من حجمه.

4.  **الاندماج في المجتمع:**  
    معظم المطورين والموارد التعليمية والـ Frameworks الحديثة تستخدم الميزات الحديثة لـ ECMAScript.

---

### 💻 **أمثلة وأكواد**

#### مثال 1: استخدام `let` و `const` و `var` لإظهار الفروق في النطاق

```javascript
// في نطاق الوظيفة
function testScope() {
    var functionScopeVar = "أنا في نطاق الوظيفة";

    if (true) {
        var blockScopeVarWithVar = "أنا في كتلة لكن مع var";
        let blockScopeVarWithLet = "أنا في كتلة مع let";
        const blockScopeConst = "أنا ثابت في الكتلة";

        console.log("داخل إذا:", functionScopeVar, blockScopeVarWithVar, blockScopeVarWithLet, blockScopeConst);
    }

    console.log("خارج إذا - var:", functionScopeVar, blockScopeVarWithVar); // يعمل
    // console.log(blockScopeVarWithLet); // خطأ!
    // console.log(blockScopeConst);    // خطأ!
}

testScope();
```

#### مثال 2: استخدام الـ Arrow Functions

```javascript
// دالة عادية
function addRegular(a, b) {
    return a + b;
}
console.log("الدالة العادية:", addRegular(5, 3)); // 8

// دالة سهمية بسيطة
const addArrow = (a, b) => a + b;
console.log("الدالة السهمية:", addArrow(5, 3)); // 8

// دالة سهمية مع جملة متعددة
const multiply = (x, y) => {
    const result = x * y;
    return result;
}
console.log("ضرب:", multiply(4, 2)); // 8

// استخدام `this` مع الدوال السهمية مقابل الدوال العادية
const user = {
    name: "نور",
    regularGreet: function() {
        console.log(`مرحباً ${this.name} (دالة عادية)`);
    },
    arrowGreet: () => {
        console.log(`مرحباً ${this.name} (دالة سهمية)`); // `this` يشير إلى النطاق المحيط، قد يكون `window` أو undefined
    }
};

user.regularGreet(); // مرحباً نور (دالة عادية)
user.arrowGreet();  // مرحباً undefined (أو قد يظهر شيء آخر)
```

#### مثال 3: الـ Template Literals و Destructuring

```javascript
const product = {
    id: 101,
    name: "هاتف ذكي",
    price: 1200,
    rating: 4.5,
    inStock: true
};

// Template Literals
const description = `منتج: ${product.name}
السعر: $${product.price}
التقييم: ${product.rating} من 5
الحالة: ${product.inStock ? "متوفر في المخزون" : "غير متوفر"}`;
console.log(description);

// Destructuring
const { name, price, inStock } = product;
console.log(`الاسم: ${name}, السعر: $${price}, المتاح: ${inStock}`);

// Destructuring من مصفوفة
const colors = ["أحمر", "أزرق", "أخضر", "أصفر"];
const [firstColor, secondColor, ...restColors] = colors;
console.log("الأول:", firstColor);      // الأحمر
console.log("الثاني:", secondColor);    // الأزرق
console.log("الباقي:", restColors);     // ["أخضر", "أصفر"]
```

#### مثال 4: استخدام `default parameters` و `rest parameters`

```javascript
// معلمات إفتراضية
function makeUser(name, age = 18) {
    return { name, age };
}
console.log(makeUser("علي"));        // { name: "علي", age: 18 }
console.log(makeUser("فاطمة", 22)); // { name: "فاطمة", age: 22 }

// معلمات الباقي
function sumAll(...numbers) {
    if (numbers.length === 0) {
        return 0;
    }
    return numbers.reduce((total, num) => total + num, 0);
}
console.log(sumAll(1, 2, 3));          // 6
console.log(sumAll(10, 20, 30, 40));   // 100
console.log(sumAll());                 // 0
```

#### مثال 5: استخدام الـ `Classes`

```javascript
class Animal {
    constructor(name, legs = 4) {
        this.name = name;
        this.legs = legs;
    }

    speak() {
        console.log(`${this.name} يقول: ...`);
    }
}

class Dog extends Animal {
    constructor(name, breed) {
        super(name, 4); // استدعاء السائق في الفئة الأم
        this.breed = breed;
    }

    speak() {
        console.log(`${this.name} يقول: كاو!`);
    }

    fetch() {
        console.log(`${this.name} يجلب الكرة!`);
    }
}

const dog1 = new Dog("بول", "لابرادور");
dog1.speak(); // بول يقول: كاو!
dog1.fetch();  // بول يجلب الكرة!

const animal1 = new Animal("حيوان");
animal1.speak(); // حيوان يقول: ...
```

#### مثال 6: استخدام `$ async/await` لطلب بيانات

```javascript
/**
 * محاكاة طلب بيانات من خادم
 * @returns {Promise<string>} Promise يُرجع بيانات بعد تأخير
 */
function fetchDataAsync() {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            const success = Math.random() > 0.2; // 80% نجاح
            if (success) {
                resolve("تم استرجاع البيانات بنجاح!");
            } else {
                reject("فشل في استرجاع البيانات.");
            }
        }, 1500); // تأخير 1.5 ثانية
    });
}

/**
 * دالة غير متزامنة تستخدم `await` لانتظار نتيجة الوعود
 */
async function processData() {
    try {
        console.log("جاري استرجاع البيانات...");
        const data = await fetchDataAsync(); // الانتظار حتى يُستدعى الوعد
        console.log("النتيجة:", data);
    } catch (error) {
        console.error("حدث خطأ:", error);
    } finally {
        console.log("انتهت العملية.");
    }
}

processData();
```

---

### ✍️ **تاسكات عملية**

#### **المستوى الأول (مبتدئ)**

1.  **استخدام `let` و `const`:**
    *   أنشئ ملف `let-const.js`.
    *   أنشئ متغيراً باستخدام `let` وقم بتغيير قيمته مرتين.
    *   أنشئ متغيراً باستخدام `const` وحاول تغيير قيمته. لاحظ الخطأ.

2.  **الـ Arrow Functions:**
    *   في ملف `arrow-functions.js`, اكتب دالتين:
        *   دالة عادية لحساب المربع لعدد ما.
        *   دالة سهمية لفعل الشيء نفسه. قارن الإملاء.

3.  **الـ Template Literals:**
    *   أنشئ متغيرين: `city = "المدينة المنورة"` و `country = "المملكة العربية السعودية"`.
    *   استخدم `Template Literals` لإنشاء سلسلة نصية تصف المدينة والبلد في جملة واحدة. اطبعها باستخدام `console.log()`.

#### **المستوى الثاني (متوسط)**

4.  **الـ Destructuring:**
    *   أنشئ كائن يمثل كتاباً (`title`, `author`, `year`, `price`).
    *   استخدم `Destructuring` لاستخراج `title` و `author` في متغيرات منفصلة.
    *   استخدم `Destructuring` لاستخراج `year` في متغير جديد يُسمى `publicationYear`.

5.  **الـ Default Parameters:**
    *   اكتب دالة تُسمى `createUser(name, age, country = "مصر")` تُرجع كائن يمثل المستخدم ببيانات.
    *   اختبر الدالة بإرسال `name` و `age` فقط، وتأكد من أن `country` له القيمة الإفتراضية.

6.  **الـ Rest Parameters:**
    *   اكتب دالة تُسمى `maxNumber(...numbers)` تستقبل أي عدد من الأرقام وتُرجع أكبر رقم.
    *   استخدم `Math.max()` داخل الدالة. اختبر الدالة بأرقام مختلفة.

#### **المستوى الثالث (متقدم)**

7.  **الـ Classes:**
    *   أنشئ فئة `Book` مع السمات (`title`, `author`, `pages`, `publishedYear`).
    *   أضف دالة داخل الفئة تُسمى `getInfo()` ترجع سلسلة نصية تصف الكتاب.
    *   أنشئ فئة `Ebook` تُورث من `Book` وتضيف سمة `format` (مثل "PDF", "EPUB").
    *   أضف في `Ebook` دالة `getInfo()` تُعدل المعلومات لتشمل الصيغة.

8.  **الـ async/await:**
    *   استخدم الدالة `fetchDataAsync()` المُعرفة في المثال 6 أعلاه.
    *   أنشئ دالة أخرى تُسمى `handleData()` تكون غير متزامنة (`async`) وتستدعي `fetchDataAsync()` باستخدام `await`.
    *   داخل `handleData()`, بعد الحصول على البيانات، استخدم `console.table()` لعرضها في شكل جدول.
    *   تأكد من معالجة الأخطاء باستخدام `try...catch`.

#### **التحدي الإضافي**

9.  **مشروع: حاسبة بسيطة باستخدام كل من الدوال العادية والـ Arrow Functions و Destructuring و Template Literals**

    *   أنشئ ملف HTML يحتوي على حقول إدخال لرقمين وأزرار للعمليات الأربعة الأساسية (+, -, *, /) وزر "النتيجة".
    *   في ملف JavaScript منفصل:
        *   استخدم `Destructuring` لاستخراج قيم الحقول والأزرار.
        *   أنشئ دالتين: واحدة عادية وأخرى سهمية لكل عملية حسابية.
        *   عند النقر على زر العملية، احسب النتيجة باستخدام الدالة المناسبة.
        *   استخدم `Template Literals` لعرض النتيجة في عنصر `<div>` في الصفحة.
        *   تأكد من معالجة الحالات التي تكون فيها المدخلات غير أرقام أو فارغة (استخدم `isNaN()`).

---

### 🎯 **خاتمة**

ECMAScript هو المعيار الذي يحكم لغة JavaScript. الإصدارات الحديثة، خاصةً ES6 وإصداراتها اللاحقة، قد غيّرت بشكل جذري طريقة كتابة وتطوير كود JavaScript، مما جعلها أكثر فعالية، وضوحاً، وإنتاجية. فهم هذه المعايير الحديثة أمر أساسي لتصبح مطور ويب محترف.

---

### 💭 **مقولة تحفيزية**

> **"التقنيات تتغير، ولكن المبادئ الأساسية لا تتغير. تعلم المعايير، وفهمها، واستخدمها بحكمة."**  
> 
> 
> كل إصدارة جديدة من ECMAScript تفتح أمامك أبواباً جديدة للإبداع في كتابة كود أفضل وأكفأ. استمر في التعلم والتجربة!

---

## **💡 عني وطرق التواصل**

أنا مصطفى عبد النعيم، مؤسس **Code Journey**.
بشتغل على تمكين الناس من دخول عالم البرمجة بخطوات عملية وواضحة.

### شخصيًا
- 💬 واتساب: [اضغط هنا](https://wa.me/201114938410)
- 📧 الإيميل: mnaeam10@gmail.com  
- 🌐 [الموقع الرسمي](https://mostafa-naeam-web.vercel.app/)  
- 💼 [LinkedIn](https://www.linkedin.com/in/mostafa-naeam/)

### مع Code Journey
- 💬 واتساب: [اضغط هنا](https://wa.me/201555303227)
- 📩 البريد الرسمي: codejourney02@gmail.com  
- 💼 [LinkedIn – Code Journey](https://www.linkedin.com/company/code-journey25/)

---

## **🛡 حقوق الملكية الفكرية**

<img src="../../images/1.png" alt="حقوق الملكية" width="100"/>

© 2025 Code Journey. جميع الحقوق محفوظة.  

- الاستخدام شخصي وتعليمي فقط.  
- لا يُسمح بالنسخ أو النشر أو التوزيع دون إذن كتابي.  
- يمكن الاقتباس مع ذكر المصدر ورابط مباشر.  
- أي تعديل أو إعادة استخدام يحتاج موافقة مسبقة.  

> احترم حقوق الملكية لدعم استمرار وتطوير هذا المشروع التعليمي.
