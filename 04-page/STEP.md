# Step 4: put it in the page

1. Copy `04-page/wrapped.template.html` to `my-wrapped/wrapped.html`.
2. Replace the example between `/*CARDS*/` and `/*END*/` with everything in `cards.json`. Change nothing else.
3. If a sentence contains `</`, write it as `<\/`.
4. Open the page. Tap the right side to go on, the left side to go back.
5. No browser? Say so plainly. Ask the person to flip through every card once and tell you what looks wrong.

The page works on a phone or a computer, with no internet. Words get smaller to fit, so nothing should ever be cut off. If a card still looks crowded, cut words, not the size.

**Sharing it.** The page doesn't carry the pictures inside it. Sent alone, `wrapped.html` shows no pictures. Pick one:
- Take a screenshot of each card. This is the easiest one to post.
- Make one file that works alone: copy the page to `my-wrapped/wrapped-one-file.html` and replace each `picture` with the picture itself, written as `data:image/jpeg;base64,...`. Open it to check.
