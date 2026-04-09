<div dir="rtl">

<p align="center">
  <a href="https://opencode.ai">
    <picture>
      <source srcset="packages/console/app/src/asset/logo-ornate-dark.svg" media="(prefers-color-scheme: dark)">
      <source srcset="packages/console/app/src/asset/logo-ornate-light.svg" media="(prefers-color-scheme: light)">
      <img src="packages/console/app/src/asset/logo-ornate-light.svg" alt="OpenCode logo">
    </picture>
  </a>
</p>
<p align="center">סוכן הקידוד ה-AI בקוד פתוח.</p>
<p align="center">
  <a href="https://opencode.ai/discord"><img alt="Discord" src="https://img.shields.io/discord/1391832426048651334?style=flat-square&label=discord" /></a>
  <a href="https://www.npmjs.com/package/opencode-ai"><img alt="npm" src="https://img.shields.io/npm/v/opencode-ai?style=flat-square" /></a>
  <a href="https://github.com/anomalyco/opencode/actions/workflows/publish.yml"><img alt="Build status" src="https://img.shields.io/github/actions/workflow/status/anomalyco/opencode/publish.yml?style=flat-square&branch=dev" /></a>
</p>

<p align="center">
  <a href="README.md">English</a> |
  <a href="README.zh.md">简体中文</a> |
  <a href="README.zht.md">繁體中文</a> |
  <a href="README.ko.md">한국어</a> |
  <a href="README.de.md">Deutsch</a> |
  <a href="README.es.md">Español</a> |
  <a href="README.fr.md">Français</a> |
  <a href="README.it.md">Italiano</a> |
  <a href="README.da.md">Dansk</a> |
  <a href="README.ja.md">日本語</a> |
  <a href="README.pl.md">Polski</a> |
  <a href="README.ru.md">Русский</a> |
  <a href="README.bs.md">Bosanski</a> |
  <a href="README.ar.md">العربية</a> |
  <a href="README.he.md">עברית</a> |
  <a href="README.no.md">Norsk</a> |
  <a href="README.br.md">Português (Brasil)</a> |
  <a href="README.th.md">ไทย</a> |
  <a href="README.tr.md">Türkçe</a> |
  <a href="README.uk.md">Українська</a> |
  <a href="README.bn.md">বাংলা</a> |
  <a href="README.gr.md">Ελληνικά</a> |
  <a href="README.vi.md">Tiếng Việt</a>
</p>

