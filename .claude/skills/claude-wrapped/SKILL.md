---
name: claude-wrapped
description: Make a short year-in-review recap of this repo's activity, a "Claude Wrapped" for the year. Use when the user runs /claude-wrapped or asks for a yearly recap.
---

# Claude Wrapped

Build a short recap of the user's work in this repository for the current year.

## Steps

1. Get the current year from the environment date.
2. Collect activity with git:
   - `git log --since="<year>-01-01" --format='%h %ad %s' --date=short`
   - Count commits, active days, and months with commits.
   - Count files touched: `git log --since="<year>-01-01" --name-only --format=`
3. Pick out highlights from commit subjects. Group them by theme, such as profile, projects, and fixes.
4. Write the recap in this order:
   - One headline line with the commit count.
   - Three to five highlight bullets.
   - One line on the most active month.
   - One line on what to focus on next, based on the commit themes.
5. Keep the whole recap under 150 words. Use plain sentences, no filler.

## Rules

- Use only git data. Do not invent metrics.
- If there are no commits this year, say so and stop.
- Do not commit or push. Show the recap in chat.
