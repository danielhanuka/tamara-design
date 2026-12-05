<div dir="rtl">

# צד השרת

צד השרת הוא אותו שרת Next.js שמרנדר את הדפים: 20 מטפלי נתיבים (route handlers) תחת `src/app/api`,
`src/app/admin` ו-`src/app/og`, שרצים על Node.js ב-Cloud Run מאחורי Firebase App Hosting. כל מטפל הוא קובץ דק
שמעביר את העבודה למודול תכונה (`src/features/*`), וכל מודול מסתיר את הקלט/פלט שלו מאחורי תלויות שאפשר להזריק,
כך שהלוגיקה נבדקת בבדיקות יחידה. הקוראים מתחלקים לארבע רמות אמון, ולכל אחת הגנה משלה: מבקרים אנונימיים (בדיקת
Origin, App Check, הגבלות קצב), אנשי צוות מחוברים (בדיקת Origin ועוגיית `__session` מאומתת, claim בשם `role`
ורשימת היתרים), המתזמנים והתורים של Google עצמה (טוקן OIDC עבור `tamara-tasks`), ו-Printful (חתימת HMAC). עבודת
רקע רצה על Cloud Scheduler; ההתראות נשלחות ב-Web Push וב-Gmail, תוך כיבוד שעות שקט ומצב שבת.

[מדריך המערכת](README.md) · [צד הלקוח](frontend.md) · **צד השרת** · [תשתית](infrastructure.md) · [נתונים](data.md)

## מטפלי הנתיבים וההגנות שלהם

### נקראים מהדפדפן

</div>

```mermaid
flowchart LR
  V(["מבקר"])
  T(["תמרה<br/>אפליקציית הניהול<br/>PWA"])
  subgraph public["ציבורי"]
    INQ["POST /api/inquiries"]
    MEDIA["GET /api/media/[...path]"]
    HEALTH["GET /api/health"]
    OG["GET /og/default.png"]
  end
  subgraph session["אימות וסשן"]
    SESS["POST, DELETE /api/auth/session"]
    TOK["POST /admin/session-token"]
    SW["GET /admin/sw.js"]
  end
  subgraph admin["ממשק הניהול"]
    IMG["POST /api/admin/images"]
    REV["POST /api/admin/revalidate"]
    PSUB["POST, DELETE /api/admin/push-subscription"]
    PTEST["POST /api/admin/push-test"]
    AI["POST /api/admin/ai-listing"]
    PFQ["POST /api/admin/orders/[id]/printful"]
  end
  G1{{"Origin<br/>מגבלת גודל גוף הבקשה<br/>App Check · Zod<br/>מכסה כללית · הגבלת קצב"}}
  G2{{"הנתיב חייב להיות בתבנית<br/>name-WIDTH.avif<br/>או<br/>name-WIDTH.webp"}}
  G3{{"Origin · Google ID token<br/>דוא״ל מאומת · רשימת היתרים"}}
  G4{{"Origin · __session · role claim<br/>עוגייה מאומתת · תפקיד תקף<br/>הדוא״ל עדיין ברשימת ההיתרים"}}
  V --> G1 --> INQ
  V --> G2 --> MEDIA
  V --> HEALTH
  V --> OG
  T --> G3 --> SESS
  T --> G4
  G4 --> TOK
  G4 --> admin
  T --> SW
  classDef person fill:#571e32,stroke:#391012,color:#fef7f6
  classDef route fill:#c88e90,stroke:#571e32,color:#391012
  classDef guard fill:#9a4f48,stroke:#391012,color:#fef7f6
  class V,T person
  class INQ,MEDIA,HEALTH,OG,SESS,TOK,SW,IMG,REV,PSUB,PTEST,AI,PFQ route
  class G1,G2,G3,G4 guard
  style public fill:#c88e9018,stroke:#b1716b
  style session fill:#c88e9018,stroke:#b1716b
  style admin fill:#c88e9018,stroke:#b1716b
```

<div dir="rtl">

