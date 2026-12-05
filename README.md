<h1 align="center" dir="rtl">תמרה · סטודיו</h1>

<p align="center" dir="rtl">
  <strong>אפוקסי, גבס ויודאיקה בעבודת יד: מדף המוצר לשיחת וואטסאפ בלחיצה אחת.</strong><br/>
  אתר בעברית, מימין לשמאל, ואפליקציית ניהול לטלפון, לסטודיו של אישה אחת.
</p>

<p align="center">
  <a href="https://github.com/danielhanuka/tamara-design/actions/workflows/ci.yml"><img src="https://github.com/danielhanuka/tamara-design/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://tamara-design.biz"><img src="https://img.shields.io/badge/live-tamara--design.biz-c88e90?labelColor=391012" alt="האתר החי"></a>
  <img src="https://img.shields.io/badge/tests-491%20unit%20%C2%B7%2032%20rules%20%C2%B7%2092%20e2e-c88e90?labelColor=391012" alt="בדיקות: 491 יחידה, 32 כללים, 92 מקצה לקצה">
  <br/>
  <img src="https://img.shields.io/badge/Next.js-16-571e32?logo=nextdotjs&logoColor=white&labelColor=391012" alt="Next.js 16">
  <img src="https://img.shields.io/badge/React-19-571e32?logo=react&logoColor=white&labelColor=391012" alt="React 19">
  <img src="https://img.shields.io/badge/TypeScript-6-571e32?logo=typescript&logoColor=white&labelColor=391012" alt="TypeScript 6">
  <img src="https://img.shields.io/badge/Tailwind%20CSS-4-571e32?logo=tailwindcss&logoColor=white&labelColor=391012" alt="Tailwind CSS 4">
  <img src="https://img.shields.io/badge/Firebase-App%20Hosting-9a4f48?logo=firebase&logoColor=white&labelColor=391012" alt="Firebase App Hosting">
  <img src="https://img.shields.io/badge/Cloud-Firestore-9a4f48?logo=googlecloud&logoColor=white&labelColor=391012" alt="Cloud Firestore">
  <img src="https://img.shields.io/badge/admin-PWA-b1716b?logo=pwa&logoColor=white&labelColor=391012" alt="אפליקציית ניהול PWA">
  <img src="https://img.shields.io/badge/RTL-%D7%A2%D7%91%D7%A8%D7%99%D7%AA-b1716b?labelColor=391012" alt="עברית, מימין לשמאל">
</p>

<p align="center" dir="rtl">
  <a href="https://tamara-design.biz"><b>האתר החי</b></a> &nbsp;·&nbsp;
  <a href="docs/system/README.md"><b>מדריך המערכת</b></a> &nbsp;·&nbsp;
  <a href="#ארכיטקטורה"><b>ארכיטקטורה</b></a> &nbsp;·&nbsp;
  <a href="#התחלה-מהירה"><b>התחלה מהירה</b></a> &nbsp;·&nbsp;
  <a href="#תיעוד"><b>תיעוד</b></a>
</p>

<div dir="rtl">

## מה המערכת עושה

אתר בעברית לסטודיו של תמרה: פריטי אפוקסי, גבס ויודאיקה בעבודת יד ובהתאמה אישית, ולצדם מוצרים מודפסים דרך
Printful. המבקר מדפדף בקטלוג, בוחר גוון והקדשה, ושולח את הבקשה לתמרה בוואטסאפ בלחיצה אחת. כל פנייה נשמרת עם
קוד קצר (`TM-4K7Q`) ומגיעה לאזור הניהול, שתמרה מפעילה מהטלפון: קטלוג, פניות, הזמנות, לקוחות, תזכורות, הודעות
מוכנות ותוכן האתר. התשתית כולה על Google Cloud (Firebase App Hosting ו־Firestore), עם סביבת ייצור וסביבת תצוגה
מקדימה.

