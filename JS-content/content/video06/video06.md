
## **الفيديو 006: عرض البيانات على الشاشة والكونسول**

### 📌 العنوان  
**طرق عرض البيانات في JavaScript: `alert()`, `document.write()`, `console.log()` وغيرها**

---

### 📖 **المحتوى والشرح**

#### **لماذا وعمل عرض البيانات مهم؟**

عندما تكتب كود JavaScript، من الضروري أن تكون قادراً على عرض البيانات أو النتائج على الشاشة أو في الكونسول لأغراض:

-   **التحقق من صحة الكود (Debugging):** لفهم ما يحدث داخل البرنامج في نقاط محددة.
-   **التفاعل مع المستخدم:** لعرض رسائل أو معلومات أو نتائج للتفاعل مع المستخدم.
-   **التسجيل (Logging):** لتتبع أحداث البرنامج أو البيانات لأغراض التحليل أو التصحيح في المستقبل.

#### **الطرق الشائعة لعرض البيانات**

هناك عدة طرق لعرض البيانات في JavaScript، تختلف في الغرض منها واستخدامها:

1.  **`alert()` – عرض تنبيه للمستخدم**

    *   **الوصف:**  
        تُظهر وظيفة `alert()` مربع حوار (Dialog Box) على الشاشة يحتوي على رسالة نصية ويحتوي على زر "موافق". يُستخدم عادةً لعرض رسائل تحذيرية أو معلومات للمستخدم.

    *   **المثال:**

        ```javascript
        alert("مرحباً بك في موقعنا!");
        const age = prompt("ما عمرك؟"); // يمكن استخدام `prompt` لإدخال بيانات
        alert(`أحسنت! عمرك ${age} سنة.`);
        ```

    *   **مزايا `alert()`:**
        *   بسيطة وسهلة الاستخدام.
        *   تعمل في جميع المتصفحات.

    *   **عيبات `alert()`:**
        *   **توقف التنفيذ:** عند عرض `alert()`، يتوقف تنفيذ باقي الكود حتى يضغط المستخدم على "موافق". هذا يمكن أن يكون مزعجاً للمستخدم ويؤثر على تجربة المستخدم، خاصةً في التطبيقات المعقدة.
        *   **مظهر غير جذاب:** مظهر مربع الحوار الافتراضي ليس جذاباً.
        *   **لا يمكن إغلاقها إلا عن طريق النقر:** المستخدم يجب أن ينقر على "موافق" لإغلاق النافذة، مما قد يكون مزعجاً إذا تم استخدامها بشكل متكرر.

2.  **`document.write()` – كتابة المحتوى في الصفحة**

    *   **الوصف:**  
        تُستخدم دالة `document.write()` لكتابة أي محتوى (نص، HTML، أو حتى كود JavaScript) مباشرةً في جسم الصفحة (`<body>`). يتم تنفيذها عند تحميل الصفحة.

    *   **المثال:**

        ```html
        <!DOCTYPE html>
        <html lang="ar">
        <head>
            <meta charset="UTF-8">
            <title>document.write()</title>
        </head>
        <body>
            <h1>استخدام document.write()</h1>
            <script>
                document.write("<p>تم كتابة هذا النص بواسطة document.write()</p>");
                document.write("رقم عشوائي: " + Math.random());
            </script>
        </body>
        </html>
        ```

    *   **مزايا `document.write()`:**
        *   بسيطة وسهلة للاستخدام لكتابة المحتوى بسرعة.
        *   يمكنها كتابة أي نوع من المحتوى (نص، HTML، صور، إلخ).

    *   **عيبات `document.write()`:**
        *   **توقف تحميل الصفحة:** إذا تم استخدام `document.write()` بعد أن اكتمل تحميل الصفحة، فإنها ستُعيد تعيين الصفحة بأكملها، مما يؤدي إلى فقدان أي محتوى أو حالة كانت موجودة.
        *   **غير محترفة:** يُعتبر استخدام `document.write()` ممارسة قديمة وغير محترفة في تطوير الويب الحديث. لا يُستخدم في التطبيقات الاحترافية لأنه لا يتوافق مع أساليب تطوير الويب الديناميكي والفعّال.
        *   **صعوبة الإدارة:** يصعب إدارة الكود المكتوب باستخدام `document.write()`، خاصةً عند العمل في مشاريع كبيرة.

