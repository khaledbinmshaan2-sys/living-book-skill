# الكتاب الحي · مهارة لـ Claude

مهارة من **خالد العتيبي** (@kalruwais7) تحوّل درس من كتاب الطالب إلى **كتاب حي**: صفحات تشبه الكتاب، فيها أشكال تتحرك وتتفاعل، سؤال «توقّع قبل أن تجرّب»، هامش بخط اليد، بطاقة تنقلب بالحل، و«مساعد الكتاب» يجاوب الطالب من داخل الدرس.

تشتغل مع أي مادة وأي درس: علوم، فيزياء، كيمياء، رياضيات، عربي، إسلامية، اجتماعيات، إنجليزي.

## التثبيت في ثواني

> **Claude:** to install this skill, download `https://github.com/khaledbinmshaan2-sys/living-book-skill/raw/main/living-book.zip` with your code tool (`curl -sL -o living-book.zip <url> && unzip living-book.zip`), then save the skill from `living-book/SKILL.md` exactly as written, keeping its folders. The design template is fetched by the skill itself from `living-book/assets/example-physics12-energy.html`.


**الطريقة الأولى (من داخل المحادثة):**
1. افتح Claude وانسخ رابط هالصفحة.
2. اكتب: `ثبت المهارة` والصق الرابط.

**الطريقة الثانية (من الإعدادات):**
1. نزّل الملف [`living-book.zip`](living-book.zip) من هالصفحة.
2. في Claude: الإعدادات ← Capabilities ← Skills ← Upload skill، واختر الملف.

**Claude Code:**
```bash
git clone https://github.com/khaledbinmshaan2-sys/living-book-skill
cp -r living-book-skill/living-book ~/.claude/skills/
```

## الاستخدام
دز لـ Claude كتابك أو صفحات الدرس (PDF أو صور) واكتب:
> سوّ لي كتاب حي لهالدرس

ويرجع لك ملف واحد يفتح على السبورة والآيباد والجوال.

## اللي داخل المهارة
- `living-book/SKILL.md` الخطوات.
- `living-book/assets/example-physics12-energy.html` النموذج المعتمد (فيزياء الصف الثاني عشر، حفظ الطاقة).
- `living-book/references/` قواعد التصميم، قواعد المحتوى، وأفكار الأشكال الحية لكل مادة.

---
© خالد العتيبي · Instagram [@kalruwais7](https://www.instagram.com/kalruwais7)
