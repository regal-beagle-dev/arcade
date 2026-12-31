# Decisions

How the arcade behaves on purpose, and why. Change the behavior and this page in the same
pull request. If something isn't here, it hasn't been decided: ask.

## Games

- **A game is its own repository and arrives as a container image.** It can use any engine,
  and nothing here has to know which.
- **A game's `arcade.json` holds a `title`, a `picture`, the `awards` it gives and the
  `settings` a grown-up can adjust, nothing else.** A field gets added when something reads
  it.
- **Games are built for a laptop first and also work on a phone.** WASD or the arrow keys
  move, and a click answers. A tap does both jobs on a phone.
- **Every screen of a game has a way back to the arcade.** A button under the game, "Back to
  the arcade", leads to the lobby, on the menu and while playing. It is never only inside a
  settings box, where nobody looks for it.
- **A game cannot reach the network.** The player's browser talks to the API, not the game's
  container.
- **All games share one address.** Signing in once covers every game. A game can therefore act
  as the player, so only games we wrote go here.
- **The shelf's list of games is one file here, `deploy/lobby/games.json`.** conduit keeps no
  list of games, and the lobby's image doesn't know any. A check keeps the file and the game
  folders the same, so adding a game stays one pull request.

- **The arcade is light, and anyone can make it dark.** It used to follow the device, and on
  devices kept dark it was a dark place for small children to play. The lobby has the switch,
  the device remembers, and `jamma` puts the look on every game's page, so the arcade is one
  look from the shelf to the game and back.
- **Not every game teaches.** Math comes first, other subjects can follow, and a game can be just
  for fun. Such a game reports that it was played and how it ended.

## Players

- **A player is a nickname, an avatar and a time zone.** The time zone decides when their day
  starts in reports and leaderboards.
- **Players belong to a group, not a family.** A group is whoever plays together.
- **A player picks themselves, with no password or PIN, while the arcade is home-only.** Every
  pick is recorded as a session, so it's always clear who played. Signing in comes back before
  the arcade can be reached from outside.
- **Every game opens on "who is playing".** Picking a player there starts a session, then the
  game offers "start new" or "continue". Stop, or 30 minutes with no key press, click or tap,
  ends the session and goes back to that menu, so the next kid can't play as the last one.
- **Grown-ups are users, and being an admin is a box on a user.** Only an admin signs in to the
  admin page. A grown-up may be a player one day too.
- **Anyone at home can add a player, from the lobby.** It asks for a nickname and a look, and
  nothing else.

## Avatars

- **An avatar is saved as items and colors, not a picture.** The art can be redrawn, or the way
  it is drawn replaced, without touching a player.
- **An avatar is one character with slots, and a slot holds one item.** A hat goes on the head
  and a staff in the hand. Every item is drawn to fit the same character, so any hat fits any
  player.
- **The lobby owns the dressing room and the art, `jamma` draws, and conduit stores.** A game
  asks `jamma` for a player's picture and never reads the parts, so every game shows the same
  character.
- **The lobby keeps the list of items, and conduit keeps none**, as with games and skills. A new
  hat is a change to the lobby alone.
- **An item's id starts with its slot, and is never renamed.** A player keeps what they wear, so
  an id that changed would undress them.
- **A color is six hex digits.** The lobby offers a set to pick from, and can change the set
  without changing anyone's outfit.
- **conduit records what a player wears and doesn't check they have it.** The lobby only offers
  what they have, which is enough while the arcade is home-only.
- **Items are won in games or given by a grown-up, and kept forever.** Some are free to
  everyone from the start. A win is an event in its run, so it traces back to the game and the
  moment like any other.
- **A game says what it awards, and for what.** The dressing room shows a locked item with
  where to win it, which is the reason to go and play.
- **One card celebrates every award, and `jamma` shows it.** A game picks the moment and draws
  nothing, so winning an item looks the same everywhere.
- **A grown-up can give an item, with a note.** It is recorded as a gift, apart from what games
  award, and can't be taken back.
- **Socks are a slot of their own.** They go on under the shoes and under long trousers, so
  whether they show depends on what else is worn, the way it does on a person.
- **`jamma` moves a player, as well as drawing one.** A game asks for a walk or a swing by
  name and never touches a limb, so every game gets the same quality of movement, and a new
  item of clothing moves properly everywhere the day it is drawn.
