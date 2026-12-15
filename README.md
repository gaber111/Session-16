![Session 16 – Bootstrap 6 Class Reference](banner.jpg)

# Session 16 – Bootstrap 6 Class Reference

**A written reference for the Bootstrap 6 classes covered in the lecture: layout, tables, content and forms.**

![Bootstrap 6.0.0-alpha.2](https://img.shields.io/badge/Bootstrap%206.0.0-alpha.2-1f2937?style=flat-square) ![Markdown / PDF](https://img.shields.io/badge/Markdown%20/%20PDF-1f2937?style=flat-square)

## 📖 1. Project Overview

This session was documentation rather than a page. The lecture covered how to read the Bootstrap documentation, and then the classes for tables, content and forms.

The deliverable is a reference written while following the lecture: each class with what it does, grouped by area, so it can be used while building the next tasks. It is kept as plain text and as a PDF.

## 📁 2. Project Structure

```text
📦 Session-16
 ┣ 📜 CLASSES.pdf
 ┣ 📜 CLASSES.txt
```

### File Description

| File / Folder | Description |
| --- | --- |
| `CLASSES.pdf` | The same reference as a PDF. |
| `CLASSES.txt` | The class reference in plain text. |

## 🛠️ 3. Concepts Used

### 3.1 Reading the documentation

The lecture’s first point was method, not classes: every topic on the Bootstrap site shows the finished result first and the HTML underneath, and the fastest way to understand a class is to remove it and refresh.

| Tag / Property | Description |
| --- | --- |
| `Guides / Layout / Content / Forms / Components` | The sections the documentation is divided into. |
| `Copy the example` | The workflow the site is built around. |

```text
=== How to read the docs (the lecture's main point) ===
- موقع البوتستراب مقسّم لـ: Guides — Customize — Layout — Content — Forms — Components — Helpers. — كل قسم جواه توبيكس، والهدف إنك تتعلم تقرا التوبيك وتوصل للحاجة اللي انت عايزها لوحدك.
- كل مثال في الموقع بنفس النمط: الشكل الجاهز الأول، وتحته كود HTML بتاعه، تاخده كوبي وتشتغل بيه. — مفيش ملف HTML بتنزله من الموقع: انت اللي بتكتب الـ HTML، والموقع بيديك الشكل والكلاس.
- لو مش فاهم كلاس بيعمل إيه: شيله من الكود واعمل Refresh وشوف إيه اللي اتغير. — دي أسرع طريقة تعرف وظيفة أي كلاس أو خاصية، وبنفس الطريقة تعرف الفرق بين كلاس وكلاس.
- التنزيل بيتم مرة واحدة: bootstrap.min.css + bootstrap.bundle.min.js، وتتحط في فولدر css وفولدر js. — اللينكات بتتغير مع كل فيرجن، فالأسلم تنزّل الملفات مرة وتحطها في فولدر المكتبات بتاعك.
- الثيم: data-bs-theme="light" أو "dark" على html أو على أي عنصر لوحده. — لو مكتبتهاش، الصفحة بتاخد ثيم نظام المستخدم. تقدر تقلب جزء معيّن بس (زي الجدول) لوحده.
```

### 3.2 Layout classes

The grid classes from the previous session, written down together with the gutter and offset helpers.

| Tag / Property | Description |
| --- | --- |
| `container / container-fluid` | Fixed-width and full-width containers. |
| `row / col-*` | The grid line and the columns. |
| `g-3 / gx-3 / gy-2` | The gutters between columns and rows. |

```text
container / container-fluid                             حاوية بعرض ثابت بيتغيّر مع كل شاشة / حاوية بعرض 100% من الشاشة
row                                                     الصف اللي بيتحط جواه الأعمدة
col / col-12 / col-6 / col-auto                         عمود متساوي العرض / 12 عمود / 6 أعمدة / بعرض محتواه بس
md:col-6 / lg:col-4 / sm:col-12                         نفس العمود بس يبدأ يشتغل من بريك معيّن وطالع — في 6 البادئة بنقطتين
g-3 / gx-3 / gy-2 / g-0                                 المسافة بين الأعمدة والصفوف (gutter)
offset-2 / md:offset-1                                  إزاحة العمود بعدد أعمدة فاضية قبله
```

### 3.3 Table classes

The table modifiers, each with the visual change it makes.

| Tag / Property | Description |
| --- | --- |
| `table` | The base table styling. |
| `table-striped` | Alternating row colours. |
| `table-hover / table-bordered` | Pointer highlight and cell borders. |

```text
table-striped                                           صفوف مخططة: صف فاتح وصف غامق بالتبادل
table-striped-columns                                   نفس الفكرة بس على الأعمدة بدل الصفوف
table-hover                                             لون للصف اللي الماوس واقف عليه
table-active                                            يعلّم صف أو خلية إنها المفعّلة/المحددة
table-bordered                                          حدود على كل خلية من كل النواحي
table-borderless                                        يشيل الحدود خالص (الجدول من غير خطوط)
```

### 3.4 Form classes

The form controls and their sizing and validation states.

| Tag / Property | Description |
| --- | --- |
| `form-control` | The standard input styling. |
| `form-label / form-select` | Labels and select controls. |

```text
form-control                                            أهم كلاس في الفورم: يظبط input و textarea و select — عرض 100%، بورد، راديوس، بادينج، فونت، وفوكس ستيت
form-control-sm / form-control-lg                       حجم صغير / كبير للحقل (الافتراضي 16px)
form-control-plaintext                                  الحقل يبان كنص عادي من غير إطار ولا خلفية (للعرض بس)
form-control-color                                      حقل اختيار لون (input type=color)
form-control-caret                                      سهم القائمة المنسدلة في الـ select
form-label                                              ستايل الليبل اللي فوق الحقل
```

## ✅ 4. What I Learned

- How the Bootstrap documentation is organised and how to read a topic.
- That removing a class is the quickest way to learn what it does.
- The table and form class families, grouped instead of scattered.
- Keeping a personal reference for the classes actually used.

## 🧰 5. Technologies

| Technology | Used for |
| --- | --- |
| Bootstrap 6.0.0-alpha.2 | The documented framework |
| Markdown / PDF | The reference format |

## 🖼️ 6. Screenshots

| Desktop | Mobile |
| --- | --- |
| ![Desktop](screenshot.jpg) | — |

## ▶️ 7. How to Run

Open `index.html` in any modern browser — no install and no build step.

## 👤 Author

**Ahmed Gaber** — Computer Science Student

<p>
  <a href="https://github.com/gaber111"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-gaber111-181717?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/ahmed-gaber-0424bb344"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-Ahmed%20Gaber-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
  <a href="mailto:ahmed.kh.gaber@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-ahmed.kh.gaber%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white"></a>
</p>

- GitHub: [github.com/gaber111](https://github.com/gaber111)
- LinkedIn: [ahmed-gaber-0424bb344](https://www.linkedin.com/in/ahmed-gaber-0424bb344)
- Email: [ahmed.kh.gaber@gmail.com](mailto:ahmed.kh.gaber@gmail.com)

---

*Course work for the Creativa Front-End track.*