### נקראים מ-Google Cloud ומ-Printful

</div>

```mermaid
flowchart LR
  SCH(["Cloud Scheduler<br/>europe-west4"])
  CT(["תור<br/>Cloud Tasks · tamara-tasks<br/>europe-west1"])
  PF(["Printful"])
  G5{{"טוקן מסוג<br/>OIDC bearer<br/>aud = TASKS_OIDC_AUDIENCE<br/>email = tamara-tasks@..."}}
  G6{{"X-PF-Signature<br/>HMAC-SHA256<br/>השוואה בזמן קבוע<br/>מניעת כפילויות באוסף<br/>printfulEvents"}}
  subgraph sched["מתוזמנים"]
    REM["POST /api/tasks/reminders<br/>כל 15 דקות"]
    DIG["POST /api/tasks/digest<br/>07:00"]
    NIG["POST /api/tasks/nightly<br/>03:00"]
  end
  subgraph queued["יעדי משימות"]
    NOT["POST /api/tasks/notify"]
    TIMG["POST /api/tasks/image"]
    PFS["POST /api/tasks/printful-submit"]
  end
  WH["POST /api/webhooks/printful"]
  SCH --> G5
  CT --> G5
  G5 --> sched
  G5 --> queued
  PF --> G6 --> WH
  classDef ext fill:#571e32,stroke:#391012,color:#fef7f6
  classDef route fill:#c88e90,stroke:#571e32,color:#391012
  classDef guard fill:#9a4f48,stroke:#391012,color:#fef7f6
  class SCH,CT,PF ext
  class REM,DIG,NIG,NOT,TIMG,PFS,WH route
  class G5,G6 guard
  style sched fill:#c88e9018,stroke:#b1716b
  style queued fill:#c88e9018,stroke:#b1716b
```

<div dir="rtl">

מול האמולטורים של Firebase (ולעולם לא כאשר `NODE_ENV=production`) נתיבי המשימות מקבלים גם את הכותרת הקבועה
`x-dev-task-secret`, כך שאפשר להפעיל משימות ידנית ומתוך בדיקות.

> **יעדי המשימות מוכנים, אבל עדיין אף אחד לא מכניס אליהם משימות.** שום קוד לא יוצר היום משימות ב-Cloud Tasks:
> התראות על פנייה חדשה נשלחות ישירות (inline) מתוך `/api/inquiries`, תמונות מעובדות באופן סינכרוני ב-`/api/admin/images`
> (אותו צינור עיבוד כמו `/api/tasks/image`), ושום דבר לא יוצר משימות `printful-submit`. התור, בדיקת ה-OIDC
> והתפקיד `cloudtasks.enqueuer` כבר קיימים, לקראת היום שבו זה ישתנה.

### טבלת עזר

