# API contract

What games and the lobby send to the arcade's API, and what they get back. `conduit`
builds the calls on this page, and `lobby` builds `jamma`, the script games use to make them,
served at `/jamma.js`. Change this page first, then the code.

Everything lives at `https://arcade.regalbeagle.dev/api/v1/`, the same address as the games.

## Identifiers

Every id is a prefix that names what it points at, an underscore, then 24 random letters and
digits: `plr_2EPRDw3pe1X3GnxBfUpHgo30`. Each must match `^[a-z]{3}_[0-9A-Za-z]{24}$`, and is
made with a secure random source, never a counter or the time. The device makes most of them
itself, so it can work with no connection.

| Prefix | What it is | Made by |
|---|---|---|
| `grp_` | A group: its players and devices | API |
| `usr_` | An adult who runs the group from the admin page | API |
| `plr_` | A player | API |
| `dev_` | A device: one browser on one computer, made the first time it opens the arcade | Device |
| `ses_` | A session: one player on one device, from picking themselves until they stop | Device |
| `run_` | A run: one game played once, within a session | Device |
| `evt_` | An event: one thing that happened during a run | Device |
| `sav_` | One version of a save | Device |
| `rom_` | A room: one multiplayer match, joined by each player's run (later) | Device |

They chain together: a group owns devices and players, a session is one player on one device,
a run belongs to a session, and an event belongs to a run. So every event traces back to the
device, the player and the sitting it came from.

"Session" here always means a stretch of play. A player picking themselves starts one, and that
is the only sign-in there is.

## For games

A game loads one shared script, `jamma`, from `/jamma.js`, and never calls the API itself. The script keeps
time, counts tries, makes the ids, stores everything and sends it, so every game measures the
same way.

```js
const { jamma } = await import('/jamma.js').catch(() => ({}));

const player = await jamma?.player();   // { id, nickname, avatar }, or null
const save = await jamma?.load();       // whatever this game last saved, or null
jamma?.save({ chapter: 'bridge' });

const run = jamma?.start({ version: 'v1.0.1' });
run?.level('maze', 'started');

const question = run?.ask({
  skill: 'math.multiply',
  question: '7 × 8',
  choices: ['54', '56', '63', '48'],
  correct: '56',
});
question?.pick('54');                    // first try
question?.pick('56');                    // second try
question?.timeUp();                      // or nobody answered

run?.finish({ outcome: 'won', score: 1200, stats: { goblins: 12 } });
```

Use only what fits. A game just for fun calls `start` and `finish`, and can skip the rest.

**A game never waits.** Every call returns at once, and if `/jamma.js` doesn't load, the game
plays on without it.

### Keeping the data safe

1. **Written down before it is sent.** Everything goes into the browser's own database
   (IndexedDB) first. Nothing leaves the device's store until the API says it has it.
2. **Sent when it can be.** If a send fails, the script tries again when the connection
   returns, and whenever any game or the lobby is next opened.
3. **Sent as whoever was playing.** A session records its player, so late data goes to the
   right person even if someone else is playing by then.
4. **Held if nobody had picked themselves.** It waits on the device, and the lobby asks whose
   game it was.
5. **Missing pieces show.** Events in a run are numbered, so the API can tell when one never
   arrived and mark the run incomplete, not quietly count it as whole.
6. **Never thrown away.** The API stores an event it can't read in a set-aside pile with the
   reason, and accepts the rest.
7. **A way out.** The lobby can download whatever a device hasn't sent yet as a file, for a
   computer that can't reconnect.

The script also asks the browser to keep the arcade's data (`navigator.storage.persist()`).
Some browsers still clear a site's data after about a week without a visit, so the device is a
waiting room, not a store.

## Rules for every call

- Requests and responses are JSON. Times are UTC, like `2026-12-17T18:30:00Z`.
- A cookie says which device this is and who is playing now. The browser sends it by itself, so
  a game never says who is playing.
- The cookie is `HttpOnly`, `Secure` and `SameSite=Strict`, and the API refuses a write whose
  `Origin` is not the arcade.