- **A stance and a wind-up are a player's own, picked from a list.** Eight stances and five
  wind-ups, by name, and any wind-up goes with any arm slot. A game can give one to each
  player on a team, and one day a player picks their own.
- **A batter is seen from behind and a pitcher from the front.** So a figure can turn its
  back, and every item that looks different from behind is drawn for that too.
- **The bat, the ball and the glove are the arcade's.** A game can still hand a figure
  something of its own, but every ball game holds the same bat. A glove is worn for a game,
  like a team's shirt, and is not something a player buys.
- **A game doesn't count milliseconds into a move.** It names what to do at a moment of it,
  such as the ball leaving the hand, so a move can be retimed without breaking a game.
- **Left and right are the player's own.** A right-handed kid's figure throws with its right
  hand, which is on the left of the picture when it faces you. A game says which hand and
  never works out which side of the screen that is.
- **A figure turns.** It faces out of the picture, away, or to either side, and a move can
  turn its body part of the way. Nobody draws a second character for the side view: the one
  drawing turns, so a new hat or shirt works from every side the day it is drawn.
- **Eyes and a nose are the player's own.** The eyes are a slot, `iris`, with a shape and a
  color, and a nose is a slot. Everybody has both. A face is only what the eyes and the mouth
  are doing.
- **A figure shows how it feels.** A move brings its own feeling and a game can set one. It
  goes over the face the player chose and never replaces it.
- **How tall and how wide a player is, are numbers on their body.** A body has `tall` and
  `wide`, in percent, and the dressing room has a slider for each. Whatever the size, the
  head is the same, so every hat and every face still fits. `body.medium` and `body.small`
  were the first way to be smaller, at 90 and 80. They are still drawn that size for
  whoever wears one, and are no longer offered.
- **A player's number is on their body too.** It is the one they like on a shirt, from 0 to
  99, and a top that has a number shows it. It is theirs in every game, so a game only
  makes one up for a player who has none, or for somebody who isn't a player at all, and
  says so with the top it puts on them.
- **Children choose among children's heights, and a grown-up's is behind the PIN.** So a
  parent stands over the kids in a game, and no kid makes themselves the tallest. Width has
  no lock.
- **A game can dress a figure without changing the player.** A team's shirt and cap go on for
  the game and come off with it. What the player chose in the dressing room is theirs.
- **A mustache or a beard is a slot of its own, and takes after the hair.** It is drawn in the
  hair's color until the player gives it one, so changing hair color doesn't leave a mustache
  behind.
- **A new item can ship hidden, and a grown-up lets it out.** New clothes arrive with a
  release, and a grown-up chooses when each one appears in the dressing room. Hiding is only
  about what is offered: a player who has a hidden item keeps it and still sees it.

## Points

- **Playing earns points, and points buy items.** Some items can't be bought, only won or
  given, so there is always a reason to play a particular game.
- **`jamma` pays the points, the same in every game.** A game can add a bonus for something of
  its own, and can't change what an answer or a win is worth.
- **Practice pays best.** A right answer on the first try pays every time. A win pays for the
  first three of a player's day in each game, so a quick game can't be played just for points.
- **Points are recorded as events, when they are earned.** What a player has is those added
  up, so changing what things pay never changes what a player already earned.
- **The lobby sets what an item costs, and conduit only checks the player has enough**, as it
  only checks an avatar's shape. A purchase can't be undone.

## Grown-ups' settings

- **A grown-up adjusts the arcade from inside it.** What playing pays, what an item costs and
  how hard a game is are changed on a page in the lobby, and are in force at once. None of
  them needs a new release.
- **A PIN opens that page, and each PIN is one admin's.** It is short because it is typed on
  a shared computer, often with a kid watching, so it opens the settings and nothing else.
  The admin page keeps its password.
- **Five wrong PINs lock them all for a while.** A kid can guess, and can't guess ten
  thousand times.
- **A game says what can be adjusted, and the lobby draws it.** Every game gets the same
  page, and a game only reads the values.
- **conduit keeps what was changed and no list of what a setting means**, as it keeps none of
  items, games or skills. The lobby knows the arcade's own, and each game knows its own.
- **Only what a grown-up changed is stored.** Everything else follows what the lobby or the
  game shipped with, so a new default reaches everyone who never touched it.
- **Every change is kept, with who made it.** The value in force is the latest, and the rest
  is the history.