| נתיב | שיטה | קורא | הגנה | מה הוא עושה |
|---|---|---|---|---|
| `/api/inquiries` | POST | ה-beacon של המבקר | Origin, מגבלת גוף של 16 KB, בדיקת App Check (כאשר `APP_CHECK_ENFORCE=1`), סכמת `InquiryBeacon`, עד 60 בדקה לכל מופע ועד 30 בכל 10 דקות לכל לקוח (לפי גיבוב) | מאתר שמות ומחירים מתוך המוצרים שפורסמו, שומר את `inquiries/{token}`, מודיע לתמרה |
| `/api/media/[...path]` | GET | `<picture>` בדפים הציבוריים | ביטוי רגולרי על הנתיב: רק שמות של גרסאות תמונה | מזרים גרסת תמונה מ-`tamara-design-media`, נשמרת במטמון לשנה |
| `/api/health` | GET | בדיקת הזמינות `tamara-health` | אין | `{ ok: true }`, אף פעם לא ניגש ל-Firestore |
| `/og/default.png` | GET | תצוגות מקדימות של קישורים | אין (סטטי, נבנה פעם אחת) | תמונת שיתוף בגודל 1200 x 630 |
| `/api/auth/session` | POST, DELETE | דף הכניסה, יציאה | Origin; טוקן ID מ-`google.com`, דוא״ל מאומת, ברשימת `ADMIN_EMAILS` / `SUPPORT_EMAILS` | מגדיר את ה-claim `role`, יוצר את עוגיית `__session` ל-14 יום, כותב את `staff/{uid}`, מיישב את רשימת הצוות |
| `/admin/session-token` | POST | `AuthGate` | Origin, סשן | טוקן מותאם (custom token) כדי שה-SDK בדפדפן יתאים לעוגייה |
| `/admin/sw.js` | GET | מעטפת הניהול | אין | Service worker: דפי ניהול במצב לא מקוון, הצגת התראות דחיפה, לחיצות על התראות |
| `/api/admin/images` | POST | שלב התמונות | Origin, סשן, תפקיד | מקודד מחדש את `uploads/products/...` לעשר גרסאות |
| `/api/admin/revalidate` | POST | אחרי שמירות שמשפיעות על האתר הציבורי | Origin, סשן, תפקיד | `revalidateTag` / `revalidatePath` לקטלוג או ל-`content:<page>` |
| `/api/admin/push-subscription` | POST, DELETE | הגדרות | Origin, סשן, תפקיד | מוסיף או מסיר טוקן FCM ב-`staff/{uid}.pushTokens` |
| `/api/admin/push-test` | POST | הגדרות | Origin, סשן, תפקיד | שולח התראת בדיקה למכשירים של המשתמש הקורא עצמו |
| `/api/admin/ai-listing` | POST | עדיין אין מסך | Origin, סשן, תפקיד | מנסח בעברית שם, תיאור, תגיות וטקסט חלופי בעזרת Vertex AI Gemini (המודל `gemini-2.0-flash-001` באזור `europe-west4`) |
| `/api/admin/orders/[id]/printful` | POST | עדיין אין מסך | Origin, סשן, תפקיד | `printful.state` עובר מ-none ל-queued, בתוך טרנזקציה |
| `/api/tasks/notify` | POST | Cloud Tasks | OIDC | `notifyAdmin()` עם גוף בקשה שעבר אימות |
| `/api/tasks/image` | POST | Cloud Tasks | OIDC | אותו צינור תמונות כמו `/api/admin/images` |
| `/api/tasks/printful-submit` | POST | Cloud Tasks | OIDC | טיוטת הזמנה ב-Printful עבור הזמנה במצב `queued` |
| `/api/tasks/reminders` | POST | `tamara-reminders` | OIDC | פניות שלא נענו, אישורי עיצוב ממתינים, משלוחים קרובים |
| `/api/tasks/digest` | POST | `tamara-digest` | OIDC | סיכום הבוקר "בוקר טוב תמרה" |
| `/api/tasks/nightly` | POST | `tamara-nightly` | OIDC | מדיניות שמירת נתונים ואוספים עונתיים |
| `/api/webhooks/printful` | POST | Printful | חתימת HMAC, מניעת כפילויות של אירועים | מעקב משלוח, מסירה ומצב כשל בהזמנה |

## שליחת פנייה ופיזור ההתראות

</div>

