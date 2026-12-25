<div align="center">

# شحن · Shahn

**EV charging app: station map, live charging session and trip planner**

[![Live demo](https://img.shields.io/badge/Live%20demo-Open-1f4d3a?style=for-the-badge)](https://abdulhadi.review/#demo/shahn) [![Portfolio](https://img.shields.io/badge/Portfolio-abdulhadi.review-b9a779?style=for-the-badge)](https://abdulhadi.review)

`React 19` · `TypeScript` · `Vite` · `CSS Modules` · `SVG`

<img src="docs/cover.webp" alt="Shahn screenshot" width="900" />

</div>

---

<div dir="rtl" align="right">

## عن المشروع

**شواحن السيارات الكهربائية** · 2026

نموذج واجهة لتطبيق هاتف يساعد سائق السيارة الكهربائية على اختيار منفذ متاح ومتابعة الشحن وتخطيط الطريق، ببيانات وهمية بالكامل.

**المشكلة:** لا يعرف السائق أي منفذ متاح ومناسب لسيارته، ولا كم سيدفع، ولا أين يتوقف في الرحلات الطويلة.

**الحل:** خريطة بحالة كل منفذ، وجلسة شحن تعرض النسبة والقدرة والتكلفة لحظة بلحظة، ومخطط يقترح محطات التوقف.

### أبرز المزايا

- خريطة وقائمة محطات مع تصفية حسب نوع المنفذ وتوفر محاكى يمكن إيقافه
- جلسة شحن بمسطرة للبطارية والهدف مع إيقاف مؤقت وإنهاء بعد التأكيد
- مخطط رحلة يقترح محطات التوقف ومدتها وتكلفتها ويحفظ الخطة
- محفظة تضيف الرصيد وتخصم تكلفة كل جلسة، مع ضبط بيانات سيارتك
- سجل جلسات قابل للبحث والتصدير CSV مع إيصال يبين الضريبة والبدء بسجل فارغ

</div>

---

## Run locally

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # type-check and build to dist/
```

An interactive prototype from my portfolio. Demo data is generated in the browser and saved to localStorage only.


---

Designed and built by **Abdulhadi Almohammad** ([@abood352](https://github.com/abood352)) · [abdulhadi.review](https://abdulhadi.review)
