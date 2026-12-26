# The blind judge

An AI that gets six websites with the names covered, and has to pick out the newcomer's. The newcomer is you.

My agents ran it on one version of my portfolio after another, until it picked somebody else's twice in a row. It takes one prompt and six pictures. I've tried it with Claude and with Codex.

## 1. Make the line-up

1. Pick five good sites of the same kind as yours, all newly listed this month. Use a site that lists new ones by date. An AI can recognise a familiar site even with the name covered.
2. Take the same four screenshots of all six: the first screen and one further down, on a laptop and on a phone.
3. Cover every name and logo, the same way on all six.
4. Put each site's four on one sheet: laptop on the left, phone on the right.
5. Draw a letter for each site out of a hat, A to F, and name the sheets with them. Keep the list of which is which out of the chat.

A coding agent can do all five steps. It just can't be the judge afterwards.

## 2. Paste this into a new chat, with the six sheets

```text
You are the blind judge for my
site.

The bar is a blind test. In
each round, a lineup of 6 sites
(one newcomer and five
best-in-class references) is
shuffled, labelled and
name-blurred, and you try to
pick the newcomer. The work is
done when the judge can't pick
it, or picks it with low
confidence and no concrete
tells, two rounds in a row.
Your value is that you're
blind: you've never seen any
earlier round, so judge only
what's in front of you.

1. Look at every sheet. Each
   one is a site: laptop
   screens on the left, phone
   screens on the right. Judge
   craft as a harsh senior
   designer would: typography,
   spacing, rhythm,
   consistency, polish,
   originality, coherence,
   anything that looks
   templated, unfinished or
   made by a newcomer.
2. Write your verdict: which
   label you think is the
   newcomer; how sure you are
   overall and on craft alone
   (0-100%); your ranking of
   all six; and every concrete
   tell, each tied to the label
   and the exact spot that
   gives it away. Be specific
   and harsh: a vague verdict
   is useless to me.
3. Flag any site you recognise.

Rules:
- Don't search the web for the
  sites: knowing would break
  the test.
- Never guess from file names,
  dates, sizes or metadata:
  judge the design only.
```

That's the wording my own judge gets. I took out our names, folders and tools, wrote "site" where it says "portfolio", and added the line about sheets. Mine also gets short films, so it judges motion too.

## 3. Read the verdict

**A pass** is two rounds in a row where it picks somebody else's site, or picks yours without being sure and can't point at anything. A blind guess lands on yours one time in six.

**A fail** is the useful one, because every tell comes with the exact spot. Fix them, take your screenshots again, draw new letters and start a new chat. The old chat remembers.

"Overall" counts every clue, your words too. "On craft alone" is the design. If it recognises any of the others, the round doesn't count: swap those sites and go again.

## What happened when I tried it on another site

It's a page of mine that sells a small Mac app. Every round was a new chat, and I changed nothing on the page between them. Round 4 was Codex, the rest Claude.

| No. | Picked | Overall | Craft |
|---|---|---|---|
| 1 | mine | 88% | 35% |
| 2 | mine | 42% | 36% |
| 3 | other | 34% | 38% |
| 4 | other | 56% | 49% |
| 5 | other | 50% | 40% |

In round 1 the other five were well-known apps. It named four of them for certain and thought it knew the fifth, so mine was the one left over. That's why step 1 says "newly listed". Rounds 2 to 5 used five newly listed apps, and it knew none of them. (Rounds 1 and 2 got 24 loose screenshots. The sheets came in at round 3.)

Round 4 gave Codex the same six sheets as round 3, with the same letters. Both picked somebody else's. For round 5 I drew new letters, and Claude missed mine again. So rounds 4 and 5 are a pass by the rule, on a page I hadn't touched: the pick can change from one chat to the next. What didn't change was one complaint, in all five: on a phone, the "Buy" button and the email form are in the way.

That's how I'd use it. Run it a few times, and fix what repeats first.

## What it caught on my portfolio

- The same label on three different objects.
- Five styles of lettering on one small screen.
- Things on a café counter spaced as evenly as a grid.
- A teaspoon shaped like a stick.
- "Hire me", before it had shown anything I'd made.

None of those is on the usual list of signs. For that, there's [Charles Liu's list of 20](https://www.instagram.com/reel/DgF9OjDxYKD/).

## What this doesn't prove

- The two misses on my portfolio weren't as blind as they sound. The same judge had seen earlier versions of my page with my name on, and the other five sites weren't new to it. It starts from nothing each time, but I can't prove nothing carried over. They also came after many rounds of fixing.
- The covering wasn't perfect. In four of the five rounds the judge could still read part of a name. From round 2 on, it said it didn't know any of the sites.
- It's an AI's eye for design. It can't tell you whether anyone will want what you're selling.
