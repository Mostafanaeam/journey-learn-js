
## **الفيديو 004: أماكن وضع الكود (داخلي وخارجي) والترتيب السليم**

### 📌 العنوان  
**أين نضع كود JavaScript؟ أفضل الممارسات لترتيب الكود**

---

### 📖 **المحتوى والشرح**

#### **أين نضع كود JavaScript في صفحة الويب؟**

هناك طريقتان رئيسيتان لوضع كود JavaScript في صفحة الويب:

1.  **الكود الداخلي (Inline Script):**  
    يوضع مباشرةً داخل وسم `<script>` داخل ملف الـ HTML.

2.  **الكود الخارجي (External Script):**  
    يوضع في ملف منفصل بامتداد `.js` ثم يتم استدعاؤه من ملف الـ HTML باستخدام وسم `<script>` مع الخاصية `src`.

#### **الطريقة 1: الكود الداخلي (Inline Script)**

يمكن وضع كود JavaScript مباشرةً بين وسم `<script>` و `</script>` في أي مكان في ملف الـ HTML.

```html
<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <title>كود داخلي</title>
</head>
<body>
    <h1>مثال على الكود الداخلي</h1>
    <script>
        // هذا كود داخلي
        console.log("مرحباً من الكود الداخلي!");
        document.body.style.backgroundColor = "#e0f7fa";
    </script>
</body>
</html>
```

**مزايا الكود الداخلي:**

-   بسيط للاستخدام في المشاريع الصغيرة.
-   لا يحتاج إلى ملفات خارجية.

**عيبات الكود الداخلي:**

-   لا يمكن إعادة استخدام الكود في صفحات أخرى.
-   يصعب إدارة الكود عندما يصبح كبيراً.
-   يمكن أن يؤثر على سرعة تحميل الصفحة إذا كان الكود كبيراً ووضع في رأس الصفحة.

#### **الطريقة 2: الكود الخارجي (External Script)**

هذه هي الطريقة الموصى بها للمشاريع الحقيقية. يتم وضع الكود في ملف منفصل بامتداد `.js` ثم استدعاؤه من ملف الـ HTML.

**الخطوات:**

1.  أنشئ ملفاً جديداً وأسمه `script.js`.
2.  اكتب الكود الخاص بك داخل هذا الملف.
3.  في ملف الـ HTML، أضف وسم `<script>` مع الخاصية `src` التي تشير إلى مسار ملف الـ `.js`.

```html
<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <title>كود خارجي</title>
</head>
<body>
    <h1>مثال على الكود الخارجي</h1>
    <script src="script.js"></script>
</body>
</html>
```

محتوى ملف `script.js`:

```javascript
// script.js
console.log("مرحباً من الكود الخارجي!");
document.body.style.backgroundColor = "#a5d6a7";
```

**مزايا الكود الخارجي:**

-   **إعادة الاستخدام:** يمكن استخدام نفس ملف الـ `.js` في أي عدد من صفحات الويب.
-   **تنظيم أفضل:** يحافظ على فصل التصميم (HTML و CSS) عن السلوك (JavaScript).
-   **تحسين الأداء:** يمكن للمتصفح تخزين الملف في الذاكرة المؤقتة (Cache) واستخدامه في الصفحات اللاحقة، مما يحسن سرعة التحميل.
-   **سهولة الصيانة:** من السهل تحديث الكود من مكان واحد بدلاً من تعديله في كل صفحة.

**عيبات الكود الخارجي:**

-   يتطلب تنظيم الملفات بشكل جيد.

#### **أفضل مكان لوضع وسم `<script>` في الـ HTML**

من أهم أسئلة تطوير الويب هو **أين يجب أن نضع وسم `<script>` في ملف الـ HTML؟**

هناك ثلاثة أماكن رئيسية:

1.  **في رأس الصفحة (`<head>`)**  
    *   يتم تحميل الملف الخارجي فوراً عند بدء تحميل الصفحة.
    *   قد يؤخر تحميل بقية عناصر الصفحة لأن المتصفح قد يوقف تحميل العناصر الأخرى حتى يتم تحميل وتنفيذ ملف الـ JavaScript.
    *   مناسب فقط إذا كان الكود لا يعتمد على أي عناصر HTML في الصفحة.

2.  **في نهاية الجسم (`</body>` قبل إغلاق `</body>`)**  
    *   هذه هي **الأفضلية الموصى بها** في معظم الحالات.
    *   يتم تحميل جميع عناصر الصفحة أولاً، ثم يتم تنفيذ الكود JavaScript.
    *   يمنع هذا من ظهور الأخطاء التي تحدث عندما يحاول الكود الوصول إلى عنصر لم يتم تحميله بعد.
    *   يحسن سرعة ظهور الصفحة للمستخدم.

3.  **بعد العناصر التي يعتمد عليها الكود**  
    يمكنك وضع وسم `<script>` بعد العناصر التي يستخدمها الكود.

```html
<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <title>وضع الكود بعد العناصر</title>
</head>
<body>
    <h1>مرحباً</h1>
    <button id="myButton">انقر هنا</button>

    <script src="script.js"></script>
</body>
</html>
```

#### **استخدام الأحداث لتجنب وضع الكود في الرأس**

إذا كنت مضطراً لوضع وسم `<script>` في الرأس، يمكنك استخدام **الأحداث** مثل حدث `DOMContentLoaded` أو حدث `load` للتأكد من أن الكود لن ينفذ إلا بعد أن تكون الصفحة جاهزة.

**استخدام `DOMContentLoaded`:**  
يُستدعى عندما يكون هيكل الـ DOM كاملاً، ولكن قد لا تكون الصور والأصول الأخرى محملة بعد.

```html
<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <title>استخدام DOMContentLoaded</title>
    <script src="script.js"></script>
</head>
<body>
    <h1>مرحباً</h1>
    <button id="myButton">انقر هنا</button>
</body>
</html>
```

محتوى ملف `script.js`:

```javascript
// script.js
document.addEventListener('DOMContentLoaded', function() {
    console.log("تم تحميل هيكل DOM!");
    const button = document.getElementById('myButton');
    button.addEventListener('click', function() {
        alert("تم النقر على الزر!");
    });
});
```

**استخدام الحدث `load`:**  
يُستدعى عندما تكون الصفحة والموارد المرتبطة بها (مثل الصور) محملة بالكامل.

```javascript
// script.js
window.addEventListener('load', function() {
    console.log("تم تحميل الصفحة بالكامل، بما في ذلك الصور!");
    // ... الكود الخاص بك هنا ...
});
```

#### **ممارسة أفضل: استخدام `defer` و `async`**

هناك خصائص إضافية للوسم `<script>` تساعد في تحسين أداء الصفحة:

-   **`defer`:**  
    *   يتم تحميل الملف الخارجي في الخلفية دون إيقاف تحميل بقية الصفحة.
    *   يتم تنفيذ الكود **بعد** أن يتم تحميل الصفحة بأكملها وهياكل الـ DOM، وبترتيب تحميل الملفات.
    *   هذا هو الخيار المفضل للملفات الخارجية في معظم الحالات.

```html
<script src="script.js" defer></script>
```

-   **`async`:**  
    *   يتم تحميل الملف الخارجي في الخلفية دون إيقاف تحميل بقية الصفحة.
    *   يتم تنفيذ الكود **فورياً** بعد أن يتم تحميل الملف، قد قبل أن يتم تحميل باقي الصفحة.
    *   مناسب للملفات التي لا تعتمد على هيكل الـ DOM أو يجب أن تنفذ فوراً.

```html
<script src="script.js" async></script>
```

**ملاحظة:**  
عندما تستخدم `async`، قد يتم تنفيذ الملفات خارج الترتيب الذي تم استدعاؤهم به. وعندما تستخدم `defer`، يتم تنفيذ الملفات بالترتيب الذي تم استدعاؤهم به.