<table dir="rtl">
  <tr>
    <th colspan="3" align="right">בשביל המבקר</th>
  </tr>
  <tr>
    <td width="33%" valign="top" align="right"><b>קטלוג שאומר את האמת</b><br/>קטגוריות, מסננים, וכל פריט מסומן: עבודת יד, מוצר של ספק או הדפסה של Printful.</td>
    <td width="33%" valign="top" align="right"><b>בוחרים ורואים מחיר</b><br/>רק גוונים שיש לתמרה במלאי לפי לוח החומרים, הקדשה לבחירה ומחיר שמתעדכן מיד.</td>
    <td width="33%" valign="top" align="right"><b>לחיצה אחת לוואטסאפ</b><br/>הודעה מוכנה עם קישור לפנייה; עובד בטלפון, במחשב (קוד QR) ובדפדפן של אינסטגרם.</td>
  </tr>
  <tr>
    <td valign="top" align="right"><b>הרשימה שלי</b><br/>שומרים פריטים במכשיר ושולחים אותם כפנייה אחת.</td>
    <td valign="top" align="right"><b>בהתאמה אישית ולאירועים</b><br/>מתארים רעיון ותאריך, וזה מגיע כבקשה עם הערות.</td>
    <td valign="top" align="right"><b>נגיש ופרטי</b><br/>עברית מימין לשמאל, מסכים שנבדקו ב־axe, הסכמה לעוגיות, GA4 רק אחרי הסכמה.</td>
  </tr>
  <tr>
    <th colspan="3" align="right">בשביל תמרה</th>
  </tr>
  <tr>
    <td valign="top" align="right"><b>היום, בטלפון</b><br/>פניות שלא נענו, אישורי עיצוב שממתינים, משלוחים השבוע ותפוסה חודשית.</td>
    <td valign="top" align="right"><b>מפנייה להזמנה</b><br/>ציר סטטוסים, הצעת מחיר, המרה בלחיצה, תשלומים, משלוח, גורם מבצע ויומן פעולות.</td>
    <td valign="top" align="right"><b>עורך הקטלוג</b><br/>תמונות מקודדות מחדש ל־AVIF ול־WebP בחמישה גדלים, קטגוריות, גוונים, פרסום או הסתרה.</td>
  </tr>
  <tr>
    <td valign="top" align="right"><b>במילים שלה</b><br/>עורכת את טקסטי דף הבית, האודות, השאלות הנפוצות וההוראות לטיפול; הדפים המשפטיים מתמלאים בפרטי העסק שלה.</td>
    <td valign="top" align="right"><b>התראות ומייל</b><br/>פניות חדשות, תזכורות כל 15 דקות וסיכום ב־07:00, בשקט בשעות המנוחה ובשבת.</td>
    <td valign="top" align="right"><b>אפליקציה שעובדת גם בלי רשת</b><br/>אפליקציה במסך הבית עם התחברות Google; שינויים שנעשו בלי חיבור מסתנכרנים כשהטלפון חוזר לרשת.</td>
  </tr>
</table>

## ארכיטקטורה

אפליקציית Next.js 16 אחת על Firebase App Hosting מגישה את האתר, את אפליקציית הניהול (PWA) ואת כל נתיבי ה־API.
הדפים הציבוריים אף פעם לא ניגשים ל־Firestore מהדפדפן: הם רכיבי שרת שקוראים דרך ה־Admin SDK. רק אזור הניהול
משתמש ב־client SDK, וכללי האבטחה דורשים גם תביעת `role` וגם מסמך `staff/{uid}`.

</div>