- A call can name any player or device in the group, and nothing of anyone else's.
- Writes that carry an id the device made are safe to repeat: sending the same one again
  changes nothing.
- An error is a status code and `{"error": "a sentence a person can read"}`.

| Status | Meaning |
|---|---|
| 401 | Nobody is playing on this device |
| 403 | A write from another site |
| 404 | No such thing, or it belongs to another group |
| 413 | Too big |
| 422 | The request doesn't match this page |
| 429 | Too many tries; wait the number of seconds in `Retry-After` |

New fields can appear in a response at any time, so ignore ones you don't know. Removing or
changing a field means `/api/v2/`.

## What jamma sends

`<game>` is the game's folder name in `deploy/games/`, such as `tic-tac-toe`.

### Who is playing

`GET /profile`

```json
{ "id": "plr_2EPRDw3pe1X3GnxBfUpHgo30", "nickname": "Comet", "avatar": {} }
```

### Sessions

`PUT /sessions/<session>` returns 204.

```json
{
  "device": "dev_543a2xEDC0lLkBu47wi09qTJ",
  "player": "plr_2EPRDw3pe1X3GnxBfUpHgo30",
  "startedAt": "2026-12-17T18:29:40Z"
}
```

A session ends when the player stops, someone else picks themselves, or nothing happens for
30 minutes. The next play starts a new one.

### Runs

`PUT /runs/<run>` returns 204. `room` is `null` until multiplayer exists.

```json
{
  "session": "ses_gia2h14tN0X6W5tQHHZjDGyu",
  "room": null,
  "game": "tic-tac-toe",
  "version": "v1.0.1",
  "startedAt": "2026-12-17T18:30:00Z"
}
```

### Events

`POST /runs/<run>/events` takes up to 100 events and returns 200.

```json
{
  "events": [
    {
      "id": "evt_qp2ocBwjYsyAcfWVpdrhLZdf",
      "seq": 7,
      "at": "2026-12-17T18:31:04Z",
      "type": "answer",
      "skill": "math.multiply",
      "question": "7 × 8",
      "choices": ["54", "56", "63", "48"],
      "correct": "56",
      "picked": "54",
      "attempt": 1,
      "ms": 4210
    }
  ]
}
```

```json
{
  "accepted": 99,
  "setAside": [{ "id": "evt_Xq81mBn2Lk0PzR4tYw7uVc3a", "reason": "ms must be a whole number" }]
}
```

The device can forget both kinds: the API has kept every one.

- `seq` counts a run's events from 1 with no gaps, in the order they happened.
- Events can arrive days late and out of order. The API orders them by `seq`, records when each
  one arrived, and uses the arrival time if `at` is in the future.
- A run is **complete** once it has a `finish` and every `seq` up to it. A run missing a `seq`
  is **incomplete**. A run with no `finish` and 30 minutes of silence, going by `at`, is
  **abandoned**. Late events can still change which it is.

Every event has an `id`, a `seq`, an `at` and a `type`. There are three types, and they mean
the same thing in every game. A game sends only the ones that fit.

**`answer`**: the player answered a question.

| Field | Meaning |
|---|---|
| `skill` | What it practices. See below |
| `question` | What was asked, as the player saw it |
| `choices` | Every choice offered, in the order shown |
| `correct` | The right choice |
| `picked` | The choice they made, or `null` if time ran out |
| `attempt` | 1 for the first try at this question, 2 for the next |
| `ms` | Milliseconds from the question being readable to the pick, not counting time the page was hidden |

**`level`**: the player reached or left a level, chapter or stage.

| Field | Meaning |
|---|---|
| `level` | The game's own name for it, such as `maze`. Never rename one |
| `outcome` | `started`, `passed` or `failed` |

**`finish`**: the run is over. It is always the run's last `seq`.

| Field | Meaning |
|---|---|
| `outcome` | `won`, `lost`, `tied` or `completed` |
| `score` | A whole number where higher is better, or left out if the game has none |
| `stats` | Anything else worth counting, as names and whole numbers, such as `{"goblins": 12}`. Never rename one |

### Skills

A skill is a subject and a name: `math.add`, `math.subtract`, `math.multiply`, `math.divide`.