```mermaid
sequenceDiagram
  autonumber
  actor V as מבקר
  box rgba(200,142,144,0.15) Firebase App Hosting
    participant API as /api/inquiries
    participant N as notifyAdmin()
  end
  participant FS as Firestore
  participant FCM as FCM (Web Push)
  participant GM as Gmail API
  actor T as תמרה

  V->>API: sendBeacon {token, source, items, appCheckToken}
  rect rgba(154,79,72,0.15)
    Note over API: Origin · App Check · InquiryBeacon<br/>מגבלת גודל גוף · מכסה לכל מופע
    API->>FS: rateLimits/{salted hash}<br/>חלון זמן קבוע ותפוגה אוטומטית
  end
  API->>FS: קריאת המוצרים שפורסמו לפי מזהה
  Note over API: השמות והמחירים נקבעים בשרת
  API->>FS: יצירת<br/>inquiries/{token}<br/>opened_whatsapp / new
  alt הטוקן כבר שייך לפנייה אחרת
    API-->>V: 409<br/>התנגשות, שום דבר לא נדרס
  else נוצרה
    API->>N: new_inquiry<br/>"פנייה חדשה באתר"
    N->>FS: settings/main<br/>ערוצים, שעות שקט, מצב שבת
    alt בשעות השקט או בשבת
      N-->>API: מושתק
    else
      N->>FS: טוקנים של הצוות<br/>pushTokens
      N->>FCM: שליחה לכל מכשיר רשום
      FCM-->>T: התראה, לחיצה פותחת את<br/>/admin/inquiries
      opt דוא״ל פעיל, והדחיפה כבויה או נמסרה ל-0 מכשירים
        N->>GM: שליחה לכתובות<br/>ADMIN_EMAILS<br/>האצלה ברמת הדומיין ללא מפתח
        GM-->>T: דוא״ל עם קישור לממשק הניהול
      end
    end
    API-->>V: 201<br/>הדפדפן כבר עבר אל<br/>WhatsApp
  end
```

<div dir="rtl">

התראה שנכשלה לעולם אינה מכשילה את הפנייה. הלוגים מכילים רק את סוג השגיאה: בלי שמות, מספרי טלפון, הקדשות או
תוכן הודעות.

### מי מקבל מה

</div>

```mermaid
flowchart TD
  IN["notifyAdmin(kind, title, body, url)"] --> Q{"שעות שקט<br/>או מצב שבת"}
  Q -- "כן" --> S["מושתק<br/>שום דבר לא נשלח"]
  Q -- "לא" --> P{"settings.notifications.push?"}
  P -- "כן" --> PUSH["Web Push<br/>לכל הטוקנים של הצוות<br/>טוקנים לא תקפים נמחקים"]
  P -- "לא" --> E
  PUSH --> D{"נמסרה לפחות<br/>למכשיר אחד"}
  D -- "כן" --> K{"kind = digest?"}
  D -- "לא" --> E{"settings.notifications.email?"}
  K -- "כן" --> E
  K -- "לא" --> DONE["סיום"]
  E -- "כן" --> MAIL["Gmail<br/>לכל כתובת ברשימה<br/>ADMIN_EMAILS"]
  E -- "לא" --> DONE
  MAIL --> DONE
  classDef step fill:#c88e90,stroke:#571e32,color:#391012
  classDef q fill:#fef7f6,stroke:#571e32,color:#391012
  classDef stop fill:#571e32,stroke:#391012,color:#fef7f6
  class IN,PUSH,MAIL step
  class Q,P,D,K,E q
  class S,DONE stop
```

<div dir="rtl">

שעות השקט הן מ-`settings.notifications.quietFrom` עד `quietTo` (ברירת המחדל: 21:00 עד 08:00, לפי Asia/Jerusalem).
מצב שבת משתיק משעת הסגירה של יום שישי (14:00 אם לא הוגדרה) ועד מוצאי שבת בשעה 20:00. סוגי ההתראות: `new_inquiry`,
`reminder`, `digest`, `low_stock`, `printful_error`, `system`.

### Gmail ללא מפתח

</div>

```mermaid
sequenceDiagram
  autonumber
  participant APP as סביבת הריצה של האפליקציה<br/>tamara-app
  participant IAM as IAM Credentials API
  participant OA as oauth2.googleapis.com
  participant GM as Gmail API
  APP->>IAM: חתימה בזהות<br/>tamara-app · signJwt<br/>iss tamara-app, sub GMAIL_SENDER, scope gmail.send
  Note over IAM: החשבון<br/>tamara-app<br/>צריך הרשאת<br/>Token Creator<br/>על עצמו
  IAM-->>APP: הצהרת זהות חתומה
  APP->>OA: בקשת טוקן<br/>JWT bearer grant
  Note over OA: נדרשת רשומת האצלה ברמת הדומיין<br/>Workspace domain-wide delegation<br/>עבור מזהה הלקוח של<br/>tamara-app
  OA-->>APP: טוקן גישה<br/>נשמר במטמון
  APP->>GM: users/me/messages/send<br/>מאת<br/>admin@tamara-design.biz
```