---

### 💻 **أمثلة وأكواد**

#### مثال 1: مقارنة الكود الداخلي والخارجي

**ملف `index-inline.html` (الكود الداخلي):**

```html
<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <title>كود داخلي</title>
</head>
<body>
    <h1>مثال على الكود الداخلي</h1>
    <p>هذه الصفحة تستخدم كود داخلي.</p>

    <script>
        // كود داخلي
        document.body.style.backgroundColor = "#ffccbc";
        const pElement = document.querySelector('p');
        pElement.textContent = "تم تغيير هذا النص بواسطة الكود الداخلي!";
    </script>
</body>
</html>
```

**ملف `index-external.html` (الكود الخارجي):**

```html
<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <title>كود خارجي</title>
</head>
<body>
    <h1>مثال على الكود الخارجي</h1>
    <p>هذه الصفحة تستخدم كود خارجي.</p>

    <script src="script-external.js" defer></script>
</body>
</html>
```

**ملف `script-external.js`:**

```javascript
// script-external.js
document.body.style.backgroundColor = "#c5e1a5";
const pElement = document.querySelector('p');
pElement.textContent = "تم تغيير هذا النص بواسطة الكود الخارجي!";
```

#### مثال 2: وضع الكود في نهاية الجسم مقابل الرأس مع استخدام `defer`

**ملف `index-end.html` (الكود في نهاية الجسم):**

```html
<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <title>الكود في نهاية الجسم</title>
</head>
<body>
    <h1>الكود في نهاية الجسم</h1>
    <button id="myBtn">انقر هنا</button>
    <p id="message"></p>

    <script src="script-end.js"></script>
</body>
</html>
```

**ملف `script-end.js`:**

```javascript
// script-end.js
const button = document.getElementById('myBtn');
const message = document.getElementById('message');

button.addEventListener('click', function() {
    message.textContent = "تم النقر على الزر!";
});
```

**ملف `index-head-defer.html` (الكود في الرأس مع `defer`):**

```html
<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <title>الكود في الرأس مع defer</title>
    <script src="script-head-defer.js" defer></script>
</head>
<body>
    <h1>الكود في الرأس مع defer</h1>
    <button id="myBtn">انقر هنا</button>
    <p id="message"></p>
</body>
</html>
```

**ملف `script-head-defer.js`:**

```javascript
// script-head-defer.js
document.addEventListener('DOMContentLoaded', function() {
    const button = document.getElementById('myBtn');
    const message = document.getElementById('message');

    button.addEventListener('click', function() {
        message.textContent = "تم النقر على الزر!";
    });
});
```

#### مثال 3: استخدام `async`

```html
<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <title>استخدام async</title>
</head>
<body>
    <h1>استخدام async</h1>
    <p>حالة التحميل: <span id="status">جاري التحميل...</span></p>
    <script src="script-async.js" async></script>
</body>
</html>
```

**ملف `script-async.js`:**

```javascript
// script-async.js
document.getElementById('status').textContent = "تم تنفيذ الكود async!";
```

لاحظ أن النص قد يتغير قبل أو بعد أن يتم تحميل باقي عناصر الصفحة.

---

### ✍️ **تاسكات عملية**

#### **المستوى الأول (مبتدئ)**

1.  **إنشاء مشروعين:**
    *   مشروع أول: أنشئ ملف `inline.html` واستخدم الكود الداخلي لتغيير لون خلفية الصفحة ونص عنصر.
    *   مشروع ثاني: أنشئ ملف `external.html` وملف `script.js` واستخدم الكود الخارجي للقيام بنفس التعديلات. قارن النتائج.

2.  **تغيير مكان الوسم `<script>`:**
    *   في المشروع الذي يستخدم الكود الخارجي، ضع وسم `<script src="script.js"></script>` داخل `<head>`، في بداية `<body>`، وفي نهاية `<body>`. لاحظ كيف يتغير سلوك الصفحة وتوقيت تنفيذ الكود.