- **A setting is for everyone or for one player.** A six-year-old and a ten-year-old share
  the arcade and need different things from it. A player's own value wins, then everyone's,
  then what shipped.
- **`jamma` makes the math questions, and a grown-up sets which facts each player
  practices.** Every math game then asks the same facts the same way, and the choice is made
  once, under Learning, not game by game.
- **A game's level changes speed, never the numbers.** The numbers are the player's facts,
  which a grown-up chose. A level makes the same facts harder to answer in time.
- **Learning has its own door on the grown-ups' page.** The arcade mixes games that teach
  with games just for fun, and what a kid practices shouldn't be buried among the fun ones.
- **A fast right answer pays a little more.** The bonus is by the seconds left, so it rewards
  knowing a fact, and it is small beside the points for being right.
- **A kid who can't read yet can still play.** Counting is a skill of its own, sums start at
  5, a question can be read aloud, and the clock can be turned off, each for one player. They
  are the arcade's settings, so every math game follows them, not one game's.
- **Counting is off until a grown-up turns it on.** It is for the youngest, and a
  nine-year-old shouldn't be offered it by default.
- **A game narrows the facts and never widens them.** A game can ask for a smaller sum or
  for certain tables, to fit a challenge of its own, but only within what a grown-up set for
  that player.

## Results

- **A result records each question, the answer picked, whether it was right and how long it
  took.** The wrong answer shows what a player is mixing up, which a score alone does not.
- **A game reports as it goes, in one format shared by every game.** Closing the tab halfway
  still leaves a record, and two games can be compared.
- **A game never waits for the API.** Everything is stored on the device first and sent when it
  can be, so a lost connection doesn't lose a kid's results.
- **Nothing is deleted from a device until the API has it, and nothing the API receives is
  thrown away.** An event it can't read is set aside with the reason, not rejected.
- **Missing data is flagged, not guessed.** Events in a run are numbered, so a gap marks the run
  incomplete.
- **Every save is kept.** The newest wins without asking, and an older one can be put back.
  Putting one back isn't built yet; the admin page shows every version until it is.
- **Late data goes to whoever was playing.** Computers are shared, so a different player may be
  signed in by the time it is sent.
- **A game played with nobody picked is given to a player by a person, in the lobby.** The name
  is confirmed first, because the run can't be moved afterwards. Nobody's run is never
  guessed at, and never thrown away. A save made with nobody picked stays on that device.
- **One shared script does the measuring.** Games don't keep their own time or count their own
  tries, or no two would agree.
- **Percent correct counts first tries only, and speed is the middle time, not the average.**
- **Leaderboards are for fun, not a priority, and stay within the group.** A report shows how a player is doing;
  a leaderboard doesn't have to.
- **Results are kept forever.**
- Metrics and tracking must be consistently measured and recorded. Lots of data. Lots of understanding. Time...xyz...etc

## Data

- **conduit owns the arcade's data, in its own database, `conduit-db`.** Every other part asks
  conduit through the contract and never opens the database. A service that someday needs its
  own data gets its own database, named after it.
- **Each service is one Argo CD app, named after it, holding the service and its data.**
- **conduit runs as one copy, and a new version stops the old one before it starts.** Each
  version upgrades the database as it starts, and two copies doing that at once would clash.
- **`conduit-db` is dumped every night to the node and sent off-site by the lab.** The cluster
  never holds off-site credentials, so a break-in there can't reach the backups.
- **Argo CD never deletes `conduit-db`.** Results are kept forever, so removing it is a job for
  a person.
- **A new Postgres major version is a deliberate upgrade**, through a dump and a restore, never
  an automatic pull request.

## Projects

- **Every id is a type prefix and random letters, like Stripe's: `plr_2EPRDw3pe1X3GnxBfUpHgo30`.**
  An id says what it points at, and a device can make its own while offline.
- **Every event traces back through its run and session to a device and a player.** Then any
  number can be followed to where it came from.
- **Multiplayer runs on the home network, and every player still records their own run.** A
  room links the runs of one match. It's designed on its own page before it's built.
- **The device stores data in IndexedDB, the browser's own database.** It only adds records and
  removes sent ones, which doesn't need SQLite.

- **The contract comes before the code.** Projects agree through `docs/api.md` and never by
  reading each other's source.
- **Nothing is copied in from another project.** Each behavior is chosen for the arcade and
  written down here.
