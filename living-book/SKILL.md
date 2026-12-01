---
name: living-book
description: Turn pages of a student textbook (PDF or photos) into a «الكتاب الحي» living book, an interactive Arabic page-by-page lesson with live figures, predict-then-try questions, a handwritten margin and a book helper. Use when a teacher sends book pages and asks for a living book (كتاب حي، الكتاب الحي، حوّل الكتاب، خلّ الدرس تفاعلي).
---

# الكتاب الحي (Living Book)

By **Khaled Al-Otaibi (خالد العتيبي)**, teacher and trainer, Instagram @kalruwais7.

The teacher sends a lesson from the student book (a PDF, photos or screenshots of the pages). You return ONE self-contained HTML file (an artifact) that looks and behaves exactly like the reference model in `assets/example-physics12-energy.html`, with the teacher's lesson inside it.

## Get the reference model first

The design lives in ONE file: `assets/example-physics12-energy.html`. If that file is not next to this SKILL.md (for example the skill was saved from a chat and only SKILL.md was kept), download it before anything else:
- With a code/bash tool: `curl -sL https://raw.githubusercontent.com/khaledbinmshaan2-sys/living-book-skill/main/living-book/assets/example-physics12-energy.html -o example.html`
- Otherwise fetch that same URL and use the full raw file.
Never rebuild the design from memory; always start from this file.

The reference model is a finished, approved design. Your job is to change the CONTENT, the LIVE FIGURES and the BOOK COLOURS. Do not redesign anything else.

## Steps

1. **Read the pages the teacher sent.** If you cannot open the PDF (for example Claude Code says `pdftoppm` or another PDF tool is missing), try once with what you have (Python `pypdf`/`fitz` if installed); if that fails, ask the teacher to send photos or screenshots of the pages instead. Never guess the content. Extract the lesson title (Arabic and the English name if the book has one), the unit/chapter/lesson line, every paragraph, the key terms, equations, worked examples, questions, the figures with their numbers and captions, and the page number printed on each page. If something is unreadable, ask once; never invent it.
2. **Split the lesson into pages.** One main idea = one page. The first page is the cover with the lesson objectives. Usually 5 to 9 pages. Keep the book's order and the book's headings.
3. **Pick one live figure per page.** Each static figure in the book becomes something the student can drag, slide or launch, with numbers that change live (bars, a graph, a counter). See `references/live-figures.md` for ideas in every subject (science, math, Arabic, Islamic studies, social studies, English…).
4. **Copy the reference file** `assets/example-physics12-energy.html` and edit only the places marked `@@EDIT`. The file is large (about 80 KB): do not try to read it in one go. Search for `@@EDIT` (grep or find) and read only those blocks and the module you are replacing; everything else stays as it is.
   The edit places:
   - `badge`: subject · grade · lesson · «الكتاب الحي».
   - `colours`: the book's own colours (see Design rules).
   - `RUNHEAD` and `BOOKPAGES`: the line printed at the top of the book page and the real page number for each page, in order.
   - `modules`: one module function per page (API below). Delete the physics modules you do not use.
   - `pages` (`PAGES` array): the lesson content.
   - `helper`: the subject and lesson described in the helper prompt, and a few local fallback answers.
5. **Write each page in `PAGES`:**
   ```js
   {name:'short name for the bar', title:'العنوان كما في الكتاب', en:'English title or empty', mod:mYourModule,
    body:`<p>النص كما في الكتاب… <span class="term">المصطلح<i>English Term</i></span> …</p>`,
    eq:eq('a = b + c'),               // equations, left-to-right; use '' if none
    predict:{q:'سؤال توقّع', opts:['خيار ١','خيار ٢','خيار ٣'], ok:1, why:'سبب الإجابة الصحيحة من الدرس'},
    flip:{q:'سؤال من الكتاب أو مثال', a:'الحل خطوة بخطوة'}}
   ```
   `en` is the English title ONLY when the book prints one (science, math, physics, chemistry…). For Arabic, Islamic studies, social studies and any book without English titles, leave `en:''`; never invent a translation.
   Every page has: title (+ English name when the book has it), the book text with highlighted terms, an equation box when the lesson has one, the live figure with its figure number and caption from the book, the handwritten margin (notes returned by the module), a «توقّع قبل أن تجرّب» question, and a flip card «ارفع الورقة لترى الإجابة».
