<div dir="rtl">

# תשתית

הכול רץ בפרויקט Google Cloud אחד, `tamara-design` (פרויקט Firebase בתוכנית Blaze בתשלום). Firebase App Hosting
בונה את אפליקציית Next.js מ-GitHub ומריץ אותה על Cloud Run מאחורי ה-CDN שלו, בשני backends: ייצור מהענף `main`
ותצוגה מקדימה מהענף `develop`. הנתונים יושבים ב-`europe-west4` (הולנד): Firestore עם שני מסדי נתונים, שני דליי
Cloud Storage ו-Vertex AI. החריג היחיד הוא Cloud Tasks, שנמצא ב-`europe-west1` כי הוא לא זמין ב-`europe-west4`.
שני חשבונות שירות מחלקים ביניהם את התפקידים: `tamara-app` הוא זהות הריצה שקוראת לכל ממשקי Google, ול-`tamara-tasks`
אין שום תפקיד, והוא רק חותם על טוקני ה-OIDC ש-Cloud Scheduler ו-Cloud Tasks מציגים מול `/api/tasks/*`. הסודות
נטענים מ-Secret Manager בזמן ריצה; [`infra/setup.sh`](../../infra/setup.sh) יוצר כל משאב באופן אידמפוטנטי.

[מדריך המערכת](README.md) · [צד הלקוח](frontend.md) · [צד השרת](backend.md) · **תשתית** · [נתונים](data.md)

## טופולוגיה

</div>

```mermaid
flowchart LR
  GH["GitHub<br/>danielhanuka/tamara-design"]
  U(["מבקרים ותמרה"])
  subgraph AH["Firebase App Hosting · europe-west4"]
    direction TB
    CDN["CDN<br/>ודומיין מותאם<br/>tamara-design.biz"]
    PROD["שרת הייצור<br/>מהענף<br/>main · Cloud Run<br/>1 vCPU · 512 MiB<br/>בין 0 ל-4 מופעים"]
    PREV["שרת התצוגה המקדימה<br/>מהענף<br/>develop · Cloud Run<br/>tamara-preview--...hosted.app"]
  end
  subgraph DATA["נתונים<br/>europe-west4"]
    direction TB
    FSD[("Firestore (default)<br/>PITR<br/>שחזור עד 7 ימים אחורה<br/>גיבויים יומיים")]
    FSP[("Firestore preview<br/>PITR<br/>שחזור עד 7 ימים אחורה<br/>גיבויים יומיים")]
    UPL[("tamara-design.firebasestorage.app<br/>uploads/<br/>פרטי, נמחק אחרי 30 יום")]
    MED[("tamara-design-media<br/>גרסאות תמונה")]
  end
  subgraph ASYNC["רקע"]
    direction TB
    SCH["Cloud Scheduler · europe-west4<br/>reminders · digest · nightly"]
    CT["תור<br/>Cloud Tasks · tamara-tasks<br/>europe-west1"]
  end
  subgraph SVC["שירותי פלטפורמה"]
    direction TB
    SM["Secret Manager"]
    AUTH["Firebase Auth<br/>ספק הזהות<br/>Google"]
    AC["App Check<br/>reCAPTCHA Enterprise"]
    VX["Vertex AI Gemini<br/>europe-west4"]
    FCM["Firebase Cloud Messaging"]
  end
  GH -- "דחיפה לענף<br/>main / develop" --> AH
  U --> CDN --> PROD
  U --> PREV
  PROD --> FSD
  PREV --> FSP
  PROD --> UPL
  PROD --> MED
  PREV --> UPL
  PREV --> MED
  SCH -- "OIDC" --> PROD
  CT -. "OIDC<br/>היעדים מוכנים" .-> PROD
  PROD --> SVC
  classDef ext fill:#571e32,stroke:#391012,color:#fef7f6
  classDef run fill:#c88e90,stroke:#571e32,color:#391012
  classDef store fill:#fef7f6,stroke:#571e32,color:#391012
  classDef svc fill:#ebd2d1,stroke:#9a4f48,color:#391012
  class GH,U ext
  class CDN,PROD,PREV run
  class FSD,FSP,UPL,MED store
  class SCH,CT,SM,AUTH,AC,VX,FCM svc
  style AH fill:#c88e9018,stroke:#b1716b
  style DATA fill:#c88e9018,stroke:#b1716b
  style ASYNC fill:#c88e9018,stroke:#b1716b
  style SVC fill:#c88e9018,stroke:#b1716b
```

<div dir="rtl">

