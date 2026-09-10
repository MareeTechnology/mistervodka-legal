# MisterVodka Legal — Release Alignment for Stores (Google Places / Geoapify / SMS)

## Objective

Update the canonical MisterVodka legal pages so they accurately reflect the production-candidate app and backend before the Google Play / App Store submission.

This is a **static legal-site content correction only**. Do not redesign the site, change application code, change Firebase, or alter Cloudflare configuration.

Repository expected from the supplied snapshot:

```text
mistervodka-legal
```

Branch:

```text
main
```

Required committed baseline:

```text
HEAD == origin/main == 1a6935ea0fd62a754f66f2a6003195bd72af008a
```

Required baseline working tree:
- clean except for this task file itself under `docs/codex-tasks/` if the user places it there.

The repository README states that the **root files are canonical production files** and `public/` is an old duplicate. Respect that contract.

Do not commit, push, deploy, or edit the legacy `public/` tree.

---

## 1. Scope

Expected production-file changes:

```text
privacy/index.html
terms/index.html
```

Do not modify unless objectively required:

```text
index.html
account-deletion/index.html
styles.css
_headers
robots.txt
README.md
public/**
```

Do not change:
- company legal name;
- physical address;
- phone number;
- existing legal/privacy contact email;
- account-deletion flow;
- styling/layout/navigation structure.

If source inspection reveals a blocker outside this scope, report it instead of expanding silently.

---

## 2. Current release facts to reflect

The current production candidate works as follows:

### Account authentication
- User account authentication is handled through Firebase Phone Authentication / OTP as part of account login/registration.
- The current checkout flow does **not** require a separate 019 OTP for each order.

### Operational SMS
- The SMS provider 019 is used for operational/order-related messages, including customer order confirmation after an order is received.
- Do not describe 019 as the provider that verifies every order by OTP.

### Address suggestions
- Google Places API (New) is used server-side to provide address autocomplete/suggestions.
- The app displays the required `Google Maps` attribution with the suggestions.
- Google Place Details / Google geometry are not used for the custom delivery polygon check.

### Delivery-address geocoding
- After the user selects an address, the selected address may be sent server-side to Geoapify for geocoding / delivery-area eligibility.
- Geoapify coordinates are used transiently on the server when sufficiently reliable.
- Raw provider coordinates are not stored as part of the order or delivery proof.
- The order stores the user-selected delivery address as required to fulfill the order.

### Geoapify plan
- Current use is on the Geoapify Free plan.
- Geoapify attribution and OpenStreetMap attribution must be present on the public legal surface.

---

## 3. `privacy/index.html` — exact content changes

### 3.1 Last-updated date

Replace:

```text
עודכן לאחרונה: 18 באוגוסט 2026
```

with:

```text
עודכן לאחרונה: 10 בספטמבר 2026
```

Only on the canonical privacy page.

---

### 3.2 Replace the current address-search data row

Current concept:

```text
חיפוש כתובת
טקסט שהמשתמש מקליד ופרטי מקום שמתקבלים מ־Google Places לצורך השלמת כתובת ובדיקת אזור משלוח.
```

Replace that row with the following content, preserving the existing `<dl class="data-list">` structure:

```text
חיפוש ובדיקת כתובת

טקסט שהמשתמש מקליד לצורך חיפוש כתובת עשוי להישלח ל־Google Places לצורך הצגת הצעות להשלמת כתובת. לאחר בחירת כתובת, הכתובת הנבחרת עשויה להישלח ל־Geoapify לצורך המרתה למיקום גאוגרפי ובדיקת התאמתה לאזורי המשלוח. הקואורדינטות המשמשות לבדיקה מעובדות בצד השרת ואינן נשמרות כחלק מפרטי ההזמנה או הוכחת הזכאות למשלוח.
```

Keep the existing notice that the app does not request GPS/location permission.

---

### 3.3 Update the “כיצד המידע מתקבל” address-source bullets

Replace the current Google-Places-only address bullet with two clear bullets:

```text
מידע מ־Google Places לצורך הצגת הצעות להשלמת כתובת שהמשתמש מקליד.
```

and:

```text
מידע שמתקבל מ־Geoapify לאחר בחירת כתובת, לצורך המרת הכתובת למיקום גאוגרפי ובדיקת התאמתה לאזורי המשלוח.
```

