# Design rules: الكتاب الحي

The reference model `assets/example-physics12-energy.html` is the approved design. Reproduce it; do not invent a new look.

## What stays exactly the same
- Flat light background tinted from the book colour with a faint dot grid. No outer frame around the page.
- Top row: dark pill with the unit/chapter/lesson line (right), page name (centre), round dark page-number badge (left).
- Title: large, the LAST word in the accent colour, English name under it in italic serif only when the book has one (otherwise nothing under the title).
- Three columns on a computer: text column (right), live figure + controls (centre), margin card (left). On a phone: one column, title first, then the live figure, then the text.
- Cards: rounded 26px, soft border, card tint `--cd`. Labels are small dark pills («توقّع قبل أن تجرّب», «هامش الصفحة»).
- Prediction options: numbered dark circles, white rows. Right answer turns green, wrong turns red, then the reason appears.
- Under each figure: a thin shelf line with two drop lines ending in dots.
- Margin: handwritten notes (Caveat / Aref Ruqaa) in ink blue, live numbers.
- Flip card: question on the front, worked answer on the back.
- Bottom bar: dark pill, next/previous, page name and dots, night mode, sound on/off, and «مساعد الكتاب».
- Page turn animation, button sounds, reduced-motion support, focus rings, SVG icons (no emoji).
- Handle `@Kalruwais7` bottom-left with a thin line and a dot.

## What changes per book
- Colour tokens in the `@@EDIT colours` block, sampled from the teacher's student book (heading bands, title colour). Keep contrast readable (text on cards ≥ 4.5:1).
- Meaningful colours inside figures may follow the subject (for example energy: KE orange, PE blue, ME green). Keep them consistent on every page.

## Never
- No emoji as icons, no gradients-as-decoration, no extra frames or badges, no character mascots or names, no stock photos of people.
- Do not copy the look of any other creator's book; the model is built on the student book itself.