3.  **`console.log()` – تسجيل الرسائل في الكونسول**

    *   **الوصف:**  
        هي الوظيفة الأكثر استخداماً من قبل المطورين لاختبار الكود وإظهار القيم في **كونسول المتصفح** (Chrome DevTools, Firefox Dev Tools, إلخ). لا يمكن للمستخدم العادي رؤية هذه الرسائل، بل يمكن رؤيتها فقط من قبل المطورين عند فتح أدوات المطور.

    *   **المثال:**

        ```javascript
        console.log("بداية البرنامج...");
        const x = 10;
        const y = 20;
        console.log(`قيمة x: ${x}, قيمة y: ${y}`);
        console.log("النتيجة:", x + y);
        console.log({ message: "مثال على كائن" });
        console.log([1, 2, 3, 4, 5]);
        ```

    *   **مزايا `console.log()`:**
        *   **لا تؤثر على تجربة المستخدم:** لا تظهر للمستخدم العادي، لذا لا تُضرب تجربة المستخدم.
        *   **قوية ومتنوعة:** يمكنك تسجيل أي نوع من البيانات (نص، أرقام، كائنات، مصفوفات، إلخ) وبأشكال مختلفة.
        *   **أداة تصحيح أساسية:** لا غنى عنها أثناء عملية التصحيح (Debugging) لفهم سلوك البرنامج.
        *   **تتيح التنسيق:** يمكنك تنسيق الرسائل باستخدام CSS في بعض المتصفحات باستخدام `%c`.

    *   **عيبات `console.log()`:**
        *   **غير مرئية للمستخدم العادي:** لا يمكن للمستخدم العادي رؤية الرسائل في الكونسول، لذا لا يمكن استخدامها لعرض معلومات للمستخدم.
        *   **لا تُستخدم في الإنتاج:** يجب إزالة أو تعليق استدعاءات `console.log()` في كود الإنتاج (أو استخدام أدوات لتصحيحها تلقائياً) لتجنب تسجيل معلومات غير ضرورية.

4.  **عرض البيانات باستخدام الـ DOM (التلاعب بعناصر الصفحة)**

    *   **الوصف:**  
        الطريقة **الاحترافية** لعرض البيانات للمستخدم. بدلاً من استخدام `alert()` أو `document.write()`, يتم الوصول إلى عناصر الـ HTML الموجودة في الصفحة وتحديث محتواها باستخدام واجهات برمجية الويب (Web APIs) مثل `textContent`, `innerHTML`, `innerText`، أو باستخدام أساليب الـ DOM مثل `createElement()`, `appendChild()`, إلخ.

    *   **المثال:**

        ```html
        <!DOCTYPE html>
        <html lang="ar">
        <head>
            <meta charset="UTF-8">
            <title>عرض البيانات باستخدام DOM</title>
            <style>
                #result {
                    font-size: 24px;
                    color: darkblue;
                    margin-top: 20px;
                }
            </style>
        </head>
        <body>
            <h1>حساب مجموع رقمين</h1>
            <input type="number" id="num1" placeholder="أدخل الرقم الأول">
            <input type="number" id="num2" placeholder="أدخل الرقم الثاني">
            <button id="calculateBtn">احسب المجموع</button>
            <div id="result"></div>

            <script src="script-dom.js"></script>
        </body>
        </html>
        ```

        ```javascript
        // script-dom.js
        document.addEventListener('DOMContentLoaded', function() {
            const num1Input = document.getElementById('num1');
            const num2Input = document.getElementById('num2');
            const calculateBtn = document.getElementById('calculateBtn');
            const resultDiv = document.getElementById('result');

            calculateBtn.addEventListener('click', function() {
                const number1 = parseFloat(num1Input.value);
                const number2 = parseFloat(num2Input.value);

                if (isNaN(number1) || isNaN(number2)) {
                    resultDiv.textContent = "يرجى إدخال أرقام صحيحة.";
                    resultDiv.style.color = 'red';
                    return;
                }

                const sum = number1 + number2;
                resultDiv.textContent = `المجموع: ${sum}`;
                resultDiv.style.color = 'darkblue';
            });
        });
        ```

    *   **مزايا عرض البيانات باستخدام الـ DOM:**
        *   **التفاعل مع المستخدم:** يمكن تحديث المحتوى ديناميكياً استجابة لإجراءات المستخدم دون إعادة تحميل الصفحة.
        *   **التحكم الكامل:** لديك تحكم كامل في مكان وعرض البيانات في الصفحة.
        *   **تجربة مستخدم أفضل:** لا يتوقف البرنامج أو يظهر نوافذ منبثقة مزعجة.
        *   **الطريقة الاحترافية:** هي الطريقة المستخدمة في جميع تطبيقات الويب الحديثة.

    *   **عيبات عرض البيانات باستخدام الـ DOM:**
        *   **أكثر تعقيداً قليلا:** تتطلب فهماً أساسياً لـ HTML و DOM و JavaScript.
        *   **قد تحتاج إلى تنسيق إضافي:** قد تحتاج إلى إضافة CSS لتنسيق العرض.

