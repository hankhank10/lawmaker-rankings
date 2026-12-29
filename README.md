# Lawmaker International Rankings

Which country has the best healthcare? The freest press? The biggest army for its size?

[Lawmaker](https://alpha.lawmakergame.com) is a multiplayer political simulation game, and its
[International Rankings](https://alpha.lawmakergame.com/international-rankings/) compare every country in
its world. This is where players' ideas for new rankings live, along with suggested changes to the ones
already in the game.

**[Open the International Ranking Designer →](https://rankings.lawmakergame.com)**

## Make your own

You don't need a GitHub account, and you don't need to write any code.

1. **Start somewhere.** In the designer, begin a new ranking, load one from the game, or choose
   **Load a draft** to open another player's.
2. **Decide what counts.** Pick figures such as GDP, spending or infrastructure, and choose how much each one
   matters. Then decide which laws should raise or lower a country's score. The ranking updates as you go,
   using the real countries in the game.
3. **Share it.** Choose **Share draft**, log in to Lawmaker and explain why you ranked countries the way you
   did. Your draft appears here, and in the designer for everyone else, within a few minutes.
4. **Pass it on.** Use **Copy link** to send people straight to your draft in the designer.

Disagree with somebody's weights? Open their draft, change it and share your own version. Theirs stays as it is.

## Good to know

- **Drafts are public.** Yours is credited to your party, and your player number appears in this repository's
  history. Your email address never does.
- **You can't edit or remove a draft once it's shared**, so check it first. You can always share a new version.
- **Everything you write is moderated**, including the title, description and rationale.
- **Sharing a draft doesn't put it in the game.** Lawmaker chooses which ones are added.

## What makes a good ranking

- **It measures one clear idea.** "Press Freedom" is easier to argue about than "Best Country".
- **Its description reads like a UN report.** Say what the ranking tells you about life in a country, not how
  the score is worked out.
- **Its rationale defends the weights.** Why does this law cost 16% and that one only 4%?

## What's in here

| Folder | Contents |
| --- | --- |
| `rankings/` | New rankings, one file each |
| `changes/` | Suggested changes to rankings already in the game |

A folder appears once the first draft of its kind is shared. Each draft is a small JSON file holding its title,
description, category, author and rationale, and the figures and laws behind the ranking. To see one in action,
open it in the designer with **Load a draft**, or download the file and use **Load from file**.
