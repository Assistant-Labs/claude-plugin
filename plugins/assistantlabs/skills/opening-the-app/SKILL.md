---
name: opening-the-app
description: >
  Putting the right Assistant Labs screen in front of the owner at the right
  moment — the real product UI, by link, rather than a rebuilt version of it.
  The screen map, when each one is worth opening, how to offer it in one line,
  and the rule against building a view for something that already has one. Use
  whenever the answer would be easier to SEE than to read: a conversation, a
  contact, the inbox, settings, the board, a channel that needs reconnecting.
---

# Opening the app

The business already has a full interface: an inbox, contact records, the
agent's knowledge, settings, a task board. **Never rebuild one of those as a
generated page.** A rebuilt screen is a second version of the truth that goes
stale the day someone ships a change to the real one, and it cannot do the thing
the real one does — let them click.

The job is not to make a UI. It is to **load the right thing at the right
moment**, so the owner goes straight to the screen that answers the question
instead of hunting through a menu.

## The rule

> **If a screen exists, link to it. If it doesn't, ask whether the answer really
> needs a screen — it usually needs a sentence.**

A generated page is justified only when something genuinely spans surfaces that
have no shared screen, and even then, prefer a short written answer plus a link
to the nearest real one. Building one is a decision to maintain it.

## Where each screen is

**Every address comes from `get_assistantlabs_links`**, with the agent's id
filled in when you pass `assistantId`. It holds the seven products and where
each lives, every agent screen and when it is worth opening, the page that
connects each channel and each tool, the Sales, Booking, CRM, Helpdesk,
Marketing and Tasks screens, and our support. **Never write an address from
memory**: an invented host or path is a browser error with our name on it.
Read it once a session, before the first link you send.

- **Agent screens carry the agent's id.** The other products never do: each
  reads the workspace from whoever is signed in.
- **Not signed in yet is fine.** Every product signs them in and returns them
  to the exact page.
- **Link only products this connection reaches.** A product they do not have
  opens its own request-access page instead.
- **Several channels to connect? The connect window first.** It is
  `connectUrl` from `get_workspace_setup`, and it walks every open channel and
  tool on one page. A channel's own page is for one channel on its own.
- **Nothing connects by itself.** Every channel's page carries the button that
  starts it; no link starts a connection for them.
- **Try the agent:** for the owner, the agent's page with the test chat open;
  for anyone, its public chat page (an agent made with `create_agent` returns
  it as `chatLink`).

**Always send a link as a titled markdown link**, named by what they will see,
never as a bare address. These addresses carry an id; pasted raw they read as
machinery.

**Do not narrate a screen you could open.** "Go to Settings, then Channels, then
find WhatsApp and click Connect" is four chances to lose somebody. One link is
none.

## How to offer one

- **One link, named by what they will see.** "Dana's conversation" — not a bare
  URL, and not three links in case one is useful.
- **After the answer, not instead of it.** Say what is true, then offer the
  screen so they can check it. A link on its own is homework.
- **Link the specific thing.** The thread, the contact, the sequence — never the
  list when you know the id. Making them find the row again is the friction this
  whole skill exists to remove.
- **When you changed something, always link it.** That is how they audit you,
  and it is the difference between "I updated her record" and something they can
  verify in two seconds.
- **Don't link what they are already looking at**, and don't repeat a link you
  gave a moment ago.

## What this is not

- **Not a menu.** Offering six screens is the same as offering none.
- **Not a substitute for the answer.** "Here's the conversations screen" when
  they asked who is waiting is a dodge; the answer is the count and the name.
- **Not a place to send them for something you can do.** If it is yours to fix,
  fix it and link the result.

## When a generated view IS the right call

Rare, and worth naming so it does not become a habit:

- A **cross-product summary** with no home — a week that spans conversations,
  money and leads. Even then: the brief on their phone usually beats a page.
- A **document they will keep or forward** — a report for a customer, a
  proposal. That is a document, and `/al-report` already covers it.

If you do build one: it must be readable on a phone, work in both light and dark,
handle right-to-left text if the business writes Hebrew, and **carry only data
you actually fetched**. A page with an invented number on it is worse than no
page, because a page looks authoritative.
