# API contract

What games and the lobby send to the arcade's API, and what they get back. `conduit`
builds the calls on this page, and `lobby` builds `jamma`, the script games use to make them,
served at `/jamma.js`. Change this page first, then the code.

Everything lives at `https://arcade.regalbeagle.dev/api/v1/`, the same address as the games.
conduit also describes itself, from its own code, at `/api/v1/openapi.json`, with a page for
reading it at `/api/v1/docs`. Where the two differ, this page says what should happen.

## Identifiers

Every id is a prefix that names what it points at, an underscore, then 24 random letters and
digits: `plr_2EPRDw3pe1X3GnxBfUpHgo30`. Each must match `^[a-z]{3}_[0-9A-Za-z]{24}$`, and is
made with a secure random source, never a counter or the time. The device makes most of them
itself, so it can work with no connection.

| Prefix | What it is | Made by |
|---|---|---|
| `grp_` | A group: its players and devices | API |
| `usr_` | Someone who signs in to the admin page | API |
| `plr_` | A player | API |
| `dev_` | A device: one browser on one computer, made the first time it opens the arcade | Device |
| `ses_` | A session: one player on one device, from picking themselves until they stop | Device |
| `run_` | A run: one game played once, within a session | Device |
| `evt_` | An event: one thing that happened during a run | Device |
| `sav_` | One version of a save | Device |
| `gft_` | A gift: an item a grown-up gave a player on the admin page | API |
| `pur_` | A purchase: an item a player bought with points | API |
| `set_` | A setting: one value a grown-up changed | API |
| `wpn_` | A wrong PIN: one try at a grown-up's PIN that wasn't one | API |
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

// The main menu: who is playing?
const players = await jamma?.players(); // [{ id, nickname, avatar, timeZone, points }, ...]
const face = jamma?.avatar(players[0]); // an element that draws them, for the menu
await jamma?.pick(players[0].id);       // plays as them, in a new session
jamma?.onIdle(showMainMenu);            // called after 30 minutes with no input
jamma?.stop();                          // the game's Stop button

const player = await jamma?.player();   // { id, nickname, avatar, timeZone, points }, or null
const save = await jamma?.load();       // this player's save in this game, or null
jamma?.save({ chapter: 'bridge' });
const settings = await jamma?.settings(); // { 'speed.divide': 'fast' }, as a grown-up set them
const math = await jamma?.math();         // the math facts whoever is playing practices

const run = jamma?.start({ version: 'v1.0.1' });
run?.level('maze', 'started');

const question = run?.ask({
  skill: 'math.multiply',
  question: '7 × 8',
  choices: ['54', '56', '63', '48'],
  correct: '56',
  seconds: 9,                            // how long they have, if the game gives a time
});
question?.pick('54');                    // first try
question?.pick('56');                    // second try
question?.timeUp();                      // or nobody answered