[![OpenCode Terminal UI](packages/web/src/assets/lander/screenshot.png)](https://opencode.ai)

---

### התקנה

```bash
# YOLO
curl -fsSL https://opencode.ai/install | bash

# מנהלי חבילות
npm i -g opencode-ai@latest        # או bun/pnpm/yarn
scoop install opencode             # Windows
choco install opencode             # Windows
brew install anomalyco/tap/opencode # macOS ו-Linux (מומלץ, תמיד מעודכן)
brew install opencode              # macOS ו-Linux (formula רשמי של brew, מתעדכן בתדירות נמוכה יותר)
sudo pacman -S opencode            # Arch Linux (Stable)
paru -S opencode-bin               # Arch Linux (הגרסה האחרונה מ-AUR)
mise use -g opencode               # כל מערכת הפעלה
nix run nixpkgs#opencode           # או github:anomalyco/opencode לענף הפיתוח האחרון
```

> [!TIP]
> הסירו גרסאות ישנות מ-0.1.x לפני ההתקנה.

### יישום דסקטופ (BETA)

OpenCode זמין גם כיישום דסקטופ. להורדה ישירה מ-[עמוד הגרסאות](https://github.com/anomalyco/opencode/releases) או מ-[opencode.ai/download](https://opencode.ai/download).

| פלטפורמה              | הורדה                                 |
| --------------------- | ------------------------------------- |
| macOS (Apple Silicon) | `opencode-desktop-darwin-aarch64.dmg` |
| macOS (Intel)         | `opencode-desktop-darwin-x64.dmg`     |
| Windows               | `opencode-desktop-windows-x64.exe`    |
| Linux                 | `.deb`, `.rpm`, או AppImage           |

```bash
# macOS (Homebrew)
brew install --cask opencode-desktop
# Windows (Scoop)
scoop bucket add extras; scoop install extras/opencode-desktop
```

#### תיקיית ההתקנה

סקריפט ההתקנה מכבד את סדר העדיפויות הבא עבור נתיב ההתקנה:

1. `$OPENCODE_INSTALL_DIR` - תיקיית התקנה מותאמת אישית
2. `$XDG_BIN_DIR` - נתיב תואם XDG Base Directory Specification
3. `$HOME/bin` - תיקיית הבינרי הסטנדרטית של המשתמש (אם היא קיימת או ניתנת ליצירה)
4. `$HOME/.opencode/bin` - ברירת מחדל חלופית

```bash
# דוגמאות
OPENCODE_INSTALL_DIR=/usr/local/bin curl -fsSL https://opencode.ai/install | bash
XDG_BIN_DIR=$HOME/.local/bin curl -fsSL https://opencode.ai/install | bash
```

### סוכנים

OpenCode כולל שני סוכנים מובנים שאפשר לעבור ביניהם באמצעות מקש ה-`Tab`.

- **build** - סוכן ברירת המחדל עם גישה מלאה לעבודת פיתוח
- **plan** - סוכן לקריאה בלבד לניתוח וחקירת קוד
  - דוחה עריכת קבצים כברירת מחדל
  - מבקש הרשאה לפני הרצת פקודות bash
  - אידיאלי לחקירת קוד לא מוכר או לתכנון שינויים

בנוסף כלול תת-סוכן **general** לחיפושים מורכבים ומשימות מרובות שלבים.
זה נעשה שימוש פנימי ואפשר להפעיל אותו באמצעות `@general` בהודעות.

למידע נוסף על [סוכנים](https://opencode.ai/docs/agents).

### תיעוד

למידע נוסף על הגדרת OpenCode, [**עברו לתיעוד שלנו**](https://opencode.ai/docs).

### תרומה

אם אתם מעוניינים לתרום ל-OpenCode, אנא קראו את [מסמך התרומה](./CONTRIBUTING.md) שלנו לפני שליחת pull request.

### בנייה מעל OpenCode

אם אתם עובדים על פרויקט שקשור ל-OpenCode ומשתמש ב-"opencode" כחלק מהשם שלו, למשל "opencode-dashboard" או "opencode-mobile", אנא הוסיפו הערה ל-README שלכם כדי להבהיר שהוא לא נבנה על ידי צוות OpenCode ואינו מזוהה איתנו בשום צורה.

### שאלות נפוצות

#### במה זה שונה מ-Claude Code?

הוא דומה מאוד ל-Claude Code מבחינת יכולות. להלן ההבדלים העיקריים:

- 100% קוד פתוח
- לא מקובע לשום ספק. למרות שאנחנו ממליצים על המודלים שאנחנו מספקים באמצעות [OpenCode Zen](https://opencode.ai/zen), אפשר להשתמש ב-OpenCode עם Claude, OpenAI, Google, או אפילו מודלים מקומיים. ככל שמודלים מתפתחים, הפערים ביניהם ייסגרו והמחירים יירדו, כך שחשוב להיות בלתי תלויים בספק.
- תמיכת LSP מובנית
- מיקוד ב-TUI. OpenCode נבנה על ידי משתמשי neovim ויוצרי [terminal.shop](https://terminal.shop); אנחנו הולכים לדחוף את הגבולות של מה שאפשרי בטרמינל.
- ארכיטקטורת client/server. זה מאפשר, למשל, ל-OpenCode לרוץ במחשב שלכם בזמן שאתם מפעילים אותו מרחוק מיישום נייד, כלומר ה-TUI frontend הוא רק אחד מהלקוחות האפשריים.

---

**הצטרפו לקהילה שלנו** [Discord](https://discord.gg/opencode) | [X.com](https://x.com/opencode)

</div>