```mermaid
flowchart LR
  subgraph USERS["אנשים"]
    direction TB
    V(["מבקר באתר<br/>דפדפן בטלפון"])
    T(["תמרה<br/>אפליקציית ניהול<br/>PWA"])
  end
  subgraph AH["Firebase App Hosting · Cloud Run + CDN · europe-west4"]
    direction TB
    PAGES["רכיבי שרת<br/>דפים ציבוריים<br/>מטמון 60 שניות"]
    API["מטפלי נתיבים<br/>/api/inquiries<br/>/api/admin/*<br/>/api/media"]
    JOBS["/api/tasks/*<br/>תזכורות<br/>סיכום בוקר<br/>משימות לילה"]
  end
  subgraph GCP["Google Cloud · tamara-design"]
    direction TB
    FS[("Firestore<br/>(default) · preview")]
    GCS[("Cloud Storage<br/>uploads · media")]
    AUTH["Firebase Auth<br/>App Check"]
    SCH["Cloud Scheduler"]
    PLAT["Secret Manager<br/>Vertex AI"]
  end
  WA["WhatsApp"]
  PF["Printful"]
  OUT["FCM Web Push<br/>Gmail API"]
  V --> PAGES
  V -- "שליחת פנייה<br/>beacon" --> API
  V -- "קישור ישיר<br/>wa.me" --> WA
  T -- "התחברות<br/>Google" --> AUTH
  T -- "client SDK<br/>בזמן אמת" --> FS
  T -- "העלאת תמונות" --> GCS
  T -- "עוגיית<br/>__session" --> API
  PAGES -- "Admin SDK" --> FS
  API --> FS
  API --> GCS
  API --> PLAT
  SCH -- "OIDC" --> JOBS
  JOBS --> FS
  API -- "התראה" --> OUT
  JOBS -- "התראה" --> OUT
  API -- "טיוטות הזמנה" --> PF
  PF -- "webhook<br/>חתום" --> API
  classDef person fill:#571e32,stroke:#391012,color:#fef7f6
  classDef app fill:#c88e90,stroke:#571e32,color:#391012
  classDef svc fill:#ebd2d1,stroke:#9a4f48,color:#391012
  classDef store fill:#fef7f6,stroke:#571e32,color:#391012
  classDef ext fill:#fffcfb,stroke:#b1716b,color:#391012,stroke-dasharray: 4 3
  class V,T person
  class PAGES,API,JOBS app
  class AUTH,SCH,PLAT svc
  class FS,GCS store
  class WA,PF,OUT ext
  style USERS fill:#c88e9018,stroke:#b1716b
  style AH fill:#c88e9018,stroke:#b1716b
  style GCP fill:#c88e9018,stroke:#b1716b
```

<div dir="rtl">

### מה רץ איפה

בדפדפן רצים רק איים אינטראקטיביים קטנים באתר ואפליקציית הניהול; כל השאר רץ בשרת, ומאחוריו שירותי Google Cloud.

</div>

```mermaid
flowchart LR
  subgraph BR["דפדפן"]
    direction TB
    B1["רכיבי לקוח באתר<br/>בחירת אפשרויות<br/>הרשימה שלי<br/>מעבר לוואטסאפ<br/>הסכמה לעוגיות<br/>App Check"]
    B2["אפליקציית ניהול<br/>PWA<br/>AdminShell<br/>והמסכים<br/>מטמון לא מקוון<br/>Firestore client SDK<br/>service worker"]
  end
  subgraph SV["שרת<br/>Next.js · Cloud Run"]
    direction TB
    S1["רכיבי שרת<br/>חנות<br/>דפים משפטיים<br/>/i/token"]
    S2["ממשק ציבורי<br/>/api/inquiries<br/>/api/media<br/>/api/health"]
    S3["ממשק צוות<br/>/api/auth/session<br/>/api/admin/*"]
    S4["ממשק מכונות<br/>/api/tasks/*<br/>/api/webhooks/printful"]
  end
  subgraph GC["Google Cloud"]
    direction TB
    G1[("Firestore")]
    G2[("Cloud Storage")]
    G3["Auth · FCM<br/>App Check"]
    G4["Scheduler<br/>Vertex AI<br/>Secret Manager"]
  end
  B1 -- "HTML" --> S1
  B1 -- "שליחת פנייה<br/>beacon" --> S2
  B2 -- "בקשות עם עוגייה" --> S3
  B2 -- "קריאה וכתיבה<br/>לפי כללי האבטחה" --> G1
  B2 -- "העלאות" --> G2
  B2 -- "התחברות<br/>אסימון התראות" --> G3
  S1 -- "Admin SDK" --> G1
  S2 --> G1
  S2 -- "פרוקסי מדיה" --> G2
  S3 --> G2
  S3 --> G3
  G4 -- "OIDC" --> S4
  S4 --> G1
  classDef app fill:#c88e90,stroke:#571e32,color:#391012
  classDef web fill:#ebd2d1,stroke:#9a4f48,color:#391012
  classDef store fill:#fef7f6,stroke:#571e32,color:#391012
  classDef svc fill:#571e32,stroke:#391012,color:#fef7f6
  class B1,B2 web
  class S1,S2,S3,S4 app
  class G1,G2 store
  class G3,G4 svc
  style BR fill:#c88e9018,stroke:#b1716b
  style SV fill:#c88e9018,stroke:#b1716b
  style GC fill:#c88e9018,stroke:#b1716b
```

<div dir="rtl">

### זרימת פנייה