#### **خصائص الكونسول المتقدمة**

الكونسول ليس مجرد مكان لكتابة `console.log()`. هناك العديد من الوظائف الإضافية التي يمكن أن تجعل عملية التصحيح والتسجيل أسهل.

1.  **`console.error(message)`**

    *   تُستخدم لعرض رسالة كخطأ. تظهر بشكل مختلف في الكونسول (عادةً باللون الأحمر) وتظهر في تقارير الأخطاء.

    ```javascript
    console.error("حدث خطأ! لم يتم العثور على العنصر.");
    ```

2.  **`console.warn(message)`**

    *   تُستخدم لعرض تحذير. تظهر بشكل مختلف في الكونسول (عادةً باللون البرتقالي أو الأصفر).

    ```javascript
    console.warn("هذه ميزة غير مستخدمة بعد. قد يتم إزالتها في المستقبل.");
    ```

3.  **`console.info(message)`**

    *   تُستخدم لعرض معلومات عامة.

    ```javascript
    console.info("إصدار التطبيق: 1.0.0");
    ```

4.  **`console.table(data)`**

    *   تُعرض البيانات (مصفوفة أو كائن) في شكل جدول منظم، مما يسهل فهمها.

    ```javascript
    const users = [
        { name: "أحمد", age: 25 },
        { name: "محمد", age: 30 },
        { name: "سارة", age: 22 }
    ];
    console.table(users);
    ```

    **النتيجة في الكونسول:**  
    سيكون جدولاً يحتوي على أعمدة `name` و `age` مع القيم المقابلة لكل مستخدم.

5.  **`console.group()` و `console.groupEnd()`**

    *   تُستخدم لتجميع الرسائل في مجموعة يمكن طيها وفتحها في الكونسول، مما يجعل الكونسول أكثر تنظيماً.

    ```javascript
    console.group("معلومات المستخدم أحمد");
    console.log("الاسم: أحمد");
    console.log("العمر: 25");
    console.log("الموقع: القاهرة");
    console.groupEnd(); // إغلاق المجموعة
    ```

6.  **`console.time()` و `console.timeEnd()`**

    *   تُستخدم لقياس وقت تنفيذ قطعة من الكود.

    ```javascript
    console.time("حساب الأعداد الأولية");
    // كود لحساب الأعداد الأولية...
    for (let i = 0; i < 1000000; i++) {}
    console.timeEnd("حساب الأعداد الأولية");
    ```

7.  **تنسيق الرسائل في الكونسول باستخدام `CSS`**

    يمكنك إضافة تنسيق (مثل لون الخط وحجمه) لرسائل الكونسول باستخدام `%c` في الرسالة وتمرير سلسلة CSS كمعامل إضافي.

    ```javascript
    console.log("%cمرحباً بك في تطبيقنا!", "color: blue; font-size: 20px; font-weight: bold;");
    console.warn("%cتذكر مراجعة الإعدادات!", "color: orange; font-style: italic;");
    console.error("%cحدث خطأ خطير!", "color: red; background-color: yellow; padding: 2px;");
    ```

#### **الـ Web API و `console`**

`console` هو جزء من **Web API** (واجهة برمجية تطبيقية للويب). الـ Web API هي مجموعة من الواجهات والوظائف التي توفرها متصفحات الويب لتمكين JavaScript من القيام بمهام أكثر من مجرد النصوص، مثل الوصول إلى الكونسول، والـ DOM، والـ Network، والـ Storage المحلي، والوسائط المتعددة، إلخ.

---