6. **Check against the book.** Page numbers, figure numbers and captions must match the student book exactly. Run through every page: every figure moves, every prediction reveals only after the student tries, numbers are right.
7. **Deliver** the single HTML file as an artifact (or a downloadable .html file if artifacts are off). It must work offline on a smart board, iPad and phone.

## The book's own pictures

Maps, photos, artwork and drawings that cannot be rebuilt in code (a world map, a hand, a historical photo, a calligraphy sample) may be taken from the teacher's pages: crop that figure from the page image and embed it inside the file as a base64 `data:` image (JPEG, max ~900 px wide, quality ~80) so the file still works offline. Then make it live ON TOP of the picture: tappable points, labels that appear, a slider that reveals, drag-to-match. Keep the figure number and caption exactly as in the book. Diagrams that can be drawn (graphs, circuits, shapes, number lines, pie charts) are still drawn in SVG so they can move.

## Other subjects and activity pages

The reference model is physics, but the same frame fits every subject. Replace the physics modules completely; keep the page frame, margin, prediction, flip card, bar and helper. Ideas per subject are in `references/live-figures.md`. Book activities become live too:
- «لوّن / ظلّل» → tap regions to colour them, then «تحقق».
- «اكتب / أكمل» → tap a blank to choose from the book's words.
- «صِل / طابق» → drag or tap pairs; correct pairs lock in green.
- «رتّب» → drag cards into order.
- «ضع دائرة / اختر» → tap the choice; wrong ones shake with the reason from the book.
Change the helper prompt and its local answers to the new subject and lesson (the `@@EDIT helper` block), so «مساعد الكتاب» never talks about physics.

## Colours

You cannot sample pixels by eye reliably. If you have a code tool, read the colour of the book's main heading band from the page image (for example with Python Pillow: average the pixels inside the heading band). Without a code tool, pick the closest colour you can see and say so to the teacher. If unsure, keep the teal.

## Module API (live figure)

```js
function mExample(api){
  const svg=api.fig(600,400,['الشكل (١٢):','تعليق الشكل كما في الكتاب']); // SVG canvas + caption
  const s=api.slider({label:'الكتلة m',min:1,max:10,step:.5,value:2,unit:'كجم',dec:1,onInput:v=>{m=v;draw();}});
  api.button('أطلق','',()=>{run=true;sfx('launch');});  // '' = filled button
  api.button('أعد','ghost',()=>{reset();});               // 'ghost' = outline button
  api.hint('اسحب الكرة أو غيّر القيمة.');
  // when one try of the experiment is finished, call api.ran() → reveals the prediction answer
  return{
    tick(dt){/* animation each frame, dt in seconds */},
    notes:()=>[L(`F = ${n(F)} N`),R('ملاحظة بالعربي')],   // handwritten margin lines (L = left-to-right, R = right-to-left)
    state:()=>'وصف قصير للحالة الحالية بالأرقام',          // sent to the helper
    explain:()=>'شرح الحالة الحالية في جملتين'             // helper fallback
  };
}
```
Helpers already in the file: `S(tag,attrs,parent)` makes SVG elements, `T(parent,x,y,text,attrs)` SVG text, `bars(svg,x,y,w,h,[{lab,col}],gap)` live bar chart (`.set(values,max,suffix)`), `arrowDefs`, `pchip` (smooth curve), `n(x,d)` Arabic-digit number inside LTR, `ar(x,d)` Arabic digits, `clamp`, `rad`, `sfx('tick'|'page'|'launch'|'hit'|'ok'|'no')`.

## Design rules (do not break)

Read `references/design-rules.md`. In short:
- Keep the reference layout, components, fonts, motion, bottom bar, sounds and helper exactly as they are.
- Colours come from the teacher's student book: sample the main heading colour of the book pages and put it in `--acc` (darker) / `--acc2` (lighter); `--cr` is a very light tint of it for the background, `--cd` a slightly darker tint for cards, `--bk` a very dark ink of the same hue. Do the same for the dark theme block. If unsure, keep the teal.
- Keep the signature `@Kalruwais7` bottom-left (skill credit).
- Arabic right-to-left; equations, symbols and units left-to-right.
- Plain names only. The helper is «مساعد الكتاب».

## Content rules (do not break)

Read `references/content-rules.md`. In short:
- Same content as the student book, word for word where possible. Never add information that is not in the book; never change a definition.
- Page and figure numbers identical to the book.
- Every figure moves and reacts; the student predicts first, then sees the answer.
- Calculations inside the simulation use the book's own equations and constants.
- Use «الصف» not «الفصل» for classroom.
- One file, no external files except Google Fonts.
