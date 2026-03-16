
## الفيديو 008: خصائص Console المتقدمة

### 📌 العنوان
**استكشاف القوة الكاملة لـ Console في JavaScript**

### 📖 المحتوى والشرح

الـ Console ليس مجرد أداة لطباعة "Hello World"، بل هو **مختبر متكامل** للتطوير والاختبار وتحليل الأداء. معرفة خصائصه المتقدمة ستجعلك مطوراً أكثر كفاءة.

#### ما هو Console API؟

Console هو جزء من **Web API** (واجهة برمجة تطبيقات الويب). الـ Web API هي مجموعة من الواجهات البرمجية التي توفرها المتصفحات لتسهيل التفاعل مع المتصفح والنظام.

**أمثلة على Web APIs:**
- Console API (للتسجيل والتتبع)
- DOM API (للتعامل مع HTML)
- Fetch API (للتواصل مع الخوادم)
- Geolocation API (لتحديد الموقع)
- Storage API (للتخزين المحلي)

#### خصائص Console المتقدمة:

**1. console.log(), info(), warn(), error()**
- مستويات مختلفة من الرسائل
- تظهر بألوان مختلفة في Console
- يمكن تصفيتها في DevTools

**2. console.table()**
- عرض البيانات المعقدة (مصفوفات وكائنات) بشكل جدولي
- سهولة القراءة والتحليل
- خيار تحديد الأعمدة المعروضة

**3. console.group() و console.groupEnd()**
- تجميع الرسائل المرتبطة
- تنظيم أفضل للـ output
- يمكن طيها وفتحها

**4. console.time() و console.timeEnd()**
- قياس وقت تنفيذ الكود
- مفيد لتحسين الأداء
- يمكن استخدام عدة مؤقتات بأسماء مختلفة

**5. console.count() و console.countReset()**
- عد مرات تنفيذ كود معين
- مفيد في الحلقات والوظائف المتكررة

**6. console.assert()**
- اختبار الشروط
- تُظهر خطأ فقط إذا كان الشرط false

**7. console.trace()**
- عرض Stack Trace (تتبع استدعاءات الدوال)
- مفيد لفهم مسار التنفيذ

**8. console.clear()**
- مسح محتوى Console
- تنظيف الشاشة للاختبارات الجديدة

#### التنسيق المتقدم (Styling):

يمكن استخدام CSS لتنسيق رسائل Console باستخدام `%c`:

```javascript
console.log('%cنص منسق', 'CSS styles here');
```

### 💻 أمثلة وأكواد

