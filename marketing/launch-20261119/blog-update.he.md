# Update to the existing supplier-inquiry article: Hebrew

**TLDR:** Hebrew additive section for the Hebrew version of the same article, at `https://anyx.app/blog/he/whatsapp-mcp-materials-supplier-inquiry`. Mapped against the current MDX source from blog `main` `06f0b69b935c622beb7c4c53447a35264639a377` (`translationKey: "whatsapp-mcp-materials-supplier-inquiry"`, `lang: "he"`). URL, canonical, narrative and the article's own example stay unchanged. Nothing has been applied.

## Constraints

Same as [blog-update.en.md](blog-update.en.md), applied to the Hebrew source:

- Keep the URL, canonical, `title`, `description`, `answer`, `publishDate: 2026-11-16`, `translationKey`, `takeaways` and `faq` unchanged. There is no `author` key; do not add one.
- Change `updatedDate` (currently `2026-11-16`) only on actual publication.
- Keep the frontmatter `cta` unchanged (`label: "לבדוק איך מחברים Anyx MCP"`, `href: "https://docs.anyx.app/developers/mcp-quickstart"`).
- Do not edit the article's own five-filter example, the J21/J22/J23 table, the existing `<PromptCard>`, `<Steps>` or the sample supplier question.

## Insertion points (exact literals in the current source)

| ID | Insert after | Insert before | Action |
| --- | --- | --- | --- |
| B1 | The paragraph beginning `מתחילים בקבוצה אחת ובבדיקה אחת. שואלים את בעל העסק אם הרשימה עזרה לו` (last paragraph of `## איך יודעים שהבדיקה הראשונה מספיק ברורה?`) | `## שאלות נפוצות` | Insert the new section below |
| B2 (optional) | The end of the B1 section | `## שאלות נפוצות` | Illustration; default is omit, as in English |

No body date or byline line exists, so there is no separate "updated" note in the body.

## B1: new section

```mdx
## אפשר להריץ את הבדיקה הזו כסקיל מוכן לסוכן?

השלבים שלמעלה עובדים עם כל אפליקציית AI תואמת שמחוברת ל־Anyx MCP. [Anyx Agent Kit](https://github.com/mkisilenko/anyx-agent-kit) אורז אותם כסקיל `anyx-materials-review`, אחד משמונה סקילים בקוד פתוח (MIT). הוא שומר כמויות לפי פריט, יחידה ועבודה מדויקים, משאיר תיקונים וביטולים גלויים, מפרט מה חסר, ומכין טיוטת פנייה לספק רק כשההודעות תומכות בה. התוצאה היא טיוטה לבדיקה שלכם. Anyx MCP מאפשר קריאה בלבד; פנייה לספק דורשת כלי נפרד באפליקציה ואישור שלכם לפעולה הזו.

1. **מתקינים את תיקיית הסקיל** אצל המארח. ב־Claude Code זו התיקייה `.claude/skills/anyx-materials-review/`.
2. **מחברים את Anyx MCP** עם חשבון שהקבוצות שלו כבר מחוברות, לפי [מדריך ה־MCP](https://docs.anyx.app/developers/mcp-quickstart) (באנגלית).
3. **מבקשים קבוצה אחת וטווח זמן אחד** בעזרת הבקשה הבאה.

<PromptCard lang="he" title="בדיקת חומרים עם Anyx Agent Kit" prompt="הפעל anyx-materials-review על GROUP_NAME לשבעת הימים האחרונים, באזור הזמן TIMEZONE. בדוק את הסטטוס ב־Anyx ובחר את הקבוצה המתאימה מתוך הרשימה שחזרה. מצא בקשות חומרים בפועל, תיקונים, ביטולים ויחידות מדויקות. הצג את הכמויות העדכניות שיש להן מקור, פרטים חסרים ומקורות. הכן טיוטת פנייה לספק רק אם המידע תומך בה. אל תמציא בקשה כשאין כזו, ואל תשלח את הטיוטה." />

בודקים את התוצאה מול המקורות, ובמיוחד את התיקון האחרון, לפני שמשתמשים בטיוטה. אם לא נמצאה בקשת חומרים שיש לה מקור בטווח שנבדק, זו התשובה לטווח הזה בלבד. היא לא מלמדת על המלאי או על הצורך העדכני, ולכן שאלת הרכישה נשארת פתוחה עד שמישהו בודק אותם.

בפיילוט של הערכה, הסקילים הותקנו והופעלו בפרויקט Claude Code חדש ב־17 בנובמבר 2026. אישור חיבור חדש הושלם ב־18 בנובמבר, וב־19 בנובמבר הסקילים קראו הודעות בדיקה סינתטיות דרך החיבור המאומת ב־Claude Code 2.1.328. הפיילוט לא אימת הפעלה אצל מארחים אחרים.

הערכה נמצאת בבטא ציבורית. צריך חשבון Anyx עם קבוצות מחוברות ומארח שתומך ב־Agent Skills וב־MCP מאומת. עדכון פרויקט ובדיקת חומרים לא דורשים יותר מזה. הכלים האופציונליים לדשבורד ולמצגת HTML דורשים Python; לסרטון נדרשים גם Hyperframes CLI קיים, Node 22 ומעלה, FFmpeg/FFprobe ו־Chrome.

[להורדת alpha.3 ב־GitHub](https://github.com/mkisilenko/anyx-agent-kit/releases/tag/v0.1.0-alpha.3) · [למדריך הבטא](https://github.com/mkisilenko/anyx-agent-kit/blob/main/docs/public-beta.md) (באנגלית)
```

## B2: optional illustration (default: omit)

```mdx
> **דוגמה להמחשה מתוך הערכה (נתונים סינתטיים).** תרחיש נפרד מהדוגמה הציבורית של הערכה, 17 בנובמבר 2026, 09:00–11:00. מספרי העבודות בו אינם קשורים לעבודות שמופיעות קודם במאמר.
>
> | עבודה | הבקשה העדכנית שיש לה מקור | חסר | מקורות |
> | --- | --- | --- | --- |
> | J21 | ארבע יחידות F20 (אחרי תיקון) | לא צוין | S4 |
> | J22 | שלוש יחידות F20 | לא צוין | S5 |
> | J25 | שתי קופסאות F20 | גודל האריזה | S2 |
>
> באותו חלון זמן, פרויקט J42 היה בהמתנה עד לקבלת היקף עבודה מתוקן וחתום. הבדיקה מחזיקה אותו בנפרד מהחומרים.
```

## Owner checklist

- [ ] Kit docs update merged before publishing.
- [ ] B1 inserted between the `מתחילים בקבוצה אחת ובבדיקה אחת.` paragraph and `## שאלות נפוצות`; nothing else in the body changed.
- [ ] URL, canonical, `title`, `publishDate`, frontmatter `cta`, `takeaways`, `faq` unchanged; `updatedDate` changed only on actual publication.
- [ ] Paths, skill names and placeholders render LTR inside RTL text.
- [ ] Links return 200; if B2 is used, its label is kept.