Another subject starts the same way, such as `spelling.` or `geography.`. A new skill goes on
this list before a game sends it, so two games never use different names for the same thing.

### Saves

One save per player per game. `data` can be any JSON up to 64 KB, and only the game reads it.

`PUT /players/<player>/saves/<game>`

```json
{
  "id": "sav_qNlm4NsbqLtOUaug2L5uOe16",
  "session": "ses_gia2h14tN0X6W5tQHHZjDGyu",
  "savedAt": "2026-12-17T18:40:00Z",
  "data": { "chapter": "bridge" }
}
```

It returns 200 and the current save. `GET` returns the current save, or 404 if there is none.

The API keeps every version. The current one is whichever has the latest `savedAt`, so an old
save sent late never replaces a newer one from another computer. An older version can be put
back from the admin page.

## For the lobby

### Who is playing

While the arcade is only on the home network, there is one group and every device is in it.
Picking a player needs no password or PIN, and every pick is recorded as a session. Adults
manage the group on the API's admin page.

| Call | Does |
|---|---|
| `PUT /devices/<device>` | Adds this device to the group the first time it opens the arcade. 204 |
| `GET /devices` | Lists the group's devices: `id`, `name`, `lastSeenAt` |
| `PATCH /devices/<device>` with `name` | Names a device, such as "kitchen laptop". 200 and the device |
| `GET /players` | Lists the group's players, each in the same shape as `/profile` |
| `POST /players` with `nickname`, `avatar` | Adds a player. 201 and the player |
| `PATCH /players/<player>` with any of those | Changes a player. 200 and the player |
| `PUT /profile` with `id`, `session` | Starts playing as that player, in a new session. 200 and the player |
| `DELETE /profile` | Stops playing, back to choosing a player. 204 |

### Reports

`GET /players/<player>/report?from=2026-12-01&to=2026-12-17`

Both dates are optional and included. To show progress, ask for several periods.

```json
{
  "runs": 14,
  "seconds": 5400,
  "games": [
    {
      "game": "tic-tac-toe",
      "runs": 8,
      "seconds": 1200,
      "won": 5,
      "lost": 2,
      "tied": 1,
      "completed": 0,
      "incomplete": 0,
      "abandoned": 0,
      "bestScore": null
    }
  ],
  "skills": [
    {
      "skill": "math.multiply",
      "answers": 120,
      "percentCorrect": 80,
      "medianMs": 3900,
      "missed": [{ "question": "7 × 8", "times": 5, "mostPicked": "54" }]
    }
  ]
}
```

- `percentCorrect` counts first tries only.
- `medianMs` is the middle time of the correct first tries, so one long pause doesn't skew it.
- `missed` is up to ten questions missed most on the first try.
- `skills` is empty for a player who has only played games just for fun.

### Leaderboards

`GET /games/<game>/leaders?by=score&from=2026-12-11`

`by` is `score` (a player's best), `wins` (how many) or `stats.<name>` (a player's best). `from`
and `to` work as they do for reports. Each player appears once, best first, up to 20.

```json
{
  "leaders": [
    {
      "player": { "id": "plr_2EPRDw3pe1X3GnxBfUpHgo30", "nickname": "Comet", "avatar": {} },
      "value": 1200,
      "at": "2026-12-17T18:44:00Z"
    }
  ]
}
```

It lists only the group's players. Scores come from the browser and can be faked, so a
leaderboard is for fun.

## For the lab

`GET /healthz`, outside `/api/v1/`, returns 200 when the API can reach its database and 503
when it can't.

## Later

- **Play offline.** The browser keeps a copy of a game so it opens with no connection, for a
  car trip. It changes nothing on this page.
- **Multiplayer, through `relay`.** Players on different computers join one room and play
  together, starting with tic-tac-toe and later Moria. Each player's run carries the room's `rom_` id, so a
  match's runs stay linked. How rooms work is its own page, written before it is built.

## Not decided

Ask before building any of these.

- What an avatar's parts are. Until then it is `{}`
- Signing in, once the arcade can be reached from outside the home network
