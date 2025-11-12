<img width="1243" height="626" alt="image" src="https://github.com/user-attachments/assets/f3006c7e-fb4c-46c5-83fc-dbb850525ee8" />

<img width="1223" height="662" alt="image" src="https://github.com/user-attachments/assets/ebd72c99-bbb7-4921-bb3f-29114f300c08" />




🧩 פרויקט Drag & Drop

### חלק ממסלול הלימוד בקורס JavaScript

---

🎯 מטרת הפרויקט

בפרויקט זה נלמד כיצד לגרור ולשחרר אלמנטים (Drag & Drop) בעזרת **JavaScript**, תוך שימוש באירועים (Events) ובמניפולציה על ה־DOM.

---

🧠 מה אנחנו לומדים

* איך לבחור אלמנטים מה־DOM (`querySelector`, `querySelectorAll`)
* איך להאזין לאירועים (Event Listeners)
* מהם **אירועי גרירה** – `dragstart`, `dragend`, `dragover`, `dragenter`, `dragleave`, `drop`
* איך להשתמש ב־`preventDefault()` כדי לאפשר שחרור אלמנט
* איך לשנות עיצוב בזמן גרירה (שימוש ב־CSS Classes)
* איך לעצב תמונה כרקע ולוודא שהיא נכנסת במלואה לריבוע (`background-size: contain`)

---

🧩 מבנה הקבצים

```
📁 drag-n-drop
├── index.html     ← מבנה הדף (5 ריבועים)
├── style.css      ← עיצוב רקע, צבעים ואנימציות גרירה
└── script.js      ← לוגיקת הגרירה והשחרור
```

---

 🧱 הסבר השלבים

### 1️⃣ HTML

הקובץ יוצר 5 קופסאות (`div.empty`), ובתוך הראשונה יש קובייה נגררת (`div.fill`):

```html
<div class="empty">
  <div class="fill" draggable="true"></div>
</div>
<div class="empty"></div>
<div class="empty"></div>
<div class="empty"></div>
<div class="empty"></div>
```

---

### 2️⃣ CSS

מעצב את הקופסאות והתמונה:

```css
.fill {
  background-image: url("https://images.unsplash.com/photo-1762781095102-ad9ed5e23f95?..."); 
  width: 145px;
  height: 145px;
  cursor: pointer;
  background-size: contain; 
  background-position: center;
  background-repeat: no-repeat;
}
```

* `.hold` – מצב של אלמנט בזמן גרירה.
* `.hovered` – כשעוברים מעל קופסה אחרת.
* `.invisible` – מסתיר את האלמנט לזמן קצר בזמן גרירה.

---

### 3️⃣ JavaScript

כאן אנחנו לומדים לעבוד עם **אירועים על האלמנט הנגרר והקופסאות**.

```js
const fill = document.querySelector(".fill");
const empties = document.querySelectorAll(".empty");

fill.addEventListener("dragstart", dragStart);
fill.addEventListener("dragend", dragEnd);

for (const empty of empties) {
  empty.addEventListener("dragover", dragOver);
  empty.addEventListener("dragenter", dragEnter);
  empty.addEventListener("dragleave", dragLeave);
  empty.addEventListener("drop", dragDrop);
}
```

**הסבר קצר לכל פונקציה:**

| פונקציה       | תפקיד                                       |
| ------------- | ------------------------------------------- |
| `dragStart()` | מתחילה את הגרירה ומוסיפה עיצוב זמני.        |
| `dragEnd()`   | מחזירה את האלמנט לעיצוב המקורי אחרי השחרור. |
| `dragOver(e)` | מונעת את ההתנהגות הרגילה כדי לאפשר Drop.    |
| `dragEnter()` | מוסיפה עיצוב כשהעכבר מעל תיבה.              |
| `dragLeave()` | מסירה את העיצוב כשעוזבים את התיבה.          |
| `dragDrop()`  | משחררת את האלמנט לתוך התיבה החדשה.          |

---

## 💡 תרגול נוסף

1. נסו להוסיף **כמה תמונות שונות** ולתת לכל אחת מחלקה (`.fill1`, `.fill2` וכו’).
2. הוסיפו **נקודות** לכל גרירה מוצלחת (למשל משתנה `score`).
3. הוסיפו טיימר למשחקון Drag & Drop.

---

## 📷 קרדיט תמונה

צילום: Quan Jing – מאתר [Unsplash](https://unsplash.com)
רישיון שימוש חופשי תחת Unsplash License.

---

## ✅ סיכום

זהו פרויקט חינוכי נהדר לתרגול:

* עבודה עם ה־DOM
* אירועי משתמש
* עיצוב דינמי ב־CSS
* הבנה של אינטראקציה אמיתית בין JavaScript ו־HTML