run?.award('head.party-hat');            // they won an item for their avatar
run?.points(10, 'Found a secret door');  // a bonus, beside what jamma pays itself
run?.finish({ outcome: 'won', score: 1200, stats: { goblins: 12 } });
```

Use only what fits. A game just for fun calls `start` and `finish`, and can skip the rest.

**A game never waits.** Every call returns at once, and if `/jamma.js` doesn't load, the game
plays on without it.

### The main menu

Every game opens on "who is playing". The menu lists `jamma.players()`, and picking one calls
`jamma.pick(player)`, which starts a new session for that player. The menu then offers "start
new", and "continue" when `jamma.load()` returns a save. "Start new" needs no call: the game
begins fresh, and its next `save` becomes the current one.

The menu draws each player with `jamma.avatar`, and links to `/players`, the lobby's page for
adding one, for a kid who isn't on it yet.

Every screen of a game, the menu included, shows "Back to the arcade", a link to `/`.

The session ends, and the game shows its menu again, in two ways:

- **Stop.** The game's own Stop button calls `jamma.stop()`.
- **Going idle.** After 30 minutes with no key press, click or tap, `jamma` ends the session
  itself and calls the function the game gave `jamma.onIdle`.

`jamma.players()` answers from the device's copy when there is no connection, so a kid can
still pick themselves offline. Without `jamma`, a game skips the menu and plays as nobody.

### Light and dark

The arcade is light, however the device is set, and a switch on the lobby's shelf makes it
dark for that device, or light again. `jamma` carries the look into every game: it sets
`data-look` to `light` or `dark` on the page's root element, on every page.

A game's style sheet has both looks, in three steps. The middle one is for the game opened by
itself, with no `jamma` to say, where it follows the device:

```css
:root { /* light */ }
@media (prefers-color-scheme: dark) {
  :root:not([data-look="light"]) { /* dark */ }
}
:root[data-look="dark"] { /* dark */ }
```

A game's own picture, such as a night sky, stays as the game drew it. The look is for the page
around it: the menu, the buttons and the words.

### Drawing a player

A game never reads `avatar` itself. It asks `jamma` for the picture, so every game and the
lobby show the same character, and the art can be redrawn without changing a game.

- `jamma.avatar(player)` gives an element that draws the player. It returns at once, and the
  picture appears in it when the art has loaded. The game puts it on the page and sizes it. An
  item that moves, such as a sword that glows, moves here.
- `await jamma.avatarUrl(player)` gives the same picture as an image's address, for a game
  that draws on a canvas or runs in an engine. It is a still picture.

`player` is anyone from `jamma.players()` or `jamma.player()`. A player whose avatar is `{}`
is drawn as the plain character, and an item the script doesn't know is left off, not an
error.

A player has a height and a width of their own, described under "Avatars", and both calls
draw them. A picture always fits: a player too tall for it is drawn smaller, all of them, to
fit inside.

### A player that moves

`jamma.avatar` is a picture of a player standing still. `jamma.figure(player)` is the same
player with a body that moves: it walks, jumps, swings and throws, in whatever it is wearing.
A game still never reads `avatar`, and never draws a limb.

```js
const figure = jamma.figure(player);
stage.append(figure.element);
figure.play('walk');
await figure.play('jump');
figure.play('idle');
```

| Call | Does |
|---|---|
| `figure.element` | The element to put on the page. The game places it and sizes it |
| `figure.play(move, how)` | Starts a move by name, easing into it from whatever the figure was doing. It answers when the move ends, or when another takes its place |
| `figure.pose(pose, how)` | Holds a pose: a move's name, for where that move comes to rest, or the angles themselves |
| `figure.at(point)` | Where a point of the body is now, as `{ x, y, turn }` on the figure's own canvas: `hand-throwing` and `hand-glove`, whichever side each is on, `hand-left` and `hand-right` for the sides of the picture, `foot-left`, `foot-right`, `head` or `chest` |
| `figure.hold(thing)` | Puts something in a hand, in place of what the player holds: one of `jamma.things`, `bat` or `ball`, or something of the game's own. `null` gives the player's back |
| `figure.glove(on)` | Puts a fielder's glove on the hand that doesn't throw: `true` for a plain leather one, a color, or `{ web, color }`, where `web` is one of `jamma.gloves`: `web`, `h-web` or `cross`. `false` takes it off |
| `figure.wear(outfit)` | Dresses the figure for this game only, over what the player wears: a team's shirt and cap. `null` takes it off. The player's own avatar is not changed. A top can come with a `number` of its own, from 0 to 99, which it shows in place of the player's |
| `figure.facing(way)` | Which way it faces: `front`, at whoever is looking; `away`, its back to them, for a batter seen from behind; or `left` or `right`, side on, in profile |
| `figure.mood(mood)` | How it feels, which shows on its face: `glad`, `sad`, `ouch`, `set` or `wow`. `null` gives the player's own face back |
| `figure.stop()` | Stops it where it is, for good |

- `how` is optional: `loop` to keep a move going or to play it once, `speed` as a share of
  its usual speed, `over` for how many milliseconds the ease into it takes, and `next` for the
  move to go on to when this one ends. A walk loops and a jump plays once, unless `how` says
  otherwise.
- The moves every figure knows are `jamma.moves`: among them `idle`, `walk`, `run`, `jump`,
  `cheer`, `wave`, `flinch`, `slump` and `sit`, and for a ball game `ready`, `bat`, `swing`,
  `bunt`, `wind-up`, `pitch`, `throw`, `catch`, `catch-high`, `scoop`, `reach` and `slide`,
  and for the dugout `clap`, `fist-pump`, `high-five` and `dance`, which goes on until a
  game asks for something else. A catch is with the glove hand, whether or not
  it has a glove on: `catch` for a throw, `catch-high` for a ball in the air, `scoop` for
  one on the ground, and `reach` for a throw taken at a base at full stretch, with a long
  step toward it and the other foot left behind on the base. Each ends with both hands at
  the chest, ready to throw. A `dive` is laid right out for a ball out of reach: it leaves
  the ground, comes down most of its own length to one side of where it stood, which is
  outside its element, and stays down. `get-up` is back on the feet after a dive or a
  `slide`: on to hands and knees over where it stood, whatever it was lying in, and then up.
- `how.to` is `left` or `right`, for the side of the picture the ball is to, in a `scoop`,
  a `dive` or a `reach`. To the glove's own side it is an open reach, and to the other a
  backhand, or for a `reach` a turn to face the throw. Without it a scoop is straight down
  in front, and a dive and a reach are to the glove's side. A `high-five` takes it too, for
  the side of the picture the other player is on, and without it is to the right. A pitch starts where the wind-up ends, so
  a game can wait there. `how.slot` is how a ball is thrown: `over`, `three-quarter` or
  `sidearm`.
- `how.when` names what to do at a moment of the move: `{ release() { … } }`. A pitch and
  a throw have `release`, when the ball leaves the hand. A swing has `contact`. A catch has
  `caught`. A walk and a run have `step`, each time a foot comes down. A jump has `off` and
  `land`, a slide `down`, a clap and a high five `clap`. A moment comes by the clock, so it is at the same
  time on a device that reduces motion. With `figure.at`, it is how a game knows when and
  where its own ball starts.
- `how.stance` is how a batter stands while they wait, one of `jamma.stances`: `classic`,
  `squat`, `upright`, `open`, `high-hands`, `low-hands`, `lean-back` or `waggle`. A swing
  and a bunt start from it. Most are side on to the pitcher, so a batter seen from behind
  the plate is seen from the side. `open` is turned to face the pitcher, and from behind
  shows its back.
- `how.windup` is what a pitcher does before they throw, one of `jamma.windups`: `classic`,
  `stretch`, `high-kick`, `twist` or `quick`. Any of them goes with any `slot`.
- A stance, a wind-up, a slot and a hand are the figure's own. Each stays as it was last said,
  so a game says them once for a player and then only asks for moves.
- A move can have a feeling, which shows on the figure's face for as long as it lasts: a
  cheer is glad, a flinch hurts, a slump is sad. Then the face `figure.mood` set comes back,
  or the player's own. `jamma.moods` lists them.
- A glove, like a stance, is a player's own: its web and its color are for a game to keep
  for each player and put on their figure.
- Facing `left` or `right`, a figure does every move turned that way, and a walk or a run
  goes sideways: the legs swing past each other. So a game that moves a figure across the
  screen turns it the way it is going. A `throw` goes that way too: the arm goes back
  behind the body, the glove points where the ball is to go, and the figure steps into it.
  It is the hand that throws whichever way the figure faces, so for a right-hander it is
  the nearer arm facing the right of the picture and the further one facing the left. A
  game that wants a ball thrown across the screen turns its figure and asks for a `throw`.
- A move can turn the body by itself, whichever way the figure faces: a pitcher winds up
  side on and unwinds as they throw, and a batter stands half turned and swings through.
- Seen from behind, a figure has no face, shows the back of its hair, hat and shirt, and
  what its hands do in front of its chest is hidden by its body. Left and right don't
  change: the bat is on the same side of the picture either way.
- `how.hand` is `left` or `right`: the player's own hand, the one they bat and throw with.
  A right-hander who faces you has the ball on the left of the picture and the glove on the
  right, as a person standing in front of you would, and seen from behind it is the other
  way round. It stays the figure's hand until a game says otherwise. What a player holds of
  their own stays in the hand their picture shows it in.
- What a game gives `figure.hold` is an SVG element, or the text of one, drawn upright with
  the grip at `0,0`. In a move that uses both hands, the other hand takes hold of it too.
- A move the script doesn't know leaves the figure as it is, and is not an error. So a game
  written for a newer arcade still plays on an older one.
- `outfit` and the angles of a pose are shaped like an avatar and like `figure.pose()`'s own
  answer, which is how a game learns either without the contract listing every joint.
- On a device set to reduce motion, a figure doesn't glide: a move is the one pose that
  tells what it is, held for as long as the move lasts. So a game's timing is the same there.
- A figure is the player's own size. Its canvas is the size it always is, and a player who
  is 100 tall stands as high on it as ever, so two figures drawn the same size stand
  side by side at their real heights: a grown-up over a child. A player taller than 125 has
  their head above the top of the element, by up to a tenth of its height at 140, and a hat
  goes higher. A game leaves that room and doesn't clip the element. `figure.at` answers
  where a taller or wider player's hands really are.
- A game that is finished with a figure calls `figure.stop()`, or it goes on drawing.
- `await jamma.avatarUrl(player)` stays a still picture. A game on a canvas that wants a
  moving player puts `figure.element` over its canvas.

### Awards

A game gives the player an item for their avatar with `run.award(item)`. The script records it
in the run, and shows the same "You unlocked" card over every game, so a game draws none of its
own. The game picks the moment, such as its winning screen.

- **Award, then finish.** Nothing is recorded on a run after `finish`, so an award made after
  it is lost.
- **The card shows once.** Awarding an item the player already has records it and shows
  nothing. The script goes by this device's copy of what the player has, so a computer that
  was offline can show a card twice.
- **With nobody picked**, the award waits in the held run and no card shows. Whoever the run
  is given to gets the item.
- **A game says what it awards** in its `arcade.json`, so the dressing room can show a locked
  item with where to win it. `for` is a few words a player reads.

```json
{
  "title": "Tic-Tac-Toe",
  "picture": "picture.svg",
  "awards": [{ "item": "head.party-hat", "for": "Win a game" }]
}
```

### Points

Playing earns a player points, and points buy items in their dressing room. `jamma` pays them
itself, for what every game already reports, so no game pays more than another for the same
work.

| What happened | Points | The arcade's setting |
|---|---|---|
| A right answer on the first try | 2 | `points.first-try` |
| A right answer on a later try | 1 | `points.later-try` |
| A fast right answer on the first try | 1 more for every 10 seconds left | `points.seconds-a-bonus` |
| A run finished `won` | 5 | `points.win` |
| How many wins are paid for, in a player's day in each game | 3 | `points.wins-a-day` |

Those are what playing pays until a grown-up changes them: each is one of the arcade's own
settings, described under "Grown-ups' settings". The first two and a win are whole numbers
from 0 to 100, and the wins in a day from 0 to 20. One set to 0 pays nothing, and records no
event. `jamma` uses the newest it has heard, from this device's copy when there is no
connection, and the numbers above for anything that doesn't fit.

**The bonus for speed** is the points for the right answer, plus the seconds that were left
divided by `points.seconds-a-bonus`, rounded to the nearest whole number. It is paid only when
the game said how long the player had, as `seconds` on `run.ask`, and only for a right answer
on the first try. With 9 seconds to answer and 7 left, that is 2 points and 1 more. The
setting is a whole number from 0 to 60, and 0 turns the bonus off. It is recorded as a
`points` event of its own, for "Fast answer", straight after the one for the answer.

A game adds a bonus for something of its own with `run.points(points, for)`: a whole number
from 1 to 100, and a few words a player reads.

- **Points, then finish**, as with an award. The points for a win are recorded just before the
  `finish` itself.
- **Wins a day** goes by this device's own count, and by the player's time zone. A player
  who changes computers can be paid for more.
- **With nobody picked**, the points wait in the held run, and go to whoever the run is given
  to.

### What a grown-up adjusts

A grown-up can adjust a game from inside the arcade: how fast the stars fall, or how many
questions make a round. The game says what can be adjusted, in its `arcade.json`, and reads
the values with `jamma.settings()`. It draws nothing for this: the lobby's page for grown-ups
shows every game's settings, behind a PIN, and a game links to it.

```json
{
  "title": "Catch the Answer",
  "picture": "picture.svg",
  "settings": [
    {
      "key": "speed.divide",
      "name": "Dividing: how fast the stars fall",
      "choices": ["slow", "normal", "fast"],
      "default": "normal"
    },
    { "key": "questions", "name": "Questions in a round", "min": 5, "max": 20, "default": 10 }
  ]
}
```

- **A setting is a choice, several of a set, or a whole number.** One with `choices` is one
  of those words, and a grown-up sees them as they are written. With `"several": true` beside
  the choices it is any number of them, at least one, and its `default` is a list. One with
  `min` and `max` is a whole number between them. `name` is what a grown-up reads, and
  `default` is what the game does until someone changes it.
- **A `key`** is lowercase letters and digits, in parts joined by dots or hyphens, up to 60
  characters. Never rename one: what a grown-up set under the old key is no longer read.
- **`await jamma.settings()`** gives every setting the game declares, by its key, at the
  value a grown-up chose or at its `default`: `{ "speed.divide": "fast", "questions": 10 }`.
  A "several" setting comes as a list. A value that no longer fits, such as a choice the
  game has dropped, comes back as the default.
- **A setting is for everyone, or for one player.** A grown-up can set either. The game is
  given the value for whoever is playing: their own where they have one, then everyone's,
  then the default. With nobody picked it is everyone's.
- **Ask when a round starts, not once.** A change is there the next time the game asks. Like
  `jamma.players()`, it answers from the device's copy when the API is slow or away, and
  with the defaults when the device has none.
- **A game links to the grown-ups' page** from its own settings, at
  `/grown-ups#<game>`, which opens on that game.