<div dir="rtl">

המנגנון נבחר לפי `GMAIL_DWD_SERVICE_ACCOUNT` (בייצור: `tamara-app@tamara-design.iam.gserviceaccount.com`; ב-preview:
`off`, כך שסביבת התצוגה המקדימה לא שולחת דוא״ל). משתנים מבוססי מפתח עדיין עובדים וגוברים כשהם מוגדרים; בפרויקט
לא קיים אף מפתח.

## כניסה לממשק הניהול

</div>

```mermaid
sequenceDiagram
  autonumber
  actor T as תמרה
  participant B as דפדפן<br/>/admin/login
  box rgba(200,142,144,0.15) tamara-design.biz
    participant PX as פרוקסי<br/>/__/auth/*
    participant SES as /api/auth/session
    participant LAY as פריסת הפאנל<br/>(panel) layout
  end
  participant FA as Firebase Auth<br/>tamara-design.firebaseapp.com
  participant G as Google
  participant FS as Firestore

  T->>B: לחיצה על הכפתור<br/>כניסה עם<br/>Google
  alt בטלפון או באפליקציה המותקנת
    B->>PX: signInWithRedirect
    PX->>FA: שכתוב אל<br/>Firebase auth helper
    FA->>G: בחירת חשבון
    G-->>PX: /__/auth/handler<br/>בדומיין של האתר עצמו
    PX-->>B: חזרה אל<br/>/admin/login<br/>עם התוצאה
  else במחשב שולחני
    B->>G: חלון קופץ
    G-->>B: תוצאה
  end
  B->>SES: POST {idToken}<br/>נבדקת הכותרת<br/>Origin
  rect rgba(154,79,72,0.15)
    Note over SES: אימות טוקן הזהות<br/>provider google.com · email_verified<br/>הכתובת ברשימה<br/>ADMIN_EMAILS / SUPPORT_EMAILS
  end
  alt התפקיד חסר או שונה
    SES->>FA: setCustomUserClaims {role}
    SES-->>B: 202<br/>רענון
    B->>SES: POST idToken<br/>טוקן מרוענן, כעת עם תפקיד
  end
  SES->>FS: staff/{uid}<br/>נכתב, ואנשי צוות שהוסרו מנוקים
  SES-->>B: 200 · __session · httpOnly<br/>עוגייה בתוקף 14 יום
  B->>LAY: /admin
  LAY->>LAY: verifySessionCookie(checkRevoked)<br/>ובדיקת רשימת ההיתרים
  LAY-->>B: AdminShell
  B->>FS: מאזינים בזמן אמת<br/>הכללים בודקים<br/>role claim + staff/{uid}
```

<div dir="rtl">

הגשת ה-auth helper מהדומיין של האתר עצמו (`next.config.ts` משכתב את `/__/auth/*` ואת `/__/firebase/*` אל
`tamara-design.firebaseapp.com`) שומרת על כניסה בהפניה (redirect) תקינה גם תחת חלוקת אחסון (storage partitioning)
בטלפונים ובאפליקציה המותקנת. `__session` היא העוגייה היחידה שה-CDN של Firebase מעביר לצד השרת. הסרת איש צוות:
מוחקים את הכתובת מהסוד ומבצעים פריסה; בכניסה הבאה של כל איש צוות שהוא, השרת מוחק את `staff/{uid}` הישן, מנקה את
ה-claim ומבטל את טוקני הרענון ([infra/offboard.md](../../infra/offboard.md)).

## תמונות מוצר, פרסום ורענון המטמון

</div>

