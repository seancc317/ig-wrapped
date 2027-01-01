# Step 3: one picture per card

**Ask this first, and wait for the answer:**

> "Can you make pictures with any of these: ChatGPT, Gemini, Meta AI or Muse, Midjourney, something else, or nothing? And do you want pictures made from your own year, or a ready-made look?"

| Their answer | Do this |
|---|---|
| A tool you can use yourself | Path A. You make the pictures. |
| A tool only they can open | Path A. You write the prompts, they paste them in and give you the pictures. |
| Nothing, or "just use a look" | Path B. |
| A few pictures only | Path A for the cover, number 1 post and nickname cards. Path B for the rest. |

Never sign them up for a tool or spend their money. If a tool has a limit or a cost, tell them how many pictures you plan to make before you start.

## Path A: pictures from their year
Follow `03-pictures/MAKE-PROMPTS.md`. It turns `numbers.json` into one prompt per card.

## Path B: a ready-made look
Open `03-pictures/looks/README.md`. There are 10 looks, and each has the same 12 cards. Show the person `03-pictures/looks/all-looks.jpg` and let them pick one. Copy the pictures they need into `my-wrapped/pictures/`. Stay in one look so the cards belong together. Can't copy files? Write the picture's place instead, starting from `my-wrapped/`, like `../03-pictures/looks/clay/01-cover.jpg`, and tell the person to keep the whole folder together.

## Both paths
- Save each picture's name in that card's `picture` line in `cards.json`.
- Open every picture and look at it before you move on.
- No ready-made picture fits a card? Leave its `picture` out. The page colors that card by itself.