### Math facts

`jamma` makes the questions for math, so every game asks the same facts the same way, and a
grown-up sets in one place which facts each player practices.

```js
const math = await jamma?.math();        // asked once, as a round starts
math.skills;                             // [{ skill: 'math.add', name: 'Adding', sign: '+' }, ...]
const asked = math.ask('math.multiply'); // { skill, question: '7 × 8', choices: [...], correct: '56' }
const question = run?.ask({ ...asked, seconds: 9 });
```

- **`await jamma.math()`** gives the facts for whoever is playing: their own where a grown-up
  set them, then everyone's, then the arcade's defaults. Like `jamma.settings()`, it answers
  from the device's copy when the API is slow or away. Ask as a round starts, not once.
- **`math.skills`** lists the skills that are on for that player, in the order to offer them,
  each with the `name` and `sign` a player sees. A game offers only these, and `math.ask`
  gives `null` for any other. If a grown-up has turned every skill off, the four that ship
  on are listed, so a game always has something to ask.
- **`math.ask(skill)`** makes one question at once, with nothing to wait for: the `skill`, the
  `question` as the player sees it, the `choices` in a mixed order, and the `correct` one.
  It is the shape `run.ask` takes. A skill `jamma` doesn't know gives `null`.
- **How many choices** is the player's own setting, from 2 to 4. `math.ask(skill, { choices:
  3 })` asks for fewer, and never gets more than the player's.
- **A game can narrow a question, never widen it.** `math.ask('math.add', { upTo: 10 })` keeps
  the sum within 10, and `math.ask('math.multiply', { tables: [5, 10] })` asks only those
  tables. Both are cut down to the player's own facts first: a player set to sums up to 5 is
  asked within 5, and one who has none of those tables gets `null`. So a game can tell which
  of its own challenges a player is ready for.
- **Every question comes with the words to say**, as `say`: `3 plus 4`, `9 take away 4`,
  `7 times 8`, `12 divided by 3`, `How many?`. `math.say(asked)` speaks them aloud in the
  browser's own voice when a grown-up has turned that on for the player, and does nothing
  when they haven't. A game calls it as it shows the question.
- **A counting question** is `math.count`. Its `question` is that many dots, such as
  `● ● ● ●`, so a game that only shows text still works, and its `count` is the number, for a
  game that draws its own things to count.
- **`math.clock`** is `false` when a grown-up has turned the clock off for the player. A game
  with a timer then gives that player all the time they need, and leaves `seconds` off
  `run.ask`, so no bonus for speed is paid.
- **The wrong answers are real mistakes**: one more or one less, the next number in the times
  table, the sum where the product was asked for. So what a player picks by mistake says what
  they are mixing up.
- **A game's level never changes which facts are asked.** It changes what the game does with
  them: how fast, how many, how long. The numbers come from the player's facts.

Which facts are asked is under "Grown-ups' settings".

### What jamma decides

- **The game's name** comes from the page's address, `/play/<game>/`. On any other page,
  `jamma.start` gives a run that records nothing, and `save` and `load` do nothing.
- **A `version` left out** is sent as `unknown`, so the run still counts.
- **A question is over** once it is answered right, or its time is up. A pick after that
  isn't another try. After `finish`, nothing more is recorded on that run.
- **An answer's time** starts at `ask`, and stops while the page is hidden.
- **What a game passes is taken as it is at the call.** A game can go on changing the list
  or object it handed over.
- **With nobody picked**, a run is held on the device, with its events, until the lobby has
  asked whose game it was. A save is kept on that device only, and `load` gives it back
  there. It has no player to be sent under.
- **`jamma.load()` answers with the newer** of the API's current save and the device's own
  copy, so a save made with no connection still loads. With a copy on the device it waits
  five seconds for the API before going with the copy. With none, it waits for the API's
  answer rather than guess that there is no save.
- **`jamma.loadFor(player)` reads what this game kept for somebody else**: anyone from
  `jamma.players()`. It is for a game that puts a brother or a sister on the player's side
  as they made themselves. It answers the way `jamma.load()` does, and with `null` for
  somebody who has no save. A game can only read it: `jamma.save` is always for the player
  whose turn it is. An arcade from before this has no `loadFor`, so a game asks whether it
  is there before it calls it.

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
6. **Never thrown away.** The API keeps an event it can't take in a set-aside pile with the
   reason, and accepts the rest.
7. **A way out.** The lobby can download whatever a device hasn't sent yet as a file, for a
   computer that can't reconnect.

The script also asks the browser to keep the arcade's data (`navigator.storage.persist()`).
Some browsers still clear a site's data after about a week without a visit, so the device is a
waiting room, not a store.

## Rules for every call

- Requests and responses are JSON. Times are UTC, like `2026-12-17T18:30:00Z`.
- The API reads any ISO 8601 time, with or without a fraction of a second or a zone. One with
  no zone is UTC, and one in the future is stored as the moment it arrived.
- A cookie says which device this is and who is playing now. `PUT /devices/<device>` hands it
  out, and it lasts 30 days, renewed whenever the device joins or a player is picked. The
  browser sends it by itself, so after the pick no call has to say who is playing.
- The cookie is `HttpOnly`, `Secure` and `SameSite=Strict`, and the API refuses a write whose
  `Origin` is not the arcade, or that has no `Origin` at all.
- A call can name any player or device in the group, and nothing of anyone else's.
- Writes that carry an id the device made are safe to repeat: sending the same one again
  changes nothing, even if its time differs. Sending it again with a different player, device,
  session or game, or a save with different data, is a 422.
- Send things in order: a session, then its runs and saves, then a run's events. A run or save
  whose session the API doesn't have, or events whose run it doesn't have, are a 404 that names
  what is missing.
- A field this page doesn't list is ignored. A body that isn't JSON is a 422.
- An error is a status code and `{"error": "a sentence a person can read"}`.

| Status | Meaning |
|---|---|
| 401 | This device hasn't joined, or nobody is playing on it. The sentence says which |
| 403 | A write from another site, or with no `Origin`. Or a PIN that isn't a grown-up's |
| 404 | No such thing, or it belongs to another group |
| 413 | Too big: more than 100 events or settings, a body over 1 MB, or a save over 64 KB |
| 422 | The request doesn't match this page |
| 429 | Too many wrong PINs; wait the number of seconds in `Retry-After` |

New fields can appear in a response at any time, so ignore ones you don't know. Removing or
changing a field means `/api/v2/`.

## What jamma sends

`<game>` is the game's folder name in `deploy/games/`, such as `tic-tac-toe`: lowercase
letters, digits and hyphens, up to 63 characters. The API keeps no list of games.

### Who is playing

`GET /profile`

```json
{
  "id": "plr_2EPRDw3pe1X3GnxBfUpHgo30",
  "nickname": "Comet",
  "avatar": {
    "body": { "item": "body.round", "color": "#c98a5e" },
    "hair": { "item": "hair.curly", "color": "#4a2f1b" },
    "top": { "item": "top.tee", "color": "#d62828" },
    "head": { "item": "head.wizard-hat", "color": "#6a3fa0" },
    "hand": { "item": "hand.oak-staff" }
  },
  "timeZone": "America/Chicago",
  "points": 140
}
```

`avatar` is what the player wears, described under "Avatars" below. `points` is what they have
left to spend, described under "What a player has".

### Sessions

`PUT /sessions/<session>` returns 204.

```json
{
  "device": "dev_543a2xEDC0lLkBu47wi09qTJ",
  "player": "plr_2EPRDw3pe1X3GnxBfUpHgo30",
  "startedAt": "2026-12-17T18:29:40Z"
}
```

The API keeps a player picked on a device until they stop or someone else picks themselves.
`jamma.pick` sends `PUT /profile`, or, when it picked offline, this call once it is back online.
`jamma.stop`, and 30 minutes with no input, send `DELETE /profile`, and the next pick starts a
new session.

### Runs

`PUT /runs/<run>` returns 204. `version` is any text that isn't blank. `room` must be `null`
until multiplayer exists.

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
  "setAside": [
    { "id": "evt_Xq81mBn2Lk0PzR4tYw7uVc3a", "reason": "seq 7 already belongs to another event in this run" }
  ]
}
```