```mermaid
sequenceDiagram
  autonumber
  actor T as תמרה
  participant AD as ממשק הניהול<br/>/admin/catalog/[id]
  participant UP as Storage<br/>firebasestorage.app
  participant IMG as /api/admin/images
  participant MB as tamara-design-media
  participant FS as Firestore
  participant REV as /api/admin/revalidate
  participant MP as /api/media/[...path]
  actor V as מבקר

  T->>AD: הוספת תמונה
  AD->>UP: uploadBytesResumable uploads/products/id/uuid.jpg<br/>storage.rules: role claim<br/>תמונה של עד 15 מגה-בייט
  AD->>IMG: POST {path}<br/>Origin<br/>סשן ותפקיד
  IMG->>UP: הורדת המקור
  rect rgba(200,142,144,0.15)
    Note over IMG: sharp<br/>יישום כיוון התמונה והסרת<br/>EXIF/GPS<br/>5 רוחבים בשני פורמטים<br/>AVIF + WebP<br/>וצבע דומיננטי
    IMG->>MB: כתיבת<br/>products/id/uuid-WIDTH.FORMAT<br/>קבצים שאינם משתנים לעולם
  end
  IMG-->>AD: {path, width, height, dominantColor}
  T->>AD: פרסום
  AD->>FS: כתיבה באצווה<br/>products/{id} · status: published<br/>ורשומה באוסף<br/>events
  FS-->>AD: הכתיבה הגיעה לשרת
  AD->>REV: POST {slugs}
  REV->>REV: revalidateTag("catalog"), revalidatePath("/", layout), /p/slug
  V->>MP: GET products/id/uuid-960.webp<br/>מתוך רשימת המקורות של התמונה בדף<br/>srcset
  MP->>MB: הורדה באמצעות<br/>Admin SDK
  MP-->>V: תמונה<br/>Cache-Control: immutable<br/>לשנה אחת
```

<div dir="rtl">

אם העיבוד נכשל, התמונה שומרת את נתיב ההעלאה שלה, העורך מסמן אותה כ"התמונה עוד לא הוכנה לאתר" עם אפשרות לנסות
שוב, ואפשר לשמור את המוצר רק כטיוטה. אותה קריאה ל-`/api/admin/revalidate` מגיעה גם אחרי עריכת קטגוריות, שינויי
זמינות של צבעים והגדרות ציבוריות.

## טקסטים של האתר שאפשר לערוך

</div>

```mermaid
sequenceDiagram
  autonumber
  actor T as תמרה
  participant CS as /admin/more/content<br/>"תוכן האתר"
  participant FS as Firestore
  participant REV as /api/admin/revalidate
  participant PG as דף ציבורי<br/>/, /about, /faq, /care

  CS->>FS: onSnapshot(content)
  FS-->>CS: השינויים השמורים, ממוזגים מעל ברירות המחדל של<br/>site-content.ts
  T->>CS: עריכה ושמירה
  CS->>CS: Zod<br/>סכמה לכל דף, נשמרים רק שדות ששונו
  CS->>FS: כתיבה באצווה<br/>content/{page}<br/>ורשומה באוסף<br/>events<br/>שמות השדות בלבד
  FS-->>CS: סונכרן
  CS->>REV: POST {content: [page]}
  REV->>REV: revalidateTag("content:page"), revalidatePath(page paths)
  PG->>FS: הבקשה הבאה קוראת את הנוסח העדכני
```

<div dir="rtl">

שינויים בשאלות הנפוצות מרעננים גם את `/faq` וגם את `/` (דף הבית מציג את שלוש התשובות הראשונות). "לנוסח המקורי"
מוחק את השדה, כך שהטקסט שהאתר עלה איתו מוצג שוב.

## הפעלת Web Push

</div>

