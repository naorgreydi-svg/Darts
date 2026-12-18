# הקמת אפליקציית הדארטס כאתר משותף

המטרה: אתר שכל מי שיש לו את הקישור יכול לראות, ומי שיש לו את **קוד הקבוצה** יכול גם לשמור משחקים.
האתר מתארח בחינם ב-GitHub Pages, והנתונים נשמרים בחינם ב-Firebase של Google.

זמן משוער: 10–15 דקות, עדיף ממחשב. (שמות הכפתורים ב-Firebase עשויים להשתנות מעט.)

## 1. יצירת פרויקט ב-Firebase
1. נכנסים ל-https://console.firebase.google.com עם חשבון Google.
2. **Create a project** ← שם, למשל `darts` ← אפשר לכבות את Google Analytics ← **Create**.

## 2. מסד הנתונים (Firestore)
1. בתפריט: **Build ← Firestore Database ← Create database**.
2. מיקום: אחד באירופה (למשל `eur3`).
3. בוחרים **production mode** ← **Create**.
4. בלשונית **Rules** מוחקים את מה שיש ומדביקים את התוכן של הקובץ `firestore.rules`.
5. בשורה `request.resource.data.pin == "CHANGE-ME"` מחליפים את `CHANGE-ME` בקוד הקבוצה שבחרתם (למשל `bullseye42`). את הקוד הזה תיתנו לחברים.
6. **Publish**.

## 3. כניסה אנונימית
**Build ← Authentication ← Get started ← Sign-in method ← Anonymous ← Enable ← Save**.
(זה לא דורש מהחברים להירשם. כל מכשיר מקבל מזהה אוטומטי, ורק מכשיר שהזין את הקוד יכול לשמור.)

## 4. הגדרות לאתר
1. גלגל השיניים ליד **Project Overview ← Project settings**.
2. למטה, ב-**Your apps**, לוחצים על סמל ה-Web `</>`, נותנים כינוי ולוחצים **Register app** (בלי Firebase Hosting).
3. מעתיקים את האובייקט `firebaseConfig` (apiKey, authDomain, projectId וכו') ושולחים ל-Claude. אלה לא סיסמאות, מותר לשתף אותם.

## 5. אחרי ש-Claude מעלה את האתר
1. הכתובת תהיה בסגנון `https://<שם-המשתמש>.github.io/darts/`.
2. ב-Firebase: **Authentication ← Settings ← Authorized domains ← Add domain** ומוסיפים `<שם-המשתמש>.github.io`.
3. נכנסים לאתר, לוחצים בתחתית על **הזנת קוד קבוצה** ומזינים את הקוד. מעכשיו אפשר לשמור מהמכשיר הזה.

## העברת הנתונים מהגרסה ב-Claude
Claude יכול לייצא את הנתונים הקיימים לקובץ גיבוי. בתחתית האתר החדש לוחצים **ייבוא גיבוי** ובוחרים את הקובץ.

## טיפים
- בטלפון: "הוספה למסך הבית" בדפדפן, והאתר נפתח כמו אפליקציה עם אייקון.
- כדאי מדי פעם ללחוץ **ייצוא גיבוי** ולשמור את הקובץ.
- כדי להחליף את קוד הקבוצה: משנים אותו בכללי Firestore ו-Publish. מכשירים שכבר נכנסו ימשיכו לשמור. כדי לחסום את כולם, מוחקים ב-Firestore את האוסף `members`.