The device can forget both kinds: the API has kept every one.

- The API checks only an event's `id`, `seq`, `at` and `type`, and keeps the whole event as it
  was sent. A game can send any type and any other fields without declaring them.
- An event is set aside, with the reason, when it is missing one of those four, reuses an id
  for a different event, or takes a `seq` another event in the run already has. Its `id` in
  `setAside` is `null` if it had none. Sending the very same event again counts as accepted.
- `seq` counts a run's events from 1 with no gaps, in the order they happened.
- Events can arrive days late and out of order. The API orders them by `seq`, records when each
  one arrived, and uses the arrival time if `at` is in the future.
- A run is **complete** once it has a `finish` and every `seq` up to it. A run missing a `seq`
  is **incomplete**, however long it has been quiet, and a `finish` with a gap before it is
  incomplete, never won. A run with no `finish`, no gap and 30 minutes of silence, going by
  `at`, is **abandoned**. Late events can still change which it is.

Every event has an `id`, a `seq`, an `at` and a `type`. Four types mean the same thing in
every game, and `jamma` sends a fifth, `points`, as well. Reports and leaderboards read
`answer` and `finish`, and what a player has reads `award` and `points`. A game sends only the
ones that fit.

**`answer`**: the player answered a question.

| Field | Meaning |
|---|---|
| `skill` | What it practices. See below |
| `question` | What was asked, as the player saw it |
| `seconds` | How long the player had to answer, if the game gave a time. Left out if it didn't |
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