```mermaid
sequenceDiagram
  autonumber
  actor T as תמרה
  participant SET as הגדרות<br/>PushOnThisDevice
  participant SW as /admin/sw.js
  participant FCMJS as firebase/messaging
  participant SUB as /api/admin/push-subscription
  participant TEST as /api/admin/push-test
  participant FS as staff/{uid}

  Note over SET: נדרש בזמן הבנייה<br/>NEXT_PUBLIC_FIREBASE_VAPID_KEY<br/>באייפון רק מהאפליקציה שבמסך הבית<br/>iOS 16.4+
  T->>SET: "הפעלת התראות בטלפון הזה"
  SET->>SET: Notification.requestPermission()
  SET->>FCMJS: getToken(vapidKey)<br/>עם הרישום של<br/>/admin/sw.js
  FCMJS-->>SET: טוקן רישום<br/>FCM
  SET->>SUB: POST {token}<br/>Origin<br/>סשן ותפקיד
  SUB->>FS: pushTokens arrayUnion(token)
  T->>SET: "שליחת התראת בדיקה"
  SET->>TEST: POST
  TEST->>FS: הטוקנים של המשתמש הזה
  TEST-->>SW: FCM<br/>מוסר את ההתראה
  SW-->>T: התראה מימין לשמאל, לחיצה פותחת את<br/>/admin/settings
```

<div dir="rtl">

כל טעינה של ממשק הניהול מרעננת את הטוקן כל עוד ההרשאה ניתנה; "כיבוי בטלפון הזה" והתנתקות קוראים
ל-`DELETE /api/admin/push-subscription`. טוקנים ש-FCM מדווח שאינם תקפים נמחקים בשליחה הבאה.

## משימות מתוזמנות

</div>

```mermaid
sequenceDiagram
  autonumber
  participant SCH as Cloud Scheduler<br/>Asia/Jerusalem
  participant APP as /api/tasks/*
  participant FS as Firestore
  participant N as notifyAdmin()

  rect rgba(200,142,144,0.15)
    SCH->>APP: tamara-reminders<br/>כל 15 דקות<br/>OIDC · tamara-tasks
    APP->>FS: פניות חדשות מעבר לסף<br/>unansweredHours<br/>הזמנות שממתינות לאישור מעבר לסף<br/>approvalDays<br/>משלוחים בטווח<br/>deliveryDays
    APP->>FS: סימון נתוני התזכורת, בלי חזרות
    APP->>N: reminder<br/>"תזכורת מהסטודיו"<br/>רק אם משהו הגיע למועדו
  end
  rect rgba(235,210,209,0.25)
    SCH->>APP: tamara-digest<br/>בשעה 07:00
    APP->>FS: פניות חדשות, הזמנות פעילות, משלוחים השבוע
    APP->>N: digest<br/>"בוקר טוב תמרה"<br/>התראת דחיפה ודוא״ל
  end
  rect rgba(87,30,50,0.18)
    SCH->>APP: tamara-nightly<br/>בשעה 03:00
    APP->>FS: סגירת פניות<br/>opened_whatsapp<br/>שלא נגעו בהן 7 ימים<br/>lost, no_reply
    APP->>FS: מחיקת פניות שמעולם לא נענו ושגילן מעל 90 יום
    APP->>FS: מחיקת רשומות שפג תוקפן<br/>rateLimits
    APP->>FS: הפעלה וכיבוי של<br/>collections/{id}.active<br/>לפי טווח תאריכים
  end
```

<div dir="rtl">

שלוש המשימות נמצאות ב-`europe-west4`, שולחות POST לכתובת הייצור עם טוקן OIDC עבור `tamara-tasks` ועם audience
`https://tamara-design.biz`, ונוצרו במצב מושהה על ידי `infra/setup.sh`; הן רצות רק אחרי שמחדשים אותן. ל-backend
של התצוגה המקדימה אין משימות מתוזמנות.

## הזמנות Printful

</div>

