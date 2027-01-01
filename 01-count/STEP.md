# Step 1: count the year

**Before you count, ask:** which account, which dates (default: January 1 to today), and names shown or hidden.

Look at the profile, their own posts, and Your activity (likes and comments they gave). Fill in a copy of `01-count/numbers.example.json` and save it as `my-wrapped/numbers.json`.

1. **Totals:** posts and Reels published (if Instagram only gives you one number for both, fill in `posts_and_reels` and write `null` for the other two), followers, following, first post of the year.
2. **Given:** posts they liked, posts they commented on.
3. **Received:** likes and comments on what they posted.
4. **Who they supported most:** top 5 accounts by likes plus posts commented on. Keep the two counts apart. If you only have one count and can't tell which kind it is, ask. No answer? Say so in the notes.
5. **Who showed up for them:** the people who commented most, with one exact short quote each.
6. **Top 5 posts by likes**, with dates, and the one people talked about most.
7. **Their longest comment:** its length and what it was about.
8. **Eras:** 3 to 5 stretches of the year that felt different. For each: dates, posts, likes, and what changed.

**Count twice.** Do the totals a second time. If the two counts differ, find out why or write `null`. If all you have is one list that somebody already counted, check that its parts add up to its totals, and say that in the notes.

**Watch for this.** These all happened to us:
- Instagram's total and the list you can scroll may not match. Save both. "1,705 likes, 1,687 of them readable" is honest.
- "Posts commented on" is not "comments written". One post can hold ten comments.
- Likes often come without dates. If you can't tell which year they belong to, set `likes_given_are_all_time` to `true`, list the number in `no_dates`, and say "all time", not "this year". For anything else without a date (top commenters, the longest comment, posts commented on), say "no date given".
- Old posts can disappear from a list. If a number went down since the last count, say so.

Write everything you couldn't see in `my-wrapped/count-notes.md`, with the date and time you counted.