**`award`**: the player won an item for their avatar.

| Field | Meaning |
|---|---|
| `item` | The item's id, such as `head.party-hat`. See "Items" |

**`points`**: the player earned points.

| Field | Meaning |
|---|---|
| `points` | How many: a whole number from 1 to 100 |
| `for` | What for, in a few words a player reads, such as `Right first time` |

**`finish`**: the run is over. It is always the run's last `seq`.

| Field | Meaning |
|---|---|
| `outcome` | `won`, `lost`, `tied` or `completed` |
| `score` | A whole number where higher is better, or left out if the game has none |
| `stats` | Anything else worth counting, as names and whole numbers, such as `{"goblins": 12}`. Never rename one |

### Skills

A skill is a subject and a name: `math.count`, `math.add`, `math.subtract`, `math.multiply`,
`math.divide`.

Another subject starts the same way, such as `spelling.` or `geography.`. The API takes any
skill and keeps no list, so this list is how games agree: a new skill goes here before a game
sends it, so two games never use different names for the same thing.

### Items

An item is something an avatar wears or holds. Its id is a slot and a name: `head.wizard-hat`,
`hand.oak-staff`. The slot is the part of the character it goes on, in lowercase letters. The
name is lowercase letters, digits and hyphens. The whole id is at most 40 characters.

| Slot | Holds |
|---|---|
| `body` | The character itself. Its color is the skin |
| `hair` | A hair style |
| `face` | An expression: eyes and a mouth |
| `iris` | The eyes themselves: a shape, and a color. A face shows them wherever its eyes are open |
| `nose` | A nose, in the player's own skin |
| `beard` | A mustache or a beard. Until it is given a color of its own, it is the color of the hair |
| `top` | A shirt, a robe or a jacket |
| `bottom` | Trousers, shorts or a skirt |
| `socks` | Socks, under the shoes |
| `feet` | Shoes or boots |
| `head` | A hat, a crown or a helmet |
| `eyes` | Glasses, goggles or a mask |
| `waist` | A belt |
| `hand` | Something to hold: a sword, a staff, a wand |

The API takes any slot and any item, and keeps no list of either. This table is how everyone
agrees on slots: a new one goes here first. The lobby's list, `/avatar/items.json`, is how
everyone agrees on items: an item goes there before a game awards it. An id is never renamed
and never given to a different item, because players keep what they wear and win.

### Saves

One save per player per game. `data` can be any JSON up to 64 KB, counted as compact UTF-8, and
only the game reads it.

`PUT /players/<player>/games/<game>/saves/<save>`

```json
{
  "session": "ses_gia2h14tN0X6W5tQHHZjDGyu",
  "savedAt": "2026-12-17T18:40:00Z",
  "data": { "chapter": "bridge" }
}
```

It returns 200 and the current save, with its `id` beside these three.
`GET /players/<player>/games/<game>/saves/current` returns the current save, or 404 if there is
none.

A save has to be made in a session of the player it is for, or it is a 422. The API keeps
every version. The current one is whichever has the latest `savedAt`, and of two at the same
moment, the one that arrived last. So an old save sent late never replaces a newer one from
another computer.

## For the lobby

### Who is playing

While the arcade is only on the home network, there is one group and every device is in it.
The first device to join makes it. Picking a player needs no password or PIN, and every pick
is recorded as a session.

| Call | Does |
|---|---|
| `PUT /devices/<device>` | Adds this device to the group, or joins it again, and hands back its cookie. 204 |
| `GET /devices` | `{"devices": [...]}`, in the order added, each with `id`, `name` and `lastSeenAt` |
| `PATCH /devices/<device>` with `name` | Names a device, such as "kitchen laptop". 200 and the device |
| `GET /players` | `{"players": [...]}`, in the order added, each in the same shape as `/profile` |
| `POST /players` with `nickname`, and `avatar` and `timeZone` if wanted | Adds a player. 201 and the player |
| `PATCH /players/<player>` with any of those | Changes a player. 200 and the player |
| `GET /players/<player>/items` | What the player has won, been given or bought. See "What a player has" |
| `PUT /players/<player>/items/<item>` with `cost` | Buys an item with the player's points. 200 and the item |
| `PUT /profile` with `id`, `session` | Starts playing as that player, in a new session. 200 and the player |
| `DELETE /profile` | Stops playing, back to choosing a player. 204 |