```mermaid
sequenceDiagram
  autonumber
  actor T as תמרה
  participant Q as /api/admin/orders/[id]/printful
  participant FS as orders/{id}
  participant CT as Cloud Tasks
  participant S as /api/tasks/printful-submit
  participant PF as Printful API
  participant WH as /api/webhooks/printful

  T->>Q: הכנסה לתור של הזמנת<br/>Printful<br/>ששולמה<br/>Origin<br/>סשן ותפקיד
  Q->>FS: טרנזקציה<br/>printful.state: none → queued
  Q-->>T: 202<br/>או 409 אם כבר בתור או שכבר נשלחה
  CT->>S: POST {orderId} · OIDC
  Note over CT,S: עדיין אין קוד שמכניס את המשימה הזו לתור
  S->>FS: טעינת ההזמנה והלקוח<br/>ההזמנה חייבת להיות במצב<br/>queued
  S->>PF: POST /orders?confirm=false<br/>טיוטה, עם מזהה ההזמנה בשדה<br/>external_id
  alt התקבלה
    S->>FS: state: submitted · printful.orderId
  else אין כתובת, או שגיאה
    S->>FS: state: failed · lastError<br/>על שגיאות<br/>5xx<br/>מתבצע ניסיון חוזר
  end
  PF->>WH: package_shipped / order_failed / order_put_hold
  WH->>WH: אימות<br/>X-PF-Signature<br/>HMAC-SHA256
  WH->>FS: טרנזקציה<br/>printfulEvents/{eventId}<br/>מניעת כפילויות, מעקב משלוח<br/>stage: delivered / state: failed
```

<div dir="rtl">

כיום תמרה מקלידה ידנית את מספר ההזמנה ב-Printful ואת קישור המעקב במסך ההזמנה; לנתיב ההכנסה לתור עדיין אין כפתור.
ה-webhook מחזיר 503 כל עוד `PRINTFUL_WEBHOOK_SECRET` לא מוגדר, ו-401 על חתימה שגויה.

## הגדרות שצד השרת קורא

| משתנה | איפה | בשימוש של |
|---|---|---|
| `NEXT_PUBLIC_SITE_URL` | רגיל | בדיקות Origin, קישורים, ברירת המחדל של ה-audience ב-OIDC |
| `NEXT_PUBLIC_FIRESTORE_DATABASE_ID` | רגיל | `(default)` או `preview`, בשרת ובדפדפן |
| `SITE_INDEXING` | רגיל, בזמן בנייה | robots.txt, `X-Robots-Tag`, מטא-נתונים של דפים |
| `ADMIN_EMAILS`, `SUPPORT_EMAILS` | סודות | רשימת ההיתרים, נמעני הדוא״ל |
| `RATE_LIMIT_SALT`, `TRUSTED_PROXY_HOPS` | סוד, רגיל | הגבלת הקצב של פניות (בלי המלח, נכשלת במצב סגור) |
| `APP_CHECK_ENFORCE`, `NEXT_PUBLIC_RECAPTCHA_SITE_KEY`, `RECAPTCHA_SECRET_KEY` | רגיל, רגיל, סוד | App Check על פניות |
| `TASKS_OIDC_AUDIENCE`, `TASKS_SERVICE_ACCOUNT_EMAIL`, `TASKS_REGION` | רגיל | אימות נתיבי המשימות, האזור של התור |
| `MEDIA_BUCKET`, `NEXT_PUBLIC_MEDIA_BASE_URL` | רגיל | צינור התמונות, פרוקסי המדיה |
| `GMAIL_SENDER`, `GMAIL_DWD_SERVICE_ACCOUNT` | רגיל | דוא״ל ללא מפתח |
| `PRINTFUL_API_KEY`, `PRINTFUL_WEBHOOK_SECRET` | סודות | לקוח Printful, ה-webhook |
| `NEXT_PUBLIC_FIREBASE_VAPID_KEY` | רגיל, בזמן בנייה (עדיין לא הוגדר) | Web Push בממשק הניהול |
| `VERTEX_AI_MODEL`, `VERTEX_AI_LOCATION` | אופציונלי | ניסוח מוצרים ב-AI (ברירות מחדל `gemini-2.0-flash-001`, `europe-west4`) |

</div>