Do not imply that Geoapify receives GPS location.

---

### 3.4 Update the service-provider list

Keep the Firebase, Waze and Cloudflare entries.

Change the Google entry to:

```text
Google Maps Platform / Google Places — הצגת הצעות להשלמת כתובת במהלך הזנת כתובת.
```

Add a new Geoapify entry:

```text
Geoapify — המרת הכתובת הנבחרת למיקום גאוגרפי לצורך בדיקת התאמתה לאזורי המשלוח.
```

Replace the existing 019 entry:

```text
ספק SMS ‏019 — שליחה ואימות של קוד לצורך אימות הזמנה.
```

with:

```text
ספק SMS ‏019 — שליחת מסרונים תפעוליים הקשורים להזמנות, לרבות אישורי קליטת הזמנה.
```

Do not claim that 019 performs account authentication.

---

### 3.5 Add provider privacy / attribution text

Immediately after the service-provider list, add concise public disclosures/links using the existing `.text-link` styling.

Include:

```text
השימוש ב־Google Maps Platform וב־Google Places כפוף למדיניות הפרטיות של Google.
```

Link `מדיניות הפרטיות של Google` to:

```text
https://policies.google.com/privacy
```

Also include a concise Geoapify privacy link, e.g.:

```text
מידע על אופן הטיפול של Geoapify בבקשות API מופיע במדיניות הפרטיות של Geoapify.
```

Link it to:

```text
https://www.geoapify.com/privacy-policy/
```

Then include the required Free-plan/data-source attribution exactly and visibly:

```html
<p>
  Powered by
  <a class="text-link" href="https://www.geoapify.com/" target="_blank" rel="noopener noreferrer">Geoapify</a>
  ·
  <a class="text-link" href="https://www.openstreetmap.org/copyright" target="_blank" rel="noopener noreferrer">© OpenStreetMap contributors</a>
</p>
```

Do not add Geoapify attribution next to Google autocomplete UI in the legal site; this legal disclosure is for Geoapify geocoding, not Google suggestions.

---

## 4. `terms/index.html` — exact content changes

### 4.1 Last-updated date

Replace:

```text
עודכן לאחרונה: 18 באוגוסט 2026
```

with:

```text
עודכן לאחרונה: 10 בספטמבר 2026
```

---

### 4.2 Rename section 8 to remove obsolete “order verification” wording

In the table of contents replace:

```text
תשלום ואימות הזמנה
```

with:

```text
תשלום ואישור הזמנה
```

Change the section heading:

```html
<h2>8. תשלום ואימות הזמנה</h2>
```

to:

```html
<h2>8. תשלום ואישור הזמנה</h2>
```

---

### 4.3 Replace the obsolete per-order SMS OTP paragraph

Remove the current paragraph that says the app may require SMS verification **for order verification**:

```text
לצורך אימות הזמנה, אבטחה ומניעת שימוש לרעה, האפליקציה עשויה לדרוש אימות באמצעות קוד SMS. קוד האימות מיועד למשתמש בלבד ואין למסור אותו לצד שלישי.
```

Replace it with:

```text
לצורך אבטחת השירות ומניעת שימוש לרעה, אימות המשתמש נעשה במסגרת חשבון המשתמש, כמפורט בסעיף 4. לאחר קליטת הזמנה עשוי להישלח מסרון תפעולי המאשר את קליטתה. החברה רשאית להפעיל אמצעי אימות ואבטחה סבירים נוספים כאשר הדבר נדרש.
```

Keep the following paragraph stating that an order is considered received only after the required app steps are completed and the system confirms it.

---

### 4.4 Update third-party-services disclosure

Keep section 16 structure, but make the current providers explicit enough to match production.

The first paragraph should state that the app uses third-party services including:

```text
Google Firebase
Google Maps Platform / Google Places
Geoapify
SMS services
Waze
Cloudflare/infrastructure services
```

Do not add implementation secrets, API keys, endpoints or internal architecture.

---

### 4.5 Add mandatory Google Maps end-user terms/privacy notice

Inside section 16, add a separate paragraph:

```text
האפליקציה כוללת תכונות ותוכן של Google Maps Platform ו־Google Places. השימוש בתכונות ובתוכן אלה כפוף לתנאים הנוספים למשתמשי Google Maps/Google Earth ולמדיניות הפרטיות של Google.
```

Link:

`התנאים הנוספים למשתמשי Google Maps/Google Earth`

to:

```text
https://maps.google.com/help/terms_maps/
```

Link:

`מדיניות הפרטיות של Google`

to:

```text
https://policies.google.com/privacy
```

Use the existing `.text-link` class and safe external-link attributes where appropriate.

This is required because the application includes Google Maps/Places features/content.

---

### 4.6 Add Geoapify terms/privacy reference in section 16

Add a concise paragraph stating that selected-address geocoding may use Geoapify and that use of that service is subject to its applicable terms/privacy policy.

Link to:

```text
https://www.geoapify.com/terms-and-conditions/
https://www.geoapify.com/privacy-policy/
```

Do not overstate the relationship and do not imply Geoapify supplies Google autocomplete suggestions.

---

### 4.7 Fix the existing duplicate rewards sentence

In section 10 there is an existing accidental duplicate:

```text
מונחים כגון „מטבע”, „שקל”, „שקלים”, „יתרה” או ניסוחים דומים בהקשר של משחקים וארנק מתארים
מונחים כגון „מטבע”, „שקל”, „שקלים”, „יתרה” או ניסוחים דומים בהקשר של משחקים וארנק מתארים
```

Remove one duplicate line so the sentence appears only once.

Do not otherwise rewrite the rewards/legal language.

---

## 5. Files that must remain unchanged

Do not edit:

```text
public/**
account-deletion/index.html
index.html
styles.css
_headers
robots.txt
README.md
```

The account-deletion page remains valid for the current release.

Do not change legal company identity/contact data in this task.

---

## 6. Validation requirements

Before editing, verify:

```text
git branch --show-current
git rev-parse HEAD
git rev-parse origin/main
git rev-list --left-right --count HEAD...origin/main
git status --short --untracked-files=all
```

Expected committed baseline:

```text
main
1a6935ea0fd62a754f66f2a6003195bd72af008a
0 0
```

The task file itself is an allowed untracked file if present.

After implementation, validate at minimum:

1. `git diff --check`
2. Only `privacy/index.html`, `terms/index.html`, and the task file are changed/untracked.
3. `public/**` is untouched.
4. Both canonical HTML files remain valid UTF-8 and retain `lang="he" dir="rtl"`.
5. Existing relative navigation links remain present.
6. Privacy page contains:
   - `Geoapify`
   - `https://www.geoapify.com/privacy-policy/`
   - `https://www.geoapify.com/`
   - `https://www.openstreetmap.org/copyright`
   - `https://policies.google.com/privacy`
7. Terms page contains:
   - `https://maps.google.com/help/terms_maps/`
   - `https://policies.google.com/privacy`
   - `https://www.geoapify.com/terms-and-conditions/`
   - `https://www.geoapify.com/privacy-policy/`
8. Obsolete wording is absent:
   - `שליחה ואימות של קוד לצורך אימות הזמנה`
   - `לצורך אימות הזמנה, אבטחה ומניעת שימוש לרעה`
9. `תשלום ואישור הזמנה` appears in both the TOC and section 8 heading.
10. The duplicated rewards sentence exists only once.
11. No credentials, API keys, tokens, Firebase secrets or provider responses are added.
12. No styling/layout regression is introduced.

If a simple local static server is available, open/verify:

```text
/
privacy/
terms/
account-deletion/
```

Do not require network access for the core validation.

---

## 7. Final report

Return:

1. baseline branch/HEAD/origin/divergence;
2. exact files changed;
3. concise summary of privacy changes;
4. concise summary of terms changes;
5. confirmation the canonical root was changed and `public/` was untouched;
6. confirmation legal identity/contact data was preserved;
7. validation performed/results;
8. `git diff --check`;
9. `git diff --stat`;
10. `git diff --name-status`;
11. `git status --short --untracked-files=all`;
12. any remaining legal/store caveat.

Leave everything unstaged and uncommitted for human review.

Do not push or deploy. Cloudflare Pages deployment will be handled only after human review and a later explicit commit/push.