#### **المستوى الثاني (متوسط)**

3.  **استخدام `defer` و `async`:**
    *   في مشروعك، أضف وسم `<script>` للملف الخارجي مع خاصية `defer`. لاحظ التوقيت.
    *   أضف وسم `<script>` آخر لنفس الملف مع خاصية `async`. لاحظ التوقيت. لاحظ الفرق بين `defer` و `async`.

4.  **استخدام الأحداث `DOMContentLoaded` و `load`:**
    *   أنشئ ملف HTML جديد.
    *   ضع وسم `<script>` في الرأس بدون أي خصائص.
    *   في ملف الـ JavaScript، استخدم `document.addEventListener('DOMContentLoaded', function() {...});` لتنفيذ كود عند استكمال تحميل هيكل DOM.
    *   استخدم أيضاً `window.addEventListener('load', function() {...});` لتنفيذ كود عند استكمال تحميل كل شيء، بما في ذلك الصور.
    *   في كل دالة، سجل رسالة في الكونسول لتحديد وقت تنفيذها.

#### **المستوى الثالث (متقدم)**

5.  **مشروع صغير: موقع شخصي مع كود خارجي**
    *   أنشئ صفحة HTML بسيطة لموقع شخصي (سيرة ذاتية، مهارات، مشاريع).
    *   استخدم ملف JavaScript خارجي (`script.js`) مع وسم `<script>` في نهاية الجسم.
    *   في ملف الـ JavaScript:
        *   غيّر لون خلفية الصفحة بناءً على الوقت من اليوم (صباحاً، ظهيراً، مساء).
        *   أنشئ زر "تغيير الموضوع" يغير بعض أنماط الصفحة عند النقر عليه.
        *   أضف مستمعي أحداث للروابط (إذا وجدت) لمنع السلوك الافتراضي وإظهار رسالة.

6.  **مشروع تحدي: استخدام `defer` و `async` مع ملفات متعددة**
    *   أنشئ ثلاثة ملفات JavaScript: `a.js`, `b.js`, `c.js`.
    *   في ملف `a.js`، أضف دالة تسمى `initA()` تسجل رسالة في الكونسول وتُرجع `this`.
    *   في ملف `b.js`، أضف دالة تسمى `initB()` تسجل رسالة في الكونسول وتُرجع `this`. افترض أن `initA()` تم تنفيذها بالفعل.
    *   في ملف `c.js`، أضف دالة تسمى `initC()` تسجل رسالة في الكونسول وتُرجع `this`. افترض أن `initA()` و `initB()` تم تنفيذهم بالفعل.
    *   في ملف HTML، استدعِ الملفات بالترتيب `a.js`, `b.js`, `c.js` مع استخدام `defer`.
    *   جرب نفس الاستدعاء مع استخدام `async`. لاحظ الفرق في ترتيب تنفيذ الدوال `initA`, `initB`, `initC`.

---

### 🎯 **خاتمة**

مكان وضع كود JavaScript في صفحتك ليس قراراً عشوائياً، بل له تأثير كبير على تجربة المستخدم وأداء الصفحة. الكود الخارجي مع وسم `<script>` في نهاية الجسم أو باستخدام `defer` هو أفضل الممارسات المعاصرة. استخدام الأحداث مثل `DOMContentLoaded` و `load` يعطي لك تحكماً دقيقاً في وقت تنفيذ الكود الخاص بك.

فهم هذه الممارسات سيساعدك على كتابة كود أكثر كفاءة وأماناً وأداءً.

---

### 💭 **مقولة تحفيزية**

> **"الترتيب هو نصف العمل."**  
> 
> 
> عندما تتبع أفضل الممارسات في تنظيم كودك، فإنك تبني أساساً قوياً للمشاريع المستقبلية. التفرقة بين المطور الجيد والمطور المتميز غالباً ما تكمن في كيفية تنظيمه وتنفيذه للكود.

---
