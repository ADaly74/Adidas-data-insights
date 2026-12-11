# 👟 Adidas Data Insights & Sales Performance

لوحة تحكم تفاعلية متعددة الصفحات (Multi-Page Dashboard) لتحليل مبيعات وأرباح شركة Adidas، تم تصميمها باستخدام **Power BI**، وتغطي أداء المنتجات، المناطق، والأرباح بشكل تفصيلي.

![Home Page](Screenshot%202026-09-12%20212814.png)

---

## 🎯 نظرة عامة

اللوحة عبارة عن تجربة تصفح كاملة (Start Page + عدة صفحات تحليل) تعرض أداء مبيعات Adidas من زوايا مختلفة: نظرة عامة، تحليل المنتجات، تحليل المناطق، وتحليل الأرباح، مع فلاتر مشتركة لكل صفحة (اليوم، الشهر، السنة، المنطقة).

---

## 🧩 المكونات الرئيسية

### 🔍 الفلاتر (Filters) — متاحة في كل الصفحات
- **Day**
- **Month**
- **Year**
- **Region**

### 📈 المؤشرات الرئيسية (KPIs) — ثابتة في كل صفحة
| المؤشر | القيمة |
|---|---|
| إجمالي المبيعات (Total Sales) | 900M |
| إجمالي الكمية (Total Quantity) | 2M |
| إجمالي الربح (Total Profit) | 332M |
| متوسط هامش الربح (Avg Profit Margin) | 0.42 |
| عدد الموزعين (# of Retailers) | 9,648 |

---

## 📑 صفحات اللوحة (Dashboard Pages)

### 1️⃣ الصفحة الرئيسية (Home / Start)
![Home Page](Screenshot%202026-09-12%20212814.png)
صفحة بداية تعريفية بعنوان "Adidas Data Insights & Sales Performance" مع زر Start للدخول إلى التحليل.

### 2️⃣ نظرة عامة (Overview)
![Overview Page](Screenshot%202026-09-12%20212858.png)
- **Sales per Month**: اتجاه المبيعات الشهري، بأعلى قيمة في يوليو (95M).
- **Sales per Region**: الغرب (West) الأعلى مبيعًا بـ 270M.
- **Sales per Method**: In-store تتصدر بنسبة 39.63%، تليها Outlet بـ 32.85%، ثم Online بـ 27.52%.
- **Sales per Product**: أحذية الشارع الرجالي (Men's Street Footwear) الأعلى مبيعًا بـ 209M.

### 3️⃣ تحليل المنتجات (Product Analysis)
![Product Analysis Page](Screenshot%202026-09-12%20212915.png)
- **Sales by Product & Profit by Product**: ترتيب المنتجات من الأعلى للأقل مبيعًا وربحًا.
- **Top 5 Products**: يتصدرها Men's Street Footwear بـ 209M.
- **Units Sold by Product**: أعلى كمية مبيعة لـ Men's Street Footwear بـ 0.59M وحدة.

### 4️⃣ تحليل المناطق (Region Analysis)
![Region Analysis Page](Screenshot%202026-09-12%20212941.png)
- **Sales & Profit by Region**: منطقة الغرب (West) الأعلى مبيعًا وربحًا (27% من الأرباح).
- **Bottom 5 Performing Regions**: عرض بالمقارنة العكسية لأداء المناطق.
- **Units Sold by Region**: إجمالي 2.5M وحدة مباعة على مستوى كل المناطق.

### 5️⃣ تحليل الأرباح (Profit Analysis)
![Profit Analysis Page](Screenshot%202026-09-12%20213006.png)
- **Profit by Product**: من 83M لـ Men's Street Footwear إلى 39M لـ Women's Athletic Footwear.
- **Profit by Category (Region)**: الغرب يتصدر بـ 90M.
- **Profit by Year**: نمو ملحوظ من 63M في 2020 إلى 269M في 2021.

---

## 🛠️ الأدوات المستخدمة
- **Power BI Desktop** لإنشاء وتصميم اللوحة
- مصدر البيانات: ملف مبيعات Adidas يحتوي على بيانات المنتجات، المناطق، الموزعين، والفترات الزمنية

---

## 🚀 كيفية الاستخدام
1. افتح ملف `.pbix` باستخدام Power BI Desktop.
2. ابدأ من صفحة Home واضغطي على زر Start للدخول للتحليل.
3. استخدمي الفلاتر العلوية (Day, Month, Year, Region) وتنقلي بين الصفحات من القائمة الجانبية.

---

## 📌 ملاحظات
- جميع القيم المعروضة في هذه اللوحة هي بيانات تحليلية لأغراض العرض والتدريب.
- يمكن تعديل مصدر البيانات لربط اللوحة ببيانات مبيعات حقيقية.

---

## 👤 المطوّر
تم تصميم هذا المشروع كجزء من أعمال تحليل البيانات وتصور المعلومات (Data Visualization).
