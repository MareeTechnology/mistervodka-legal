# MisterVodka Legal Pages

אתר סטטי עבור תנאי השימוש, מדיניות הפרטיות ומחיקת החשבון של אפליקציית מיסטר וודקה.

## מבנה ה-Repository

קובצי האתר נמצאים ישירות בשורש ה-Repository:

```text
mistervodka-legal/
├── index.html
├── styles.css
├── _headers
├── robots.txt
├── terms/
│   └── index.html
├── privacy/
│   └── index.html
├── account-deletion/
│   └── index.html
├── README.md
└── .gitignore
```

קובצי השורש הם האתר הקנוני המוכן לפריסה. קיימת גם תיקיית `public/` ישנה
וכפולה; אין לערוך אותה לצורך שינויי הייצור, והיא אינה המקור הקנוני.

## הגדרות Cloudflare Pages

```text
Production branch: main
Framework preset: None
Root directory: להשאיר ריק
Build command: exit 0
Build output directory: .
```

הנקודה (`.`) בשדה Build output directory מציינת ששורש ה-Repository הוא תיקיית האתר המוכנה לפריסה.

## כתובות לאחר הפריסה

```text
https://<project>.pages.dev/
https://<project>.pages.dev/terms/
https://<project>.pages.dev/privacy/
https://<project>.pages.dev/account-deletion/
```

## CSS

שם קובץ העיצוב הוא:

```text
styles.css
```

זהו שם תקין ומקובל. כל עמודי ה-HTML מפנים אליו באמצעות:

```html
<link rel="stylesheet" href="styles.css">  <!-- index.html -->
<link rel="stylesheet" href="../styles.css">  <!-- pages in subfolders -->
```

## כתובת קשר

```text
mareetechnology@gmail.com
```

## עדכון Git

```powershell
git add -A
git commit -m "fix: align static site structure with Cloudflare Pages"
git push
```


## פתיחה מקומית ללא שרת

הקישורים באתר הם יחסיים, ולכן ניתן לפתוח ישירות את:

```text
index.html
terms/index.html
privacy/index.html
account-deletion/index.html
```

גם באמצעות לחיצה כפולה, והעיצוב ייטען כראוי.