מהלחיצה על הכפתור באתר ועד שתמרה רואה את הפנייה: השמירה וההתראה קורות בשרת באותה בקשה, והמבקר ממשיך לוואטסאפ.

</div>

```mermaid
sequenceDiagram
  autonumber
  actor Visitor as מבקר
  box rgba(200,142,144,0.15) Firebase App Hosting
    participant API as /api/inquiries
  end
  participant DB as Firestore
  participant WA as WhatsApp
  participant Push as FCM · Gmail
  actor Tamara as תמרה

  Visitor->>API: לחיצה על הכפתור לשאול את תמרה בוואטסאפ<br/>beacon: token, items, App Check
  Note over Visitor: הדפדפן הגריל אסימון<br/>TM-XXXX-…
  rect rgba(154,79,72,0.15)
    Note over API: בדיקת מקור, גודל, סכמה והגבלת קצב<br/>App Check
  end
  API->>DB: שמות ומחירים מהמוצרים שפורסמו
  API->>DB: יצירת המסמך<br/>inquiries/{token}
  API->>Push: notifyAdmin<br/>אלא אם שעות שקט או שבת
  Push-->>Tamara: Web Push<br/>ומייל אם ההתראה לא הגיעה לאף מכשיר
  Visitor->>WA: wa.me<br/>עם טקסט מוכן וקישור<br/>/i/{token}
  WA-->>Tamara: שיחה עם הקישור
  Tamara->>DB: ניהול: בשיחה, הצעת מחיר, המרה להזמנה
```

<div dir="rtl">

### תשתית

</div>

```mermaid
flowchart LR
  GH["GitHub<br/>main · develop"] -- "דחיפה" --> AH
  subgraph AH["App Hosting · europe-west4"]
    direction TB
    PROD["ייצור<br/>tamara-design.biz"]
    PREV["תצוגה מקדימה<br/>hosted.app"]
  end
  subgraph DATA["europe-west4"]
    direction TB
    FSD[("Firestore (default)<br/>שחזור לנקודת זמן<br/>וגיבוי יומי")]
    FSP[("Firestore preview")]
    BKT[("דליי אחסון<br/>firebasestorage.app<br/>tamara-design-media")]
  end
  SCH["Cloud Scheduler<br/>כל 15 דקות<br/>07:00 · 03:00"] -- "OIDC<br/>בזהות<br/>tamara-tasks" --> PROD
  CT["Cloud Tasks<br/>europe-west1"] -. "OIDC" .-> PROD
  PROD --> FSD
  PREV --> FSP
  PROD --> BKT
  PREV --> BKT
  SM["Secret Manager<br/>שמונה סודות"] -. "בזמן ריצה" .-> AH
  MON["בדיקת זמינות<br/>התראה ותקציב"] -. "/api/health" .-> PROD
  classDef run fill:#c88e90,stroke:#571e32,color:#391012
  classDef store fill:#fef7f6,stroke:#571e32,color:#391012
  classDef svc fill:#ebd2d1,stroke:#9a4f48,color:#391012
  classDef ext fill:#571e32,stroke:#391012,color:#fef7f6
  class PROD,PREV run
  class FSD,FSP,BKT store
  class SCH,CT,SM,MON svc
  class GH ext
  style AH fill:#c88e9018,stroke:#b1716b
  style DATA fill:#c88e9018,stroke:#b1716b
```

<div dir="rtl">

שתי סביבות השרת רצות בחשבון השירות `tamara-app`; לחשבון `tamara-tasks` אין שום תפקיד, והוא רק חותם על אסימוני
ה־OIDC שנתיבי המשימות בודקים. ההתראות ועיבוד התמונות רצים בתוך הבקשה עצמה, לא דרך תור Cloud Tasks. פרטים, חשבונות
שירות ומודל האבטחה: [docs/system/infrastructure.md](docs/system/infrastructure.md).

</div>

<details>
<summary dir="rtl"><b>מודל הנתונים</b> (קשרים בין ישויות)</summary>