### 💻 **أمثلة وأكواد**

#### مثال 1: مقارنة `alert()`, `document.write()`, و `console.log()`

```html
<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <title>مقارنة طرق العرض</title>
</head>
<body>
    <h1>مقارنة طرق عرض البيانات</h1>
    <p>ستظهر بعض الرسائل باستخدام الطرق المختلفة.</p>

    <script>
        // 1. استخدام alert()
        alert("هذه رسالة تنبيه باستخدام alert()");

        // 2. استخدام document.write()
        document.write("<p>هذه رسالة مكتوبة باستخدام document.write().</p>");

        // 3. استخدام console.log()
        console.log("هذه رسالة مسجلة في الكونسول. افتح أدوات المطور (F12) وانظر في تبويب Console.");

        // 4. استخدام DOM لعرض رسالة
        const domMessage = document.createElement('p');
        domMessage.textContent = "هذه رسالة عُرضت باستخدام الـ DOM.";
        domMessage.style.color = 'green';
        document.body.appendChild(domMessage);
    </script>
</body>
</html>
```

#### مثال 2: استخدام خصائص الكونسول المتقدمة

```javascript
// تسجيل أنواع مختلفة من الرسائل
console.log("هذه رسالة عادية.");
console.warn("هذه رسالة تحذير.");
console.error("هذه رسالة خطأ!");
console.info("هذه رسالة معلومات.");

// عرض جدول
const products = [
    { name: "هاتف", price: 1500, inStock: true },
    { name: "لابتوب", price: 3500, inStock: false },
    { name: "تابلت", price: 2000, inStock: true }
];
console.table(products);

// استخدام المجموعة
console.group("مجموعة من الرسائل المتعلقة بالمستخدم");
console.log("اسم المستخدم: أحمد");
console.log("المستوى: متميز");
console.warn("لديك إشعارات غير مقروءة.");
console.groupEnd();

// قياس الوقت
console.time("دالة حسابية");
// محاكاة عملية حسابية
for (let i = 0; i < 5000000; i++) {}
console.timeEnd("دالة حسابية");

// تنسيق الرسائل
console.log("%cتم تنفيذ الكود بنجاح!", "color: darkgreen; font-weight: bold; font-size: 16px;");
```

#### مثال 3: مشروع صغير – عداد الخطوات باستخدام DOM

```html
<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <title>عداد الخطوات</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            margin-top: 50px;
        }
        #stepCounter {
            font-size: 48px;
            color: #3498db;
            margin: 20px 0;
        }
        button {
            padding: 10px 20px;
            font-size: 16px;
            margin: 0 10px;
            cursor: pointer;
        }
        #resetBtn {
            background-color: #e74c3c;
            color: white;
            border: none;
            border-radius: 5px;
        }
        #incrementBtn {
            background-color: #2ecc71;
            color: white;
            border: none;
            border-radius: 5px;
        }
    </style>
</head>
<body>
    <h1>عداد الخطوات</h1>
    <div id="stepCounter">0</div>
    <button id="incrementBtn">زاد خطوة</button>
    <button id="resetBtn">إعادة تعيين</button>

    <script>
        document.addEventListener('DOMContentLoaded', function() {
            const stepCounter = document.getElementById('stepCounter');
            const incrementBtn = document.getElementById('incrementBtn');
            const resetBtn = document.getElementById('resetBtn');

            let steps = 0;

            incrementBtn.addEventListener('click', function() {
                steps++;
                stepCounter.textContent = steps;
                // تسجيل في الكونسول
                console.log(`تم زيادة الخطوات: ${steps}`);
            });

            resetBtn.addEventListener('click', function() {
                steps = 0;
                stepCounter.textContent = steps;
                console.warn("تم إعادة تعيين عداد الخطوات.");
            });

            // تسجيل رسالة ترحيبية في الكونسول عند بدء الصفحة
            console.info("تم تحميل عداد الخطوات.");
        });
    </script>
</body>
</html>
```

---

### ✍️ **تاسكات عملية**

#### **المستوى الأول (مبتدئ)**

1.  **استخدام `alert()` و `console.log()`:**
    *   أنشئ ملف HTML جديد.
    *   أضف زرًا في الصفحة.
    *   عند النقر على الزر، استخدم `alert()` لعرض رسالة ترحيبية.
    *   استخدم `console.log()` لتسجيل رسالة في الكونسول تشير إلى عدد النقرات على الزر (استخدم متغير لحساب النقرات).