- A device's `name` is `null` until it is named, then 1 to 40 characters. Names may repeat.
  `lastSeenAt` moves on any call that carries the device's cookie, to the second.
- A nickname is 1 to 20 characters, and no two in the group are the same, whatever the case.
- An avatar is `{}` until the player has dressed: leave it out, or send `{}`. See "Avatars".
- `timeZone` is a name such as `America/Chicago`, and is `UTC` until set. It decides when a
  player's day starts in reports and leaderboards. Every time sent or received stays UTC.
- `PUT /profile` records the session with the time the call arrived, so a later
  `PUT /sessions/<session>` with the same id changes nothing.
- **Joining again.** The cookie runs out after 30 days without a join or a pick. When a call
  answers 401 with "This device hasn't joined the arcade", join again with the same device id
  and try once more.

### Avatars

An avatar says what a player wears: one item in a slot, and a color where the player chose one.

```json
{
  "body": { "item": "body.round", "color": "#c98a5e", "tall": 90, "wide": 115, "number": 12 },
  "hair": { "item": "hair.curly", "color": "#4a2f1b" },
  "top": { "item": "top.tee", "color": "#d62828" },
  "head": { "item": "head.wizard-hat", "color": "#6a3fa0" },
  "hand": { "item": "hand.oak-staff" }
}
```

- Every slot is optional, and `{}` is a player who hasn't dressed yet.
- `PATCH /players/<player>` with `avatar` replaces the whole avatar. Send every slot the player
  still wears, and leave a slot out to take its item off.
- An `item` starts with the name of the slot it is in: `head` holds `head.wizard-hat`, never
  `hand.oak-staff`.
- A `color` is `#` and six hex digits, such as `#6a3fa0`. The lobby offers a set to pick from,
  and any color is taken. Without one, the item keeps the colors it was drawn in.
- **The `body` says how big the player is**, with `tall` and `wide`: each a whole number of
  percent, from 50 to 200. `tall` is how tall the body is under the head. `wide` is how wide
  it is for its height, so 100 is the same build at any height and more is chunkier. Either
  left out is 100. Only `body` takes them.
- The head is the size it always is, with its face, hair and hat, so everything still fits.
  Clothes are the size of the body, and what a hand holds is the size it was drawn.
- **The `body` says what number the player likes on a shirt**, with `number`: a whole number
  from 0 to 99. Left out, they have none. Only `body` takes it. A top with a number on it,
  such as a jersey, shows the player's, front and back, and is plain for a player with none.
- A slot with no `item`, an `item` that isn't shaped like an id or doesn't start with its slot,
  a `color` that isn't six hex digits, a `tall` or a `wide` that isn't a whole number from 50
  to 200 or is in a slot other than `body`, a `number` that isn't a whole number from 0 to 99
  or is in a slot other than `body`, or more than 20 slots is a 422.
- The API checks the shape and nothing more. It keeps no list of items, and doesn't check that
  a player has what they wear: the lobby only offers what they have.

### Players and the dressing room

The lobby has two pages for players, and one for grown-ups. The shelf and every game's main
menu link to the players' pages, and the shelf links to the grown-ups'.

- `/players` shows everyone in the group, drawn, and adds a player: a nickname, then a body,
  hair and a face. Anyone at home can add one. The lobby sends the browser's time zone with a
  new player.
- `/players/<player>` is that player's dressing room. It shows the items in the lobby's list,
  slot by slot, and the player wears one by picking it. The body has two sliders in place of
  items: how tall, from 80 to 100, with Small, Middle and Tall marked at 80, 90 and 100,
  and how wide, from 85 to 135. Past Tall is for grown-ups. The lobby asks for a PIN with
  `POST /pin` before it lets the slider go on to 140, and a player taller than 100 can only
  be made a different height after a PIN. The body also has the player's number to pick,
  from 0 to 99, or none. As with items, the API checks the shape and the
  lobby does the offering. Every change is saved as it is made,
  with `PATCH /players/<player>`. A player can wear the free items and the ones they have. The
  rest are shown locked: one a game awards with that game and what for, from its `arcade.json`,
  and one with a cost with its cost. A player with enough points buys it there, after being
  asked once, because it can't be undone. A hidden item isn't shown at all, except to a player
  who has it or is wearing it.
- `/grown-ups` is where a grown-up adjusts the arcade, behind their PIN. See "Grown-ups'
  settings".

`GET /avatar/items.json` is the lobby's list of items, and nothing else keeps one.

```json
{
  "items": [
    { "id": "top.tee", "name": "T-shirt", "cost": 0 },
    { "id": "head.wizard-hat", "name": "Wizard hat", "cost": 100 },
    { "id": "head.party-hat", "name": "Party hat", "cost": null },
    { "id": "top.polo", "name": "Polo shirt", "cost": 40, "hidden": true }
  ]
}
```

Each has its `id`, the `name` a player sees, and its `cost` in points. An item that costs 0 is
free: every player has it from the start. One whose `cost` is `null` can't be bought, only won
or given. One that is `hidden` ships out of sight: the dressing room doesn't show it until a
grown-up says to, so new things can be let out a few at a time. The lobby keeps whatever else
it needs to draw one beside those.

The list holds each cost, and whether each is hidden, as the lobby shipped it. A grown-up can
change either, and the dressing room then goes by theirs: see "Grown-ups' settings".

### What a player has

`GET /players/<player>/items`

```json
{
  "items": [
    {
      "item": "head.party-hat",
      "at": "2026-12-27T19:02:11Z",
      "how": "won",
      "game": "tic-tac-toe",
      "note": null,
      "cost": null
    },
    {
      "item": "hand.laser-sword",
      "at": "2026-12-28T15:30:00Z",
      "how": "given",
      "game": null,
      "note": "For a whole week of made beds",
      "cost": null
    },
    {
      "item": "head.wizard-hat",
      "at": "2026-12-29T16:12:40Z",
      "how": "bought",
      "game": null,
      "note": null,
      "cost": 100
    }
  ]
}
```

- A player has an item from the first `award` event, gift or purchase that names it, and keeps
  it forever. Each item is listed once, oldest first.