```mermaid
erDiagram
  CATEGORY ||--o{ PRODUCT : "מקבצת"
  MATERIAL ||--o{ PRODUCT : "גוונים זמינים"
  PRODUCT ||--o{ INQUIRY_ITEM : "נבחר בפנייה"
  INQUIRY ||--|{ INQUIRY_ITEM : "מכילה"
  CUSTOMER |o--o{ INQUIRY : "שולח"
  INQUIRY ||--o| ORDER : "הופכת להזמנה באותו מזהה"
  CUSTOMER ||--o{ ORDER : "מזמין"
  STAFF ||--o{ ADMIN_EVENT : "רושם"
  STAFF ||--o{ PUSH_TOKEN : "מכשירים"
  CONTENT_PAGE ||--o{ ADMIN_EVENT : "עריכות מתועדות"

  PRODUCT {
    string id PK
    string type "handmade, supplied, printful"
    string status "draft, published, hidden"
    string slug
    object price "fixed, from, quote"
    object availability
  }
  INQUIRY {
    string id PK "token TM-XXXX-..."
    string code "TM-XXXX"
    string status "opened_whatsapp, new, in_talk, quoted, won, lost"
    string source "product, list, custom, events, manual"
  }
  ORDER {
    string id PK "מזהה הפנייה"
    string stage "awaiting_design_approval ... completed"
    number agreedPrice
    string fulfiller "tamara / printful"
  }
  CUSTOMER {
    string id PK "tel-E164"
    string phone "E.164"
  }
  CATEGORY {
    string id PK
    string slug
  }
  MATERIAL {
    string id PK
    string kind "pigment, metallic, glitter, leaf"
    boolean available
  }
  CONTENT_PAGE {
    string id PK "home, about, faq, care"
  }
  STAFF {
    string uid PK
    string role "owner / support"
  }
  PUSH_TOKEN {
    string token "FCM"
  }
  ADMIN_EVENT {
    string id PK
    string entity
    string action
  }
  INQUIRY_ITEM {
    string productId FK
    string productName
    map choices "גוון, הקדשה"
    int qty
  }
```

<div dir="rtl">

ובנוסף `settings/main`, `messageTemplates`, `rateLimits` (בשרת בלבד, עם TTL) ו־`printfulEvents`. המודל המלא
ומטריצת ההרשאות: [docs/system/data.md](docs/system/data.md) · השדות: [docs/data-model.md](docs/data-model.md).

</div>

</details>

<details>
<summary dir="rtl"><b>מחזור החיים של פנייה והזמנה</b> (מכונות מצבים)</summary>

```mermaid
stateDiagram-v2
  direction LR
  state "פנייה" as inquiry {
    direction LR
    [*] --> opened_whatsapp
    [*] --> new
    opened_whatsapp --> in_talk
    new --> in_talk
    in_talk --> quoted
    quoted --> in_talk
    in_talk --> won
    quoted --> won
    in_talk --> lost
    quoted --> lost
    lost --> in_talk
  }
  state "הזמנה" as order {
    direction LR
    awaiting_design_approval --> awaiting_payment
    awaiting_payment --> in_production
    in_production --> ready
    ready --> delivered
    delivered --> completed
    in_production --> cancelled
  }
  won --> awaiting_design_approval : המרה
  classDef closed fill:#571e32,stroke:#391012,color:#fef7f6
  classDef open fill:#c88e90,stroke:#571e32,color:#391012
  class won, lost, completed, cancelled closed
  class opened_whatsapp, new, in_talk, quoted, awaiting_design_approval, awaiting_payment, in_production, ready, delivered open
```

<div dir="rtl">