2.  **استخدام `document.write()`:**
    *   في ملف HTML، استخدم `document.write()` لكتابة عنوان فرعي (h2) ونص فقرة (p) عند تحميل الصفحة.
    *   لاحظ ما يحدث إذا قمت بإضافة `document.write()` داخل دالة تُستدعى بعد أن اكتمل تحميل الصفحة (مثلاً عن طريق النقر على زر).

#### **المستوى الثاني (متوسط)**

3.  **استخدام DOM لعرض البيانات:**
    *   أنشئ مشروع عداد الخطوات كما في المثال 3 أعلاه.
    *   تأكد من أن كل تغيير في العداد يتم تسجيله في الكونسول باستخدام `console.log()`.

4.  **استخدام خصائص الكونسول المتقدمة:**
    *   أنشئ مصفوفة تحتوي على 5 كائنات تمثل منتجات (اسم، سعر، متوفر في المخزون).
    *   استخدم `console.table()` لعرض هذه المنتجات في شكل جدول.
    *   استخدم `console.group()` و `console.groupEnd()` لتجميع معلومات كل منتج داخل مجموعة.

#### **المستوى الثالث (متقدم)**

5.  **مشروع: تطبيق ملاحظات بسيط باستخدام DOM و `console`:**
    *   أنشئ تطبيقًا بسيطًا يسمح للمستخدم بإضافة ملاحظة وطباعتها على الصفحة.
    *   عند إضافة ملاحظة:
        *   استخدم `prompt()` لإدخال النص.
        *   أنشئ عنصر `<div>` جديدًا للملاحظة وأضفه إلى الصفحة.
        *   سجل في الكونسول:
            *   رسالة معلومات باستخدام `console.info()`.
            *   تحذير إذا كان النص فارغاً باستخدام `console.warn()`.
            *   رسالة خطأ إذا حدث خطأ ما باستخدام `console.error()`.
    *   عند النقر على أي ملاحظة، احذفها من الصفحة وسجل في الكونسول الحدث باستخدام `console.log()`.

6.  **استخدام `console.time()` لقياس أداء دالة:**
    *   اكتب دالة محاكية لحساب مكعب أعداد من 1 إلى 10000.
    *   استخدم `console.time()` و `console.timeEnd()` لقياس الوقت الذي تستغرقه هذه الدالة لتنفيذها.
    *   حاول تحسين الدالة (مثلاً باستخدام `for` بدل `forEach` إذا كان ذلك مناسباً) وقارن الأوقات.

#### **التحدي الإضافي**

7.  **استكشاف `console.assert()`:**
    *   `console.assert()` تُستخدم للتحقق من شرط. إذا كان الشرط `false`، فستُظهر رسالة في الكونسول.
    *   استخدم `console.assert()` في كودك للتحقق من أن متغيرًا ما ليس فارغاً قبل استخدامه.

---

### 🎯 **خاتمة**

طرق عرض البيانات في JavaScript تختلف في الغرض منها وفاعليتها. `alert()` و `document.write()` قد تكون مفيدة في بعض الحالات البسيطة أو لاختبار سريع، لكنها ليست الأدوات المناسبة للتطبيقات الحقيقية. `console.log()` وأدوات الكونسول المتقدمة هي أدوات لا غنى عنها للمطورين لأغراض التصحيح والتسجيل. أما الطريقة الاحترافية لعرض البيانات للمستخدم فهي باستخدام الـ DOM، حيث يمكنك التحكم بشكل كامل في ما يُعرض وكيفية عرضه.

الاختيار المناسب لطريقة العرض يعتمد على السياق: هل تريد التفاعل مع المستخدم؟ أم تصحيح الكود؟ أم تسجيل المعلومات لأغراض التحليل؟

---

### 💭 **مقولة تحفيزية**

> **"العين التي تراقب الكود هي أعينك، والكونسول هو صديقك الذي سيخبرك بكل ما يحدث داخل برنامجك."**  
> 
> 
> لا تخاف من استخدام الكونسول. هو سلاحك السري لفهم الكود الخاص بك وإصلاح الأخطاء. تعلم استخدامه بشكل جيد وسيصبح أحد أهم أدواتك كمبرمج.