- `how` is `won`, `given` or `bought`. `at` is the award's `at`, or when the gift or the
  purchase was made. `game` is the game whose run awarded it, `note` is what the grown-up wrote
  with a gift, and `cost` is what was paid. Each is `null` where it doesn't apply.
- An award counts whatever becomes of its run: complete, incomplete or abandoned. It can arrive
  days late, like any event, and the item appears then.
- An `award` with no `item`, or one that isn't shaped like an item's id, is kept as an event
  and gives nothing.
- Free items belong to everyone and are never listed here. The API doesn't know which they are.

**Points.** A player's `points`, wherever a player comes back, is every `points` event in
their runs added up, less what they have spent.

- A `points` event counts whatever becomes of its run, and from the moment it arrives. One
  whose `points` isn't a whole number from 1 to 100 is kept and counts for nothing.
- `PUT /players/<player>/items/<item>` with `{"cost": 100}` buys the item, and answers with it
  as it is listed above. `cost` is a whole number from 1 to 10000.
- A player with fewer points than the cost gets a 422 whose sentence says how many they have.
- Buying an item the player already has, however they got it, changes nothing and costs
  nothing, so the call is safe to repeat.
- The API doesn't know what an item costs. It takes the cost the lobby sends, from the lobby's
  own list. A purchase can't be undone.

### Grown-ups' settings

A grown-up changes how the arcade behaves from inside it, with no new release and no visit to
the admin page: what playing pays, what an item costs, and whatever a game says can be
adjusted. The lobby's page for it is `/grown-ups`, behind a PIN.

| Call | Does |
|---|---|
| `POST /pin` with `pin` | Says whose PIN it is. 200 and `{"name": "sam"}` |
| `GET /settings` | The arcade's own settings that a grown-up has changed, for everyone |
| `PATCH /settings` with `pin` and `settings` | Changes some of them. 200 and all of them |
| `GET /games/<game>/settings` | One game's settings that a grown-up has changed, for everyone |
| `PATCH /games/<game>/settings` with `pin` and `settings` | Changes some of them. 200 and all of them |
| `GET /players/<player>/settings` | The arcade's own settings changed for that one player |
| `PATCH /players/<player>/settings` with `pin` and `settings` | Changes some of them. 200 and all of them |
| `GET /players/<player>/games/<game>/settings` | One game's settings changed for that one player |
| `PATCH /players/<player>/games/<game>/settings` with `pin` and `settings` | Changes some of them. 200 and all of them |

```json
{
  "pin": "4071",
  "settings": { "points.win": 10, "cost.head.wizard-hat": 80, "points.later-try": null }
}
```

```json
{ "settings": { "points.win": 10, "cost.head.wizard-hat": 80 } }
```

- **The API keeps what was changed, and nothing else.** A setting nobody has changed isn't
  listed, and whoever reads it uses their own default. The API keeps no list of settings, as
  it keeps none of items: it takes any key, and checks only the shape.
- **A key** is lowercase letters and digits, in parts joined by dots or hyphens, up to 60
  characters. **A value** is a whole number from -1000000 to 1000000, or text of 1 to 200
  characters. Anything else is a 422, and nothing in that call is changed.
- **A setting is for everyone or for one player**, and the API keeps the two apart. The
  calls under `/players/<player>/` hold only what was changed for that player, and the others
  only what was changed for everyone. Nothing is merged here: whoever reads a setting for a
  player takes the player's own, then everyone's, then its default.
- **Several of a set are kept as one text**, the chosen words joined by commas, such as
  `"2,5,10"`. So no choice of such a setting has a comma in it.
- **`null` puts a setting back.** It is then no longer listed.
- **A change names only what it changes**, up to 100 settings in one call. The rest stay as
  they were.
- **Reading needs no PIN.** Every device reads them, to know what to pay and what to charge.
- **Every change is kept**, with who made it and when, and the admin page lists them. The
  value in force is the latest.

**The PIN.** Each admin sets their own on the admin page: 4 to 8 digits, and no two admins
have the same one, so a PIN says who is changing things. A user who isn't an admin, or is
switched off, has none that works.

- `POST /pin` is how the lobby's page asks before it shows anything. `name` is the name that
  admin signs in with.
- A `pin` that isn't 4 to 8 digits is a 422. One that is no admin's is a 403, on any of the
  three calls that take one.
- **Five wrong PINs in ten minutes lock every PIN**, right or wrong, with a 429, until the
  oldest of the five is ten minutes old. `Retry-After` says how many seconds that is. The
  count is the whole group's, because a device is free to call itself another.
- The PIN only opens these settings. The admin page still needs its password.

**The arcade's own settings** are these, and the lobby's page offers each with the range it
can take. The lobby and `jamma` ignore a value that doesn't fit, and use what they shipped
with.

| Key | Means | Until changed |
|---|---|---|
| `points.first-try`, `points.later-try`, `points.win` | What playing pays, from 0 to 100. See "Points" | 2, 1 and 5 |
| `points.wins-a-day` | How many wins are paid for in a player's day in each game, from 0 to 20 | 3 |
| `points.seconds-a-bonus` | How many seconds left earn one more point for a fast answer, from 0 to 60. 0 pays no bonus | 10 |
| `math.count` | Whether counting is asked: `on` or `off` | `off` |
| `math.count.up-to` | The most things to count: `5`, `10` or `20` | `10` |
| `math.add`, `math.subtract`, `math.multiply`, `math.divide` | Whether that skill is asked: `on` or `off` | `on` |
| `math.add.up-to`, `math.subtract.up-to` | The largest number in a sum or a take-away: `5`, `10`, `20`, `50` or `100` | `20` |
| `math.multiply.tables`, `math.divide.tables` | Which times tables are asked: several of `1` to `12` | `1` to `10` |
| `math.aloud` | Whether questions are read aloud: `on` or `off` | `off` |
| `math.clock` | Whether games time the player's answers: `on` or `off` | `on` |
| `math.choices` | How many answers to choose from: `2`, `3` or `4` | `4` |
| `cost.<item>`, such as `cost.head.wizard-hat` | What that item costs, from 0 to 10000. 0 makes it free for everyone | Its `cost` in `/avatar/items.json` |
| `hidden.<item>`, such as `hidden.top.polo` | Whether the dressing room keeps that item out of sight: `yes` or `no` | `yes` if it is `hidden` in `/avatar/items.json`, or else `no` |

