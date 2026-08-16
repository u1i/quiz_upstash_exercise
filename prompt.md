We want to build a simplified quiz web app for educational purposes. Start simple. Do not add extra features beyond what is described here. Stick to the basics.

## About the app

A live guessing game. A host sets a question and four answers. Everyone else answers on their phones. The votes tally live, then the host reveals the answer.

## Architecture (important)

There is no separate API server. The frontend talks directly to an Upstash Redis database over its HTTP REST API. Upstash Redis is the backend: it holds all the state, the current question, the four answers, which answer is correct, and the four vote counters.

## Two access tokens, used deliberately

- A **read-only token** is used by the player-facing app. It can only read data (the question, the answers, the tallies) and add a vote.
- A **read-write token** is used by the admin page. It can set and change the question and answers, and reset the counters.

Put both in a simple config at the top of the code so they are easy to swap:

```
UPSTASH_REDIS_REST_URL=
UPSTASH_REDIS_REST_TOKEN_READONLY=
UPSTASH_REDIS_REST_TOKEN_READWRITE=
```

## Data model in Redis

- `question` — the current question text
- `answers` — the four answer texts (store as JSON)
- `correct` — the index (0-3) of the correct answer
- `votes:0`, `votes:1`, `votes:2`, `votes:3` — four counters, incremented with Redis `incr` so simultaneous votes never collide

## The two screens

**Admin page.** Uses the read-write token. A form to type the question and four answers, mark which one is correct, and save (writes `question`, `answers`, `correct` to Redis, and resets the four `votes` counters to 0). Also a live view of the tallies and a Reveal button that shows the correct answer.

**Player page.** Uses the read-only token. Reads the current question and four answers from Redis and shows them as four buttons. When the player taps one, it calls Redis `incr` on that answer's counter to record the vote. A player can vote only once until they reload the page. After voting, it shows the live tally by reading the four counters. The player page can poll every couple of seconds so the tally updates as others vote.

## How Upstash REST works

Use this pattern for every call: send an HTTP request to `UPSTASH_REDIS_REST_URL` with the token as a Bearer header.

Increment a counter:

```
POST {UPSTASH_REDIS_REST_URL}/incr/votes:2
Authorization: Bearer {token}
```

Read a value:

```
GET {UPSTASH_REDIS_REST_URL}/get/question
Authorization: Bearer {token}
```

## Build instructions

Build it as plain static files: HTML, CSS, and vanilla JavaScript. No framework and no build step. Keep the styling clean and sober: a light background, a serif or plain system font, one restrained accent colour, flat buttons, no gradients.

For now, build it so it runs and previews inside AI Studio, with both the admin page and the player page reachable, so I can try the whole thing out. Put the config block at the top of the JavaScript so I can fill in the URL and the two tokens.

Build this now. We will split it into separate deployable folders in a later step.
