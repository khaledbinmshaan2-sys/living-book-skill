# Live figure ideas by subject

Turn the book's own figure into something the student can touch. Keep the book's figure number and caption.

## Physics (examples already built in the reference file)
- Ball thrown up: slider for v₀, launch, live KE/PE/ME bars (`mBall`).
- Particles vibrating with temperature: internal energy (`mHeat`).
- Box sliding with friction until it stops, heat bar grows (`mFric`).
- Pendulum: drag the bob to an angle, release, energy graph with moving dots (`mPend`).
- Dropped object worked example (`mDrop`), ramp with friction (`mRamp`), roller coaster with draggable hills (`mCoaster`), cover energy bars (`mCover`).

## Chemistry
- Particles of a gas in a box: temperature/volume sliders, pressure gauge changes.
- Balancing an equation: +/− buttons on coefficients, atom counters turn green when balanced.
- pH scale: slide concentration, colour of the indicator and the number change.

## Biology / Science
- Cell parts: tap a part to highlight it and show the book's label.
- Food chain: remove a living thing, population bars react.
- Plant and light: light slider, bubbles of oxygen speed up.

## Mathematics
- Graph of a function from the book: sliders for the coefficients, the curve moves, key points labelled.
- Geometry figure: drag a vertex, angles and areas update live.
- Fractions/percentages: drag to shade a bar, the fraction and percent update.

## Arabic / Islamic studies
- Sentence parsing (الإعراب): tap each word to reveal its role and sign, colour-coded.
- Verb conjugation wheel: choose the pronoun, the verb form changes.
- Tajweed rule: tap the highlighted letters to hear and see the rule name.
- Story map: timeline of events that the student orders by dragging.

## Social studies
- Map from the book: tap regions to reveal names and facts from the lesson.
- Timeline: slider moves through dates, events appear.

## English
- Sentence builder: drag words into order, the sentence turns green when correct.
- Tense switch: choose a time marker, the verb changes.

Rules: one live figure per page, numbers or labels that change live, a «try» action that calls `api.ran()`, and nothing that is not in the lesson.
