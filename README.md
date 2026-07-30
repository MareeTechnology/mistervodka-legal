# MisterVodka Legal Pages

אתר סטטי מינימלי עבור מסמכי הפרטיות ומחיקת החשבון של אפליקציית מיסטר וודקה.

## שם ה-Repository

```text
mistervodka-legal
```

## לפני פרסום — חובה

החליפו בכל הקבצים את כתובת הפלייסהולדר:

```text
privacy@mistervodka.invalid
```

בכתובת אימייל ציבורית, פעילה ונבדקת באופן שוטף.

אפשר לבצע חיפוש והחלפה בכל ה-Repository.

**אין למסור ל-Google Play כתובת URL של האתר כל עוד כתובת הפלייסהולדר עדיין מופיעה.**

## מבנה

```text
public/
├── index.html
├── styles.css
├── _headers
├── robots.txt
├── privacy/
│   └── index.html
└── account-deletion/
    └── index.html
```

## כתובות לאחר פריסה

בהנחה ש-Cloudflare מספקת דומיין כגון:

```text
https://mistervodka-legal.pages.dev
```

כתובת מדיניות הפרטיות:

```text
https://mistervodka-legal.pages.dev/privacy/
```

כתובת מחיקת החשבון:

```text
https://mistervodka-legal.pages.dev/account-deletion/
```

## יצירת Repository ודחיפה ל-GitHub

צרו ב-GitHub Repository ציבורי ריק בשם:

```text
mistervodka-legal
```

לאחר מכן מתוך תיקיית הפרויקט:

```powershell
git init
git add .
git commit -m "chore: add MisterVodka legal pages"
git branch -M main
git remote add origin https://github.com/MareeTechnology/mistervodka-legal.git
git push -u origin main
```

## חיבור ל-Cloudflare Pages

1. פתחו Cloudflare Dashboard.
2. עברו אל **Workers & Pages**.
3. בחרו **Create application → Pages → Connect to Git**.
4. בחרו את `mistervodka-legal`.
5. Framework preset: `None`.
6. Build command: להשאיר ריק.
7. Build output directory:
   ```text
   public
   ```
8. בצעו Deploy.

## Google Play Console

בשדה מדיניות הפרטיות הזינו את כתובת `/privacy/`.

בשדה מחיקת חשבון ונתונים הזינו את כתובת `/account-deletion/`.

## תוכן ומגבלות

- המפעיל: חברת מיסטר וודקה בע״מ.
- אין כרגע עיבוד של פרטי כרטיס אשראי באפליקציה.
- אין הרשאת GPS או איסוף מיקום מכשיר.
- קיימת השלמת כתובת באמצעות Google Places לפי טקסט שהמשתמש מקליד.
- רכישת אלכוהול וקבלת מוצרים מוגבלי גיל מיועדות לבני 18 ומעלה ובכפוף להצגת תעודה מזהה.
- האתר מצהיר שמוצרי טבק או ניקוטין אינם נמכרים באפליקציה; אביזרים ללא טבק או ניקוטין עשויים להופיע.
- מחיקת החשבון אינה בהכרח מוחקת היסטוריית הזמנות ורשומות שנדרש לשמור מסיבות חוקיות, חשבונאיות או אבטחתיות.

## הערה

הנוסח מבוסס על Audit טכני של הקוד ועל המידע שנמסר על ידי בעלת האפליקציה.
זהו נוסח תפעולי מותאם ליישום הקיים ואינו מחליף ייעוץ משפטי פרטני.
