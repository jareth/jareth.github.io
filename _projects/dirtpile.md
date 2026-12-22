---
layout: project
short_name: dirtpile
name: Dirtpile
client: Personal Project
category: personal
tagline: Find new local music from triple j Unearthed, by place, style and related artists
technologies:
  - Python
  - JavaScript
  - Static Site
role: Solo Developer
---

[Dirtpile](https://dirtpile.au) helps you find new Australian music by where it's from and what it sounds like. It covers more than 7,800 artists from triple j Unearthed.

Unearthed has a huge range of artists, but its music page only filters by one genre at a time and always shows the newest first. I wanted to ask for something like "hyperpop in Brisbane", then keep going from one artist to the next.

### Exploring, Not Just Searching

Search is only there to find a starting point. Each artist page lists up to 24 related artists, and any of them can be your next step.

The strongest links are direct ones, where one artist has reviewed another or says they sound like them. After that it looks at shared influences and tags, and rare ones count for more. Every related artist shows the reason it's there, so you can judge the link for yourself.

### Styles Artists Don't Tag

Unearthed has 23 genres, which is too broad for finding something like hyperpop, and many styles are hardly tagged at all.

Most artists also list who they sound like, so Dirtpile uses that to fill the gaps. If several artists who sound like the same act tag themselves hyperpop, others who mention that act can show up too. These matches count for less, are marked as a guess, and can be turned off.

### Freshest First

Results favour artists who are active now, based on new uploads and recent reviews. Lifetime plays and review totals don't count, so new artists aren't buried under established ones.

### Keeping It Simple

Dirtpile is a static site with no database, search server or framework. Python scripts collect the public pages and build the data files, and the filtering and sorting happen in your browser.

My first version put everything in one 28 MB file. Now the home page loads a small file first, the main artist list loads in the background, and the details load when you open an artist.

### Respecting the Source

Dirtpile sends people back to Unearthed to listen, see artwork and read full reviews. In place of artwork, each artist gets a pattern of coloured shapes based on their genres and tags.

The data is collected slowly, and an automatic check makes sure the names and reviews of fans are never published. The site has no cookies, analytics or tracking.

Dirtpile is an independent project and is not affiliated with the ABC or triple j.
