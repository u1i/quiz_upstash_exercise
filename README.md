# Live Guessing Game: Guided Exercise

A small quiz web app we build together. A host sets a question and four answers. Everyone else answers on their phones. The votes tally live, then the host reveals the answer.

The point of this exercise is not the game. It is to see, with your own eyes, where the state lives. Every question, every answer, every vote is stored in one place, and you will be able to open that place in a browser and watch the numbers change as people play.

## What we are building

Two web pages and one database. The two pages read and write directly to the Upstash Redis data store over its web API. Upstash Redis is the backend: it holds every question, answer, and vote.

Each page carries a token and calls Upstash directly over HTTP. In the previous weeks we ran our own API server that sat in front of the database and did this talking for us. This week the pages do it themselves, which keeps things simple and makes the state easy to watch. At the end we come back to what that API server was doing for us.

![architecture](quiz-architecture.png)

## Two tokens, on purpose

The database hands out two keys:

- A **read-only token** for the player page. Players can read the question and add a vote, nothing else.
- A **read-write token** for the admin page. The host can set and change everything.

This is a small taste of a real idea: not everyone who touches your data should be allowed to do everything to it.

## Step 1: Create your Upstash database

1. Sign up at **upstash.com** (free tier, no credit card).
2. Create a **Redis** database. It will ask for a cloud (AWS or GCP) and a region. Any is fine; closer to Singapore is marginally faster.
3. Open the database and scroll to the **REST API** section. You need three values from here:
   - the **REST URL** (the `https://...upstash.io` address)
   - the token labelled **Token**, which is your read-write token
   - the token labelled **Readonly Token**, which is your read-only token

The Upstash page does not spell out "read-write"; the one just called **Token** is the read-write one, and **Readonly Token** is the read-only one. The tokens are hidden by default: hover over each one and click **copy** to get it onto your clipboard, one at a time. Paste each somewhere safe as you go, because you copy them separately.

You now have three things: the REST URL, the read-write token (**Token**), and the read-only token (**Readonly Token**).

## Step 2: Build the app in Google AI Studio

We don't hand-write this one. We describe it and have AI build it.

1. Open **Google AI Studio**.
2. If you're offered a choice of model, pick **Gemini 3 Flash preview**. Model names change fast, so if that exact one is gone, choose the newest fast Gemini preview available. The fast models are plenty for this.
3. Paste in the contents of **`prompt.md`** (provided alongside this guide). That prompt describes the whole app: the two pages, the two tokens, the data model, and how to talk to Upstash.
4. Let it build. You will get a working app with an admin page and a player page, running inside AI Studio.

**Every build comes out a little different.** AI Studio writes the code fresh each time, so your version will not match anyone else's exactly. That is fine. Your job in this step is simply to get *your* version working inside AI Studio. If you are not sure where to paste your Upstash URL and tokens, or something does not run, **ask the AI Studio chat directly**: "where do I put my Upstash credentials?", "it's not loading the question, can you help?". Treat the chat as your build partner.

**Iterate on the look and feel.** The first result is a starting point, not the finish. Keep prompting: adjust the colours, the spacing, the wording, the layout, until you actually like how it looks. This is part of the exercise. You are directing the build, not accepting the first draft.

AI Studio may also offer you a set of ready-made designs to choose from (named things like "Geometric Balance" or "Clean Minimalism"), with a **Select this design** button. This changes often and may not appear at all, so if you see it, try a few out and pick one you like. If you don't, no matter, keep shaping it by prompting.

When you put your Upstash values in and the game works inside AI Studio, this step is done. Some of you may be perfectly happy stopping here, with a working app you built and understand. That is a real result. The next steps take it further, splitting it up and putting the player page on the public internet.

## Step 3: Set a question as the host

Open the **admin page**. Type a question and four answers, mark the correct one, and save.

What just happened: the admin page wrote several values into Redis. It set `question`, it set `answers`, it set `correct`, and it reset the four counters `votes:0` to `votes:3` back to zero.

## Step 4: See it in the database yourself

This is the part worth slowing down for.

1. Go back to your Upstash dashboard and open the **Data Browser** (the web-based view of your database).
2. You will see your keys sitting there: `question`, `answers`, `correct`, and the four `votes:` counters, all at 0.

You are looking at the exact state your admin page just wrote. Nothing is hidden. The database is just a set of keys and values, and you can read them straight off the screen.

## Step 5: Play, and watch the numbers move

1. Open the **player page** on your phone (and get a few other people to open it too).
2. Everyone taps an answer. Each tap runs `incr` on that answer's counter.
3. Now refresh the Upstash Data Browser. Watch `votes:0`, `votes:1`, `votes:2`, `votes:3` climb as people vote.

That is the whole lesson in one screen. The taps happen on phones, the counts change in the database, and you can watch both at once. `incr` is what makes it safe: even if ten people tap at the exact same moment, no two votes ever land on the same number, the same way a queue-number machine never hands two customers the same ticket.

## Step 6: Reveal

On the admin page, hit **Reveal**. It reads `correct` from Redis and shows which answer was right, next to the final tally.

## Step 7: Split it into two deployable folders

So far both pages live together inside AI Studio. Before we put the player page online, we split the app into two clean folders, because the player page must never carry the admin's read-write token.

1. In the same AI Studio chat, paste in the contents of **`prompt2.md`** (provided alongside this guide).
2. It will produce two folders: **`dist-player/`** (player page, read-only token) and **`dist-admin/`** (admin page, read-write token).

Keep `dist-admin/` for yourself, you run it locally as the host. Only `dist-player/` goes public, in the next step.

## Step 8 (optional): Put the player page on the internet

So far the player page runs from AI Studio. Let's give it a real public web address that anyone can open, using a free static host, **static.app**.

Only the **player page** goes public. The admin page stays with you.

1. From Step 7 you have **`dist-player/`**. That is the only folder we put online.
2. Make a **zip of the files inside `dist-player/`**, not the folder itself. Open the folder, select the files (the `index.html` and its CSS and JS), and zip those. The zip must have the files at the top level, not tucked inside a `dist-player` folder. This trips people up: zip the contents, not the directory.
3. Go to **static.app** and drag your zip onto the page.
4. Confirm your email when it asks.
5. You get a public URL like `https://excitable-panda.staticdomains.app/`.

Open that link on any phone. Your player page is now live on the internet, talking to your Upstash database. Send the link to the room and everyone can play.

## What we skipped, and why it matters

Look at the player page's source in your browser. You can see the read-only token sitting right there in the code. Anyone can. That is the catch of cutting out the API server: the token has to travel to the browser, and the browser hides nothing.

For a classroom game that is completely fine. For a real app it is not, and this is exactly why API servers exist. An API server keeps the token on itself, where nobody can read it, and the browser only ever talks to that server, never straight to the database. We left that middle layer out to keep today simple, but now you can see the precise thing it was protecting.

This is also why we kept the two pages in two separate folders, and only ever put the player page online. The admin page carries the read-write token, and that one must never end up on a public site.

## Recap

- All state lived in one place: Redis.
- Two pages talked to it directly, with two different tokens for two different levels of access.
- `incr` counted votes safely under simultaneous use.
- You watched the state change in the database as the game was played.
- You put the player page on the public internet with a drag and a drop.
- And you saw why, the moment this needs to be real, an API server goes back in between.