```javascript
// ============================================
// مثال 1: مستويات الرسائل المختلفة
// ============================================

console.log("📝 رسالة عادية");
console.info("ℹ️ رسالة معلوماتية");
console.warn("⚠️ تحذير مهم");
console.error("❌ خطأ حرج");

// في المشاريع الحقيقية
function saveData(data) {
    if (!data) {
        console.error("خطأ: لا توجد بيانات للحفظ");
        return false;
    }
    
    console.info("جاري حفظ البيانات...");
    // عملية الحفظ...
    console.log("✓ تم الحفظ بنجاح");
    return true;
}

// ============================================
// مثال 2: console.table() - العرض الجدولي
// ============================================

// مصفوفة بسيطة
const fruits = ['تفاح', 'موز', 'برتقال', 'فراولة'];
console.table(fruits);

// مصفوفة من الكائنات
const employees = [
    { id: 101, name: 'أحمد', position: 'مطور', salary: 5000 },
    { id: 102, name: 'فاطمة', position: 'مصممة', salary: 4500 },
    { id: 103, name: 'محمد', position: 'مدير', salary: 7000 },
    { id: 104, name: 'سارة', position: 'محللة', salary: 5500 }
];

console.table(employees);

// عرض أعمدة محددة فقط
console.table(employees, ['name', 'salary']);

// كائن متداخل
const user = {
    personal: {
        name: 'أحمد',
        age: 28,
        city: 'القاهرة'
    },
    professional: {
        job: 'مطور ويب',
        experience: 5,
        skills: ['JavaScript', 'React', 'Node.js']
    }
};

console.table(user);

// ============================================
// مثال 3: تجميع الرسائل
// ============================================

console.group('معلومات المستخدم');
console.log('الاسم: أحمد محمد');
console.log('العمر: 28');
console.log('البلد: مصر');
console.groupEnd();

console.group('العناوين');
console.log('المنزل: شارع النيل');
console.log('العمل: مدينة نصر');
console.groupEnd();

// تجميع متداخل (Nested Groups)
console.group('بيانات الطلب');
    console.log('رقم الطلب: #12345');
    
    console.group('تفاصيل العميل');
        console.log('الاسم: محمد');
        console.log('الهاتف: 0100-000-0000');
    console.groupEnd();
    
    console.group('المنتجات');
        console.log('1. لابتوب - 15000 جنيه');
        console.log('2. ماوس - 300 جنيه');
    console.groupEnd();
    
    console.log('الإجمالي: 15300 جنيه');
console.groupEnd();

// تجميع مطوي افتراضياً
console.groupCollapsed('تفاصيل إضافية (مطوي)');
console.log('معلومة 1');
console.log('معلومة 2');
console.log('معلومة 3');
console.groupEnd();

// ============================================
// مثال 4: قياس الوقت
// ============================================

// قياس وقت تنفيذ حلقة
console.time('حلقة for');
for (let i = 0; i < 1000000; i++) {
    // عملية ما
}
console.timeEnd('حلقة for');

// قياس وقت تنفيذ وظيفة
console.time('معالجة البيانات');
function processLargeArray() {
    const arr = [];
    for (let i = 0; i < 10000; i++) {
        arr.push(i * 2);
    }
    return arr.reduce((sum, num) => sum + num, 0);
}
const result = processLargeArray();
console.timeEnd('معالجة البيانات');
console.log('النتيجة:', result);

// مقارنة بين طريقتين
console.time('الطريقة الأولى');
let sum1 = 0;
for (let i = 0; i < 100000; i++) {
    sum1 += i;
}
console.timeEnd('الطريقة الأولى');

console.time('الطريقة الثانية');
const sum2 = Array.from({ length: 100000 }, (_, i) => i).reduce((a, b) => a + b, 0);
console.timeEnd('الطريقة الثانية');

// ============================================
// مثال 5: العد التلقائي
// ============================================

function processItem(item) {
    console.count('تمت معالجة عنصر');
    // معالجة العنصر
}

['تفاح', 'موز', 'برتقال', 'عنب', 'فراولة'].forEach(processItem);

// عدادات متعددة بأسماء مختلفة
function handleRequest(type) {
    console.count(type);
}

handleRequest('GET');
handleRequest('POST');
handleRequest('GET');
handleRequest('DELETE');
handleRequest('GET');

// إعادة تعيين العداد
console.countReset('GET');
handleRequest('GET');

// ============================================
// مثال 6: التحقق من الشروط
// ============================================

const age = 15;
console.assert(age >= 18, 'خطأ: العمر يجب أن يكون 18 أو أكثر');

const user = { name: 'أحمد' };
console.assert(user.email, 'تحذير: البريد الإلكتروني مفقود');

// في وظيفة حقيقية
function divide(a, b) {
    console.assert(b !== 0, 'خطأ: لا يمكن القسمة على صفر');
    return a / b;
}

divide(10, 2);  // لا يُظهر شيء (الشرط صحيح)
divide(10, 0);  // يُظهر خطأ (الشرط خاطئ)

// ============================================
// مثال 7: تتبع المسار (Stack Trace)
// ============================================

function thirdLevel() {
    console.trace('تتبع المسار من هنا');
}

function secondLevel() {
    thirdLevel();
}

function firstLevel() {
    secondLevel();
}

firstLevel();
// سيُظهر: firstLevel → secondLevel → thirdLevel

// مثال عملي في معالجة الأخطاء
function fetchData() {
    try {
        // محاكاة خطأ
        throw new Error('فشل جلب البيانات');
    } catch (error) {
        console.error('حدث خطأ:', error.message);
        console.trace('تتبع مكان الخطأ');
    }
}

fetchData();

// ============================================
// مثال 8: التنسيق المتقدم (Styling)
// ============================================

// نص ملون
console.log('%cمرحباً بك!', 'color: #3498db; font-size: 20px;');

// عدة أنماط في نفس الرسالة
console.log(
    '%cنجاح %c✓',
    'background: #27ae60; color: white; padding: 5px 10px; border-radius: 3px; font-weight: bold;',
    'color: #27ae60; font-size: 24px;'
);

// رسالة خطأ منسقة
console.log(
    '%cخطأ %c✗',
    'background: #e74c3c; color: white; padding: 5px 10px; border-radius: 3px; font-weight: bold;',
    'color: #e74c3c; font-size: 24px;'
);

// نص كبير ملون
console.log(
    '%cJavaScript',
    'color: #f39c12; font-size: 50px; font-weight: bold; text-shadow: 3px 3px 0 #000;'
);

// رسالة بخلفية وحدود
console.log(
    '%c   Code Journey   ',
    `
        background: linear-gradient(90deg, #3498db, #9b59b6);
        color: white;
        padding: 15px 30px;
        border-radius: 10px;
        font-size: 18px;
        font-weight: bold;
        text-align: center;
        box-shadow: 0 4px 6px rgba(0,0,0,0.3);
    `
);

// ============================================
// مثال 9: console.dir() - فحص الكائنات
// ============================================

const element = document.body;

// console.log يُظهر HTML
console.log(element);

// console.dir يُظهر الكائن JavaScript
console.dir(element);

// مفيد لفحص الخصائص
console.dir(document.getElementById);

// ============================================
// مثال 10: مثال شامل - نظام تسجيل متقدم
// ============================================

class Logger {
    constructor(appName) {
        this.appName = appName;
        this.startTime = Date.now();
    }
    
    log(message, data = null) {
        const timestamp = new Date().toLocaleTimeString('ar-EG');
        console.log(
            `%c[${this.appName}] %c${timestamp} %c${message}`,
            'color: #3498db; font-weight: bold;',
            'color: #95a5a6;',
            'color: #2c3e50;'
        );
        if (data) console.log(data);
    }
    
    success(message, data = null) {
        const timestamp = new Date().toLocaleTimeString('ar-EG');
        console.log(
            `%c[${this.appName}] %c${timestamp} %c✓ ${message}`,
            'color: #27ae60; font-weight: bold;',
            'color: #95a5a6;',
            'color: #27ae60;'
        );
        if (data) console.table(data);
    }
    
    error(message, error = null) {
        const timestamp = new Date().toLocaleTimeString('ar-EG');
        console.log(
            `%c[${this.appName}] %c${timestamp} %c✗ ${message}`,
            'color: #e74c3c; font-weight: bold;',
            'color: #95a5a6;',
            'color: #e74c3c;'
        );
        if (error) {
            console.error(error);
            console.trace();
        }
    }
    
    warn(message) {
        const timestamp = new Date().toLocaleTimeString('ar-EG');
        console.log(
            `%c[${this.appName}] %c${timestamp} %c⚠ ${message}`,
            'color: #f39c12; font-weight: bold;',
            'color: #95a5a6;',
            'color: #f39c12;'
        );
    }
    
    group(title, callback) {
        console.group(`%c${title}`, 'font-size: 16px; font-weight: bold; color: #9b59b6;');
        callback();
        console.groupEnd();
    }
    
    measure(label, callback) {
        console.time(label);
        const result = callback();
        console.timeEnd(label);
        return result;
    }
    
    getUptime() {
        const uptime = ((Date.now() - this.startTime) / 1000).toFixed(2);
        return `${uptime} ثانية`;
    }
}

// استخدام النظام
const logger = new Logger('MyApp');

logger.log('بدء التطبيق...');

logger.measure('تحميل البيانات', () => {
    // محاكاة عملية
    let sum = 0;
    for (let i = 0; i < 1000000; i++) {
        sum += i;
    }
    return sum;
});

logger.success('تم تحميل البيانات بنجاح', [
    { id: 1, name: 'أحمد' },
    { id: 2, name: 'فاطمة' }
]);

logger.group('تفاصيل العملية', () => {
    logger.log('الخطوة 1: التحقق من البيانات');
    logger.log('الخطوة 2: معالجة البيانات');
    logger.log('الخطوة 3: حفظ النتائج');
});

logger.warn('الذاكرة تقترب من الحد الأقصى');

logger.error('فشل الاتصال بالخادم', new Error('Network timeout'));

console.log(`\n⏱ وقت التشغيل: ${logger.getUptime()}`);

// ============================================
// مثال 11: console.clear() - مسح الكونسول
// ============================================

console.log('رسالة 1');
console.log('رسالة 2');
console.log('رسالة 3');

// بعد 2 ثانية، يمسح الكونسول
setTimeout(() => {
    console.clear();
    console.log('تم مسح الكونسول ✨');
}, 2000);

// ============================================
// مثال 12: تطبيق عملي - مراقبة الأداء
// ============================================

class PerformanceMonitor {
    constructor() {
        this.metrics = {};
    }
    
    start(metricName) {
        this.metrics[metricName] = {
            startTime: performance.now(),
            endTime: null,
            duration: null
        };
    }
    
    end(metricName) {
        if (!this.metrics[metricName]) {
            console.error(`Metric "${metricName}" not found`);
            return;
        }
        
        this.metrics[metricName].endTime = performance.now();
        this.metrics[metricName].duration = 
            this.metrics[metricName].endTime - this.metrics[metricName].startTime;
        
        return this.metrics[metricName].duration;
    }
    
    report() {
        console.group('📊 تقرير الأداء');
        
        const metricsArray = Object.entries(this.metrics).map(([name, data]) => ({
            'العملية': name,
            'الوقت (ميلي ثانية)': data.duration ? data.duration.toFixed(2) : 'قيد التشغيل'
        }));
        
        console.table(metricsArray);
        console.groupEnd();
    }
}

// استخدام المراقب
const monitor = new PerformanceMonitor();

monitor.start('تحميل الصفحة');
// محاكاة عملية
setTimeout(() => {
    monitor.end('تحميل الصفحة');
    
    monitor.start('معالجة البيانات');
    // عملية أخرى
    for (let i = 0; i < 1000000; i++) {}
    monitor.end('معالجة البيانات');
    
    monitor.report();
}, 1000);
```

### ✍️ تاسكات عملية

1. **استكشاف جميع خصائص Console:**
   - جرّب كل خاصية من خصائص Console المذكورة
   - اكتب مثالاً عملياً لكل واحدة
   - دوّن ملاحظاتك عن متى تستخدم كل خاصية

2. **إنشاء نظام تسجيل:**
   - اصنع Class للتسجيل (Logger) بأساليب مختلفة
   - أضف ألواناً وتنسيقات لكل نوع رسالة
   - أضف Timestamp لكل رسالة

3. **قياس الأداء:**
   - اكتب 3 طرق مختلفة لنفس العملية
   - قِس وقت تنفيذ كل طريقة باستخدام console.time()
   - حدد أيها الأسرع

4. **مراقبة التطبيق:**
   - اصنع تطبيقاً بسيطاً (مثل آلة حاسبة)
   - أضف تسجيل لكل عملية
   - استخدم console.group() لتنظيم السجلات

5. **التحدي المتقدم:**
   - اصنع **Performance Dashboard** في Console:
     - يقيس وقت تحميل مكونات الصفحة
     - يعرض الن تائج في جدول منسق
     - يُحذر إذا تجاوزت عملية حد معين
     - يحفظ السجلات ويمكن عرضها لاحقاً

### 🎯 خاتمة

Console ليس مجرد أداة طباعة، بل هو **شريكك في التطوير**. إتقان خصائصه المتقدمة سيجعلك أسرع في تصحيح الأخطاء، وأفضل في تحليل الأداء، وأكثر احترافية في كتابة الكود. استخدم Console بذكاء، واجعله جزءاً لا يتجزأ من سير عملك اليومي.

### 💭 مقولة تحفيزية

> "الأدوات البسيطة في يد خبير تصنع المعجزات" - مثل ياباني
>
> Console أداة بسيطة، لكن في يديك يمكن أن تكون مفتاح فهم وحل أعقد المشكلات!

---