בפישוט: פניות ממתינות יכולות לעבור גם ישירות להצעת מחיר, לזכייה או להפסד, פניות וואטסאפ שלא טופלו נסגרות אחרי 7
ימים, וכל הזמנה פתוחה אפשר לבטל. כל המעברים: [docs/system/data.md](docs/system/data.md#life-cycles).

</div>

</details>

<details>
<summary dir="rtl"><b>מודל האבטחה</b> (גבולות אמון)</summary>

```mermaid
flowchart LR
  VIS(["מבקר"]) --> G1{{"מקור · סכמה<br/>הגבלת קצב<br/>App Check"}}
  ADM(["דפדפן צוות"]) --> G2{{"מקור<br/>עוגיית סשן<br/>תביעת תפקיד<br/>רשימת מורשים"}}
  ADM -- "client SDK" --> RULES{{"Firestore rules<br/>תביעת תפקיד ומסמך<br/>staff/uid"}}
  SCH(["Scheduler, Tasks"]) --> G3{{"אסימון<br/>OIDC<br/>tamara-tasks"}}
  PF(["Printful"]) --> G4{{"חתימת<br/>HMAC"}}
  G1 --> SRV["קוד השרת<br/>Admin SDK<br/>tamara-app"]
  G2 --> SRV
  G3 --> SRV
  G4 --> SRV
  SRV --> FS[("Firestore<br/>Storage")]
  RULES --> FS
  classDef person fill:#571e32,stroke:#391012,color:#fef7f6
  classDef guard fill:#9a4f48,stroke:#391012,color:#fef7f6
  classDef app fill:#c88e90,stroke:#571e32,color:#391012
  classDef store fill:#fef7f6,stroke:#571e32,color:#391012
  class VIS,ADM,SCH,PF person
  class G1,G2,G3,G4,RULES guard
  class SRV app
  class FS store
```

<div dir="rtl">

כללים שחוסמים כברירת מחדל; `staff` ו־`rateLimits` נגישים רק לשרת; השדות `token` ו־`createdAt` של הזמנה אינם
ניתנים לשינוי; אין מידע אישי ביומנים; סודות רק ב־Secret Manager. עוד:
[docs/system/infrastructure.md](docs/system/infrastructure.md#trust-boundaries).

</div>

</details>

<details>
<summary dir="rtl"><b>אינטגרציה רציפה ופריסה</b> (CI)</summary>

```mermaid
flowchart LR
  PR["בקשת מיזוג<br/>Pull request"] --> CI
  subgraph CI["GitHub Actions"]
    direction TB
    I["pnpm install<br/>--frozen-lockfile"] --> L["lint"] --> TC["typecheck"] --> U["בדיקות יחידה"] --> R["בדיקות כללים ומדיה"] --> B["next build"]
  end
  CI -->|"מיזוג"| DEV["develop"]
  CI -->|"מיזוג"| MAIN["main"]
  DEV -->|"פריסה<br/>App Hosting"| PREV["תצוגה מקדימה<br/>Firestore preview"]
  MAIN -->|"פריסה<br/>App Hosting"| PROD["ייצור<br/>tamara-design.biz"]
  PROD --> H["/api/health"]
  classDef step fill:#c88e90,stroke:#571e32,color:#391012
  classDef env fill:#ebd2d1,stroke:#9a4f48,color:#391012
  class PR,I,L,TC,U,R,B step
  class DEV,MAIN,PREV,PROD,H env
  style CI fill:#c88e9018,stroke:#b1716b
```

<div dir="rtl">

App Hosting בונה ופורס בכל דחיפה: `main` לייצור, `develop` לתצוגה המקדימה. הקובץ `apphosting.yaml` מחזיק את
הגדרות זמן הריצה ואת ההפניות ל־Secret Manager; הקובץ `apphosting.preview.yaml` דורס לתצוגה המקדימה את מסד הנתונים,
הכתובות, דומיין ההתחברות וקהל ה־OIDC. כללי האבטחה והאינדקסים נפרסים בנפרד. הקמת הפרויקט החד־פעמית כתובה בסקריפט
`infra/setup.sh`. מדריך הפעלה: [docs/deployment.md](docs/deployment.md).

</div>

</details>

<div dir="rtl">

## מדריך המערכת

הסיור החזותי המלא, וכל תרשים נבדק מול הקוד (המדריך עצמו באנגלית):

| מדריך | תרשימים |
|---|---|
| [סקירה](docs/system/README.md) | הקשר המערכת, מקרא צבעים, רכיבים שנבנו ועדיין לא חוברו |
| [צד לקוח](docs/system/frontend.md) | מפות הנתיבים של האתר ושל הניהול, גישה לנתונים, שכבות רכיבים, מסע המבקר, הניווט בניהול |
| [צד שרת](docs/system/backend.md) | כל 20 מטפלי הנתיבים וההגנות שלהם; רצפים לפניות, התחברות, תמונות ופרסום, טקסטי האתר, Web Push, משימות מתוזמנות, Printful |
| [תשתית](docs/system/infrastructure.md) | הטופולוגיה ב־Google Cloud, סביבות, צינור הפריסה, חשבונות שירות, סודות, גבולות אמון |
| [נתונים](docs/system/data.md) | קשרים בין ישויות, מטריצת הרשאות, מכונות המצבים של פנייה, הזמנה, Printful ומוצר, מבנה האחסון |

שני נתיבים קיימים בקוד אבל עדיין לא מחוברים לשום כפתור בניהול: עוזר כתיבת המוצר (Vertex AI Gemini) והכנסת הזמנה לתור
של Printful. גם יעדי Cloud Tasks מוכנים, אבל אף קוד עוד לא שולח אליהם משימות. המדריך מסמן את כל אלה כרכיבים שנבנו
ועדיין לא חוברו.

## טכנולוגיות

| תחום | בחירה |
|---|---|
| מסגרת | Next.js 16 (App Router, standalone output), React 19, TypeScript 6 |
| עיצוב | Tailwind CSS 4 עם design tokens; הגופנים Frank Ruhl Libre ו־IBM Plex Sans Hebrew |
| אימות נתונים | סכמות Zod 4 משותפות לשרת, לניהול ולבדיקות (`src/core/schemas`) |
| נתונים | Cloud Firestore (שני מסדי נתונים: ייצור ותצוגה מקדימה), Cloud Storage |
| הזדהות | Firebase Authentication (Google), תביעות `role` מותאמות, רשימת צוות מורשה |
| עבודת רקע | Cloud Scheduler שקורא לנתיבי `/api/tasks/*` המוגנים ב־OIDC; תור Cloud Tasks ליעדי משימות |
| אינטגרציות | קישורי WhatsApp, Printful, Gmail API (האצלה בכל הדומיין בלי מפתח), Web Push (FCM), Vertex AI, reCAPTCHA Enterprise App Check |
| אירוח | Firebase App Hosting (Cloud Run + CDN), Secret Manager |
| בדיקות | Vitest, `@firebase/rules-unit-testing`, Playwright עם axe-core |

## התחלה מהירה

דרישות: Node 22, pnpm 10 (`corepack enable`), Java 21 לאמולטורים של Firebase.

</div>

```bash
pnpm install
cp .env.example .env.local     # emulator defaults; no real credentials needed
pnpm dev:all                   # emulators + sample data + dev server on http://localhost:3000
```

<div dir="rtl">

`pnpm dev:all` מפעיל את האמולטורים של Firestore, Auth ו־Storage תחת הפרויקט `demo-tamara`, טוען את קטלוג הדוגמה
(`scripts/seed.ts`, שמסרב לרוץ מול פרויקט אמיתי) ומפעיל את `next dev`. נכנסים ל־`/admin` עם חשבון Google של
האמולטור שהכתובת שלו מופיעה ב־`ADMIN_EMAILS`.

כדי לראות את האתר הציבורי בלי אמולטורים, מריצים אותו במצב הדגמה: `DEMO_DATA=1 pnpm dev`. הפניות נשמרות אז בזיכרון
ואזור הניהול כבוי.

| סקריפט | מה הוא עושה |
|---|---|
| `pnpm dev` | שרת הפיתוח של Next.js בלבד |
| `pnpm dev:all` | אמולטורים, נתוני דוגמה ושרת פיתוח |
| `pnpm emulators` | האמולטורים של Firebase לבדם |
| `pnpm seed` | טעינת נתוני דוגמה לאמולטור שרץ |
| `pnpm build` / `pnpm start` | בנייה ושרת לייצור |
| `pnpm lint` / `pnpm typecheck` | ESLint, `tsc --noEmit` |
| `pnpm test` | בדיקות יחידה (Vitest) |
| `pnpm test:rules` | כללי האבטחה של Firestore ו־Storage מול האמולטורים |
| `pnpm test:media` | צינור התמונות מול האמולטור של Storage |
| `pnpm e2e` | Playwright ברוחב 360px ובמחשב, מול האמולטורים ונתוני הדוגמה |
| `pnpm build:print` | יצירה מחדש של טקסטורות ההדפסה והעיטורים ב־`public/print` |

## מבנה הפרויקט

</div>

```
src/
  app/(site)/          public pages: home, shop, category, product, list, custom, events, studio and legal pages
  app/admin/           admin PWA: today, inquiries, orders, catalogue, categories, materials, customers,
                       messages, settings, site content; service worker and session token
  app/api/             inquiries, auth session, media proxy, admin actions, tasks, webhooks, health
  components/ui/       design-system components
  components/site/     header, footer, home sections
  features/            catalog, inquiry, admin, media, notifications, printful, ai, tasks, consent, seo, content
  core/                schemas, data layer, auth, Firebase setup, task auth, WhatsApp and phone logic
  content/             long-form Hebrew copy: legal pages, default site copy (site-content.ts)
e2e/                   Playwright specs
infra/                 GCP setup script, Cloud Build checks, security rules tests, off-boarding
scripts/               seed, emulator wrapper, print-asset and icon generators
graphics/              generators for the editorial illustrations
docs/                  system guide, product plan, architecture, data model, deployment, legal drafts
```

<div dir="rtl">

| תיקייה | מה יש בה |
|---|---|
| `src/app/(site)` | הדפים הציבוריים: בית, חנות, קטגוריה, מוצר, רשימה, התאמה אישית, אירועים, הסטודיו והדפים המשפטיים |
| `src/app/admin` | אפליקציית הניהול: היום, פניות, הזמנות, קטלוג, קטגוריות, חומרים, לקוחות, הודעות, הגדרות, תוכן האתר |
| `src/app/api` | פניות, סשן התחברות, פרוקסי מדיה, פעולות ניהול, משימות, webhooks, בדיקת תקינות |
| `src/features` | הלוגיקה לפי תחום: קטלוג, פניות, ניהול, מדיה, התראות, Printful, AI, משימות, הסכמה, SEO, תוכן |
| `src/core` | סכמות, שכבת הנתונים, הזדהות, הגדרת Firebase, אימות משימות, לוגיקת וואטסאפ וטלפונים |
| `e2e`, `infra`, `scripts` | בדיקות Playwright, סקריפט ההקמה ב־GCP ובדיקות הכללים, סקריפטי עזר |

## בדיקות

| שכבה | כלים | בדיקות |
|---|---|---|
| יחידה | Vitest | 491 עוברות, 3 מדולגות |
| כללי אבטחה | אמולטורים של Firestore ו־Storage | 32 |
| צינור תמונות | אמולטור Storage | 3 |
| מקצה לקצה | Playwright ברוחב 360px ו־1280px, axe-core בכל מסך | 92 |

המספרים של חבילות האמולטור וה־Playwright הם מהריצה המלאה האחרונה (5 בדצמבר 2026). בדיקות שמירה על הסגנון
(`src/components/ui/guard.test.ts`, `src/features/guard.test.ts`) מכשילות את בדיקות היחידה כשמופיעים כיווני CSS
פיזיים, צבעי hex, צללים, מעברי צבע והפרות אחרות של חוזה העיצוב.

## תיעוד

| מסמך | תוכן |
|---|---|
| [מדריך המערכת](docs/system/README.md) | תרשימים של כל המערכת: צד לקוח, צד שרת, תשתית, נתונים |
| [ארכיטקטורה](docs/architecture.md) | רכיבי זמן הריצה, מסלולי בקשות, מודל האבטחה |
| [מודל הנתונים](docs/data-model.md) | אוספי Firestore, אינדקסים, כללי אבטחה, מבנה האחסון |
| [פריסה](docs/deployment.md) | סביבות, סודות, פריסה, משימות מתוזמנות, חזרה לאחור |
| [דרישות](docs/00-requirements.md) | דרישות הלקוחה המקוריות (עברית) |
| [תוכנית המוצר](docs/01-strategy-and-ux.md) | אסטרטגיה, חוויית משתמש ואפיון דף אחר דף (עברית), יחד עם מסמכים 02 עד 10 |
| [חוזה העיצוב](docs/02-brand-design-system.md) | פלטה, טיפוגרפיה, רכיבים וכללים לכל מסך |
| [טיוטות משפטיות](docs/legal/README.md) | תקנון, החזרות, פרטיות, נגישות ונוסחי הסכמה (עברית, ממתינות לבדיקה משפטית) |
| [מסירה](docs/handover.md) | כל מה שנשאר לפני מסירת האתר לתמרה (עברית) |
| [יומן שינויים](CHANGELOG.md) | היסטוריית גרסאות |

היצירות המקוריות, גיליונות האיורים הגולמיים ואב הטיפוס הראשון מצורפים
[לגרסה v1.0.0](https://github.com/danielhanoka-ui/tamara-studio/releases/tag/v1.0.0) ולא שמורים במאגר.

## רישיון

קנייני. כל הזכויות שמורות (c) 2026. ראו [LICENSE](LICENSE).

</div>