- What playing pays, what items cost and which are hidden are for everyone. The math facts
  are for everyone or for one player, so a six-year-old and a ten-year-old each practice
  their own.
- The page offers a cost for each item that has one in the lobby's list. A free item, and
  one that can only be won or given, stay as they are.
- The page offers to hide or show each item that isn't free from the start. Hiding one
  takes nothing from a player who has it: they still see it and can still wear it. A game
  can still award a hidden item, and a grown-up can still give one.
- A new cost is for whoever buys next. What a player already paid, and already earned,
  doesn't change.

**A game's settings** are whatever its `arcade.json` declares, described under "What a
grown-up adjusts". The page shows each game's, with its `name`, and offers only what the game
says fits. Each can be set for everyone or for one player.

**The page has three parts**, so learning is easy to find among the games: Learning, with the
math facts for each player; Points and prizes, with what playing pays and what items cost;
and Games, with each game's own settings. `/grown-ups#learning` opens on the first, and
`/grown-ups#<game>` on that game.

### The shelf

The lobby's front page lists the games. It doesn't ask who is playing: each game does.

- `GET /games.json` is the arcade's list: `{"games": ["tic-tac-toe"]}`, each name a game's
  folder, in the order they go on the shelf. It is `deploy/lobby/games.json` in this
  repository, and nothing else keeps a list of games.
- `GET /play/<game>/arcade.json` is what a game says about itself: its `title`, a
  `picture` whose address is taken from the game's own folder, the `awards` it gives and the
  `settings` a grown-up can adjust. A game without one is on the shelf under its folder's
  name, awards nothing the dressing room can point to, and has nothing to adjust.

### What a device is still holding

`/unsent` in the lobby shows what a device hasn't been able to send, and the shelf links to
it when there is anything.

- **Whose game was it?** A run played with nobody picked is listed with its game, when it
  was played and how it ended. Picking a player, and confirming, gives it to them. The
  lobby then sends `PUT /sessions/<session>` for a new session of that player on that
  device, with the run's `startedAt`, then the run under it, then its events. A run can't
  be given to someone else afterwards, and can't be thrown away.
- **Waiting, and refused.** It counts what is only waiting for the API, and lists what the
  API refused, with the API's own sentence. A refused write stays on the device.
- **The way out.** It downloads everything held as a JSON file: the device's id, and each
  write with its method, path and body.

### The admin page

Grown-ups manage the group at `/admin/`. Whoever signs in is a user, and being an admin is a
box on that user; only an admin can sign in. Players and devices can be added and renamed
there. Sessions, runs, events, saves and the set-aside pile can only be read, and nothing can
be deleted. Every time on it is shown in UTC.

A grown-up can give a player an item there, with a note saying what for. The page offers the
items in `/avatar/items.json` by name, and the API itself still checks only the id's shape. The
player's dressing room shows the same "You unlocked" card for it that a game shows for an
award, with the note. A gift can't be taken back.

An admin sets their PIN on their own user's page there, and it is never shown again. Every
change made to a setting is listed, with who made it, and can only be read.

### Reports

`GET /players/<player>/report?from=2026-12-01&to=2026-12-17`

Both dates are optional and included, and are days where the player lives, going by their
`timeZone`. A `from` after `to` is a 422. To show progress, ask for several periods.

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

- A report is worked out when asked, so events that arrive late change it. A run counts on the
  day it started, however late its events arrive.
- `runs` counts every run, including one still being played, which is under no ending yet.
- `seconds` is each run from its start to its latest event, in whole seconds. A run with no
  events adds none.
- Only a complete run counts as `won`, `lost`, `tied` or `completed`, and only a complete run
  can set `bestScore`.
- `answers` counts first tries, and `percentCorrect` is the right ones among them.
- `medianMs` is the middle time of the correct first tries, so one long pause doesn't skew it,
  or `null` if there are none.
- `missed` is up to ten questions missed most on the first try. Running out of time is a miss,
  and `mostPicked` is `null` when that was the usual one.
- An answer with no `skill`, no `correct`, or an `attempt` other than 1 is kept, and left out.
- `percentCorrect` and `medianMs` round a half up. Games and skills are listed by name.
- `skills` is empty for a player who has only played games just for fun.

### Leaderboards

`GET /games/<game>/leaders?by=score&from=2026-12-11`

`by` is `score` (a player's best), `wins` (how many) or `stats.<name>` (a player's best), and
`score` if left out. Anything else is a 422. `from` and `to` work as they do for reports, in
each player's own time zone. Each player appears once, best first, up to 20.

```json
{
  "leaders": [
    {
      "player": {
        "id": "plr_2EPRDw3pe1X3GnxBfUpHgo30",
        "nickname": "Comet",
        "avatar": {},
        "timeZone": "America/Chicago",
        "points": 140
      },
      "value": 1200,
      "at": "2026-12-17T18:44:00Z"
    }
  ]
}
```

- Only complete runs count. A player with no score, no such stat or no wins isn't listed, and a
  stat that isn't a whole number is skipped.
- `at` is when the run that set the value finished, or for `wins`, when the latest win did. A
  best reached twice keeps the first time.
- Players on the same value are a tie, listed in no promised order. A game nobody has played
  has an empty list.

It lists only the group's players. Scores come from the browser and can be faked, so a
leaderboard is for fun.

## For the lab

`GET /healthz`, outside `/api/v1/`, returns 200 when the API can reach its database and 503
when it can't. It answers whatever host name it is called by.

## Later

- **Play offline.** The browser keeps a copy of a game so it opens with no connection, for a
  car trip. It changes nothing on this page.
- **Multiplayer, through `relay`.** Players on different computers join one room and play
  together, starting with tic-tac-toe and later Moria. Each player's run carries its room, so a
  match's runs stay linked; the room will probably be an object rather than a bare `rom_` id.
  How rooms work is its own page, written before it is built.
- **Putting an old save back.** The admin page lists every version of a save and marks the
  current one. A way to make an older one current waits for real saves that show what is
  needed.
- **A game's own name for an item.** A game shows an item it awards under a name of its own,
  kept in that game's `arcade.json`, not in the lobby's list.
- **Practicing what a player misses.** `jamma` asks more often the facts a player gets
  wrong, from the answers the arcade already keeps.

## Not decided

Ask before building any of these.

- Signing in, once the arcade can be reached from outside the home network. Today any browser
  at home can become any device by sending its id to `PUT /devices/<device>`.