שני ה-backends חולקים את הפרויקט, את הדליים, את הסודות ואת הזהות `tamara-app`; לכל אחד מסד נתונים משלו ב-Firestore
וכתובת משלו. Gmail (חשבון Google Workspace, `admin@tamara-design.biz`) ו-Printful נמצאים מחוץ לפרויקט, ומתוארים
בפרק [הזהויות](#חשבונות-שירות-ומה-הם-רשאים-לקרוא) ובתהליכים של [צד השרת](backend.md).

## סביבות

| | ייצור | תצוגה מקדימה | מקומית |
|---|---|---|---|
| ענף | `main` | `develop` | כל ענף |
| סביבת ריצה | backend של App Hosting, `europe-west4` | backend של App Hosting, שם הסביבה `preview` | `next dev` |
| הגדרות | `apphosting.yaml` | `apphosting.yaml` + `apphosting.preview.yaml` | `.env.local` מתוך `.env.example` |
| כתובת | https://tamara-design.biz | `https://tamara-preview--tamara-design.europe-west4.hosted.app` | http://localhost:3000 |
| Firestore | `(default)` | `preview` | אמולטור, פרויקט `demo-tamara` |
| Storage | `tamara-design.firebasestorage.app`, `tamara-design-media` | אותם דליים | אמולטור Storage |
| דומיין האימות | `tamara-design.biz`, עם פרוקסי ל-`/__/auth` | כתובת ה-`hosted.app` שלה | אמולטור Auth |
| ה-audience של OIDC | `https://tamara-design.biz` | כתובת התצוגה המקדימה | הכותרת `x-dev-task-secret` |
| משימות מתוזמנות | שלוש, נוצרו במצב מושהה | אין | מופעלות ידנית |
| דוא״ל | Gmail ללא מפתח, בהאצלה ברמת הדומיין (DWD) | כבוי (`GMAIL_DWD_SERVICE_ACCOUNT=off`) | לא מוגדר |
| מנועי חיפוש | `SITE_INDEXING=off` עד ההשקה | תמיד `off` | |

`DEMO_DATA=1` הוא מצב רביעי: האתר הציבורי על קטלוג הדוגמה, בלי מסד נתונים, עם פניות שנשמרות בזיכרון בלבד וממשק
ניהול מושבת.

## צינור האספקה

</div>

```mermaid
flowchart LR
  DEV(["מפתח"]) --> PR["בקשת משיכה<br/>Pull request<br/>develop / main"]
  subgraph CI["GitHub Actions · ci.yml"]
    direction TB
    I["pnpm install<br/>--frozen-lockfile"] --> L["בדיקת סגנון<br/>lint"] --> TC["בדיקת טיפוסים<br/>typecheck"] --> U["בדיקות יחידה<br/>Vitest"] --> R["בדיקות כללי אבטחה<br/>באמולטורים"] --> M["בדיקות מדיה<br/>באמולטור<br/>Storage"] --> B["next build"]
    B -. "הרצה ידנית<br/>e2e: true" .-> E["Playwright + axe<br/>רוחב 360 פיקסלים ומחשב שולחני"]
  end
  PR --> CI
  CI -- "מיזוג" --> DVL["develop"]
  DVL -- "פריסה של<br/>App Hosting" --> PRV["שרת התצוגה המקדימה"]
  PRV -- "בדיקת<br/>/api/health<br/>דף הבית, החנות ופנייה אחת" --> MAIN["מיזוג<br/>develop → main"]
  MAIN -- "פריסה של<br/>App Hosting" --> PRD["ייצור<br/>tamara-design.biz"]
  RULES["firebase deploy --only<br/>firestore:rules,firestore:indexes,storage"] -. "בנפרד, ידנית" .-> FS[("כללי האבטחה<br/>Firestore · Storage")]
  classDef person fill:#571e32,stroke:#391012,color:#fef7f6
  classDef step fill:#c88e90,stroke:#571e32,color:#391012
  classDef env fill:#ebd2d1,stroke:#9a4f48,color:#391012
  classDef store fill:#fef7f6,stroke:#571e32,color:#391012
  class DEV person
  class I,L,TC,U,R,M,B,E,PR,RULES step
  class DVL,PRV,MAIN,PRD env
  class FS store
  style CI fill:#c88e9018,stroke:#b1716b
```

<div dir="rtl">

App Hosting בונה ופורס בעצמו בכל דחיפה לענף פעיל; ה-CI אף פעם לא פורס. חזרה לאחור: בוחרים פריסה קודמת ב-Firebase
console, או מבטלים (revert) את הקומיט. טריגר אופציונלי של Cloud Build, שמוגדר
ב-[`infra/cloudbuild.checks.yaml`](../../infra/cloudbuild.checks.yaml), מריץ את אותן בדיקות ועוד Playwright על
בקשות משיכה. כללי האבטחה והאינדקסים נפרסים בנפרד; `infra/setup.sh` פורס אותם לשני מסדי הנתונים.

## חשבונות שירות ומה הם רשאים לקרוא

</div>

```mermaid
flowchart LR
  subgraph ids["זהויות"]
    direction TB
    APP["tamara-app<br/>סביבת הריצה של<br/>App Hosting<br/>בשני השרתים"]
    TASKS["tamara-tasks<br/>בלי תפקידים בפרויקט"]
  end
  subgraph proj["תפקידי הפרויקט של<br/>tamara-app"]
    direction TB
    R1["datastore.user<br/>Firestore"]
    R2["firebaseauth.admin<br/>הרשאות מותאמות ועוגיות סשן"]
    R3["cloudtasks.enqueuer"]
    R4["aiplatform.user<br/>Vertex AI"]
    R5["firebasecloudmessaging.admin<br/>Web Push"]
    R6["הרשאות כתיבה<br/>ליומנים, לדיווח שגיאות ולניטור"]
  end
  subgraph scoped["הרשאות ממוקדות עבור<br/>tamara-app"]
    direction TB
    S1["storage.objectAdmin<br/>על שני הדליים"]
    S2["secretAccessor<br/>על כל סוד"]
    S3["serviceAccountTokenCreator<br/>על עצמו<br/>טוקנים מותאמים וחתימה של Gmail<br/>signJwt"]
    S4["serviceAccountUser<br/>על החשבון<br/>tamara-tasks"]
  end
  SCH["Cloud Scheduler"] -- "טוקן<br/>OIDC<br/>בזהות" --> TASKS
  CT["Cloud Tasks"] -- "טוקן<br/>OIDC<br/>בזהות" --> TASKS
  TASKS -- "aud + email<br/>נבדקים על ידי<br/>/api/tasks/*" --> APP
  APP --> proj
  APP --> scoped
  S3 --> GM["Gmail API<br/>באמצעות<br/>Workspace domain-wide delegation<br/>scope gmail.send"]
  classDef id fill:#571e32,stroke:#391012,color:#fef7f6
  classDef role fill:#ebd2d1,stroke:#9a4f48,color:#391012
  classDef svc fill:#c88e90,stroke:#571e32,color:#391012
  class APP,TASKS id
  class R1,R2,R3,R4,R5,R6,S1,S2,S3,S4 role
  class SCH,CT,GM svc
  style ids fill:#c88e9018,stroke:#b1716b
  style proj fill:#c88e9018,stroke:#b1716b
  style scoped fill:#c88e9018,stroke:#b1716b
```

<div dir="rtl">

להרשאת Token Creator של החשבון על עצמו יש שתי מטרות: `/admin/session-token` חותם על טוקנים מותאמים של Firebase,
ושולח ה-Gmail חותם על ה-JWT של ההאצלה דרך IAM Credentials API, כך שלא קיים אף מפתח של חשבון שירות. התצוגה
המקדימה והייצור חולקים את `tamara-app`; הפרדה ביניהם היא משימה פתוחה ב-[docs/deployment.md](../deployment.md).

## סודות

| סוד (Secret Manager) | משתנה | משמש ל |
|---|---|---|
| `admin-emails` | `ADMIN_EMAILS` | רשימת ההיתרים של הבעלים, נמעני הדוא״ל |
| `support-emails` | `SUPPORT_EMAILS` | רשימת ההיתרים של התמיכה |
| `rate-limit-salt` | `RATE_LIMIT_SALT` | גיבוב כתובות הלקוחות; בלעדיו פניות נדחות |
| `firebase-web-api-key`, `firebase-web-app-id` | `NEXT_PUBLIC_FIREBASE_API_KEY`, `NEXT_PUBLIC_FIREBASE_APP_ID` | הגדרות ציבוריות לדפדפן, מוטמעות בזמן הבנייה |
| `recaptcha-secret-key` | `RECAPTCHA_SECRET_KEY` | App Check / reCAPTCHA Enterprise |
| `printful-api-key` | `PRINTFUL_API_KEY` | טיוטות הזמנה |
| `printful-webhook-secret` | `PRINTFUL_WEBHOOK_SECRET` | חתימת ה-HMAC של ה-webhook |

כל סוד משוכפל רק ב-`europe-west4`, ניתן לקריאה על ידי `tamara-app`, וכל backend צריך הרשאה משלו
(`firebase apphosting:secrets:grantaccess <secret> --backend <id>`). ערכים ציבוריים (מפתח האתר, מפתח VAPID ומזהה
GA4 של האנליטיקה) הם משתנים רגילים ב-`apphosting.yaml`.

## גבולות אמון

</div>

```mermaid
flowchart LR
  subgraph net["אינטרנט: לא מהימן"]
    direction TB
    VIS(["דפדפן המבקר"])
    ADM(["דפדפן הניהול<br/>Firebase ID token · __session cookie"])
    PFW(["Printful"])
  end
  subgraph edge["Next.js · App Hosting"]
    direction TB
    G1{{"נתיבים ציבוריים<br/>Origin · App Check · Zod<br/>הגבלת קצב, רשימת נתיבים מותרים"}}
    G2{{"נתיבי ניהול<br/>Origin<br/>סשן מאומת, תפקיד ורשימת היתרים"}}
    G3{{"נתיבי משימות<br/>Google OIDC · tamara-tasks"}}
    G4{{"Webhook<br/>חתימת<br/>HMAC"}}
    SRV["קוד השרת<br/>Admin SDK · tamara-app"]
  end
  subgraph gcp["Google Cloud<br/>מהימן"]
    direction TB
    RULES{{"firestore.rules / storage.rules<br/>role claim + staff/uid"}}
    FS[("Firestore")]
    ST[("Storage")]
    GOOG["Scheduler, Tasks"]
  end
  VIS --> G1 --> SRV
  ADM --> G2 --> SRV
  PFW --> G4 --> SRV
  GOOG --> G3 --> SRV
  ADM -- "client SDK" --> RULES
  RULES --> FS
  RULES --> ST
  SRV -- "IAM<br/>עוקף את הכללים" --> FS
  SRV --> ST
  classDef person fill:#571e32,stroke:#391012,color:#fef7f6
  classDef guard fill:#9a4f48,stroke:#391012,color:#fef7f6
  classDef app fill:#c88e90,stroke:#571e32,color:#391012
  classDef store fill:#fef7f6,stroke:#571e32,color:#391012
  class VIS,ADM,PFW person
  class G1,G2,G3,G4,RULES guard
  class SRV,GOOG app
  class FS,ST store
  style net fill:#9a4f4818,stroke:#9a4f48,stroke-dasharray: 5 5
  style edge fill:#c88e9018,stroke:#b1716b
  style gcp fill:#ebd2d118,stroke:#571e32
```

<div dir="rtl">

- **מבקרים אף פעם לא מגיעים למסד הנתונים.** הדפים הציבוריים ו-`/api/inquiries` משתמשים ב-Admin SDK בשרת; הכללים
  דוחים כל בקשת לקוח שאינה של איש צוות.
- **אנשי צוות צריכים שני מפתחות.** הכללים דורשים את ה-custom claim בשם `role` וגם מסמך `staff/{uid}`; מטפלי הנתיבים
  בודקים מחדש את רשימת ההיתרים בכל בקשה. הסרת כתובת מבטלת את הגישה בכניסה הבאה של הבעלים, גם כשטוקן ישן עדיין בתוקף.
  כללי Storage בודקים רק את ה-claim (אין שם נתוני לקוחות).
- **אי אפשר לדרוס הזמנות.** `token` ו-`createdAt` אינם ניתנים לשינוי לפי הכללים, ולכן המרה שנייה מטלפון אחר נדחית.
- **CSRF:** כל נתיב דפדפן שמשנה מצב משווה את `Origin` לכתובת האתר (וגם מול `AUTH_EXTRA_ORIGINS`).
- **כותרות:** HSTS עם preload, `X-Frame-Options: DENY` (ו-`SAMEORIGIN` בנתיבים של ה-auth helper בלבד), `nosniff`,
  מדיניות referrer מחמירה, Permissions-Policy, ו-Content-Security-Policy במצב דיווח בלבד עד שהאתר בייצור ייבדק
  ויימצא נקי.
- **אין מידע אישי בלוגים.** המטפלים רושמים רק את סוג השגיאה; בדיקה מוודאת זאת עבור שולח ה-Gmail.
- **המדיה נשארת פרטית.** מדיניות השיתוף של הארגון, שמוגבלת לדומיין, עלולה לחסום דליים ציבוריים, ולכן גרסאות
  התמונה מוגשות דרך הפרוקסי `/api/media` עם תבנית נתיב מחמירה.

## ניטור ובקרת עלויות

| משאב | הגדרה |
|---|---|
| בדיקת הזמינות `tamara-health` | `GET https://tamara-design.biz/api/health` כל 5 דקות |
| מדיניות ההתראה "tamara site down" | בדיקת הזמינות נכשלת במשך 10 דקות, דוא״ל אל `admin@tamara-design.biz` |
| התקציב `tamara-design-monthly` | 20 במטבע החיוב, התראות ב-50, 90 ו-100 אחוז |
| תור Cloud Tasks | 5 שיגורים בשנייה, 5 במקביל, 5 ניסיונות, השהיה בין 10 ל-600 שניות |
| הגבלות קצב | 30 פניות בכל 10 דקות לכל לקוח (לפי גיבוב), 60 בדקה לכל מופע |
| Vertex AI | מכסת הבקשות היומית הונמכה ידנית (סעיף 7 ברשימת התיוג של ההתקנה) |
| TTL ב-Firestore | `rateLimits.expiresAt` |

</div>
