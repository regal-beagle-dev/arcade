# Decisions

How the arcade behaves on purpose, and why. Change the behavior and this page in the same
pull request. If something isn't here, it hasn't been decided: ask.

## Games

- **A game is its own repository and arrives as a container image.** It can use any engine,
  and nothing here has to know which.
- **A game's `arcade.json` holds a `title` and a `picture`, nothing else.** A field gets added
  when something reads it.
- **Games are built for a laptop first and also work on a phone.** WASD or the arrow keys
  move, and a click answers. A tap does both jobs on a phone.
- **A game cannot reach the network.** The player's browser talks to the API, not the game's
  container.
- **All games share one address.** Signing in once covers every game. A game can therefore act
  as the player, so only games we wrote go here.

## Players

- **A player is a nickname and an avatar** 
- **A parent signs in once per device, then a player picks themselves and enters a PIN.** A
  four-digit PIN is only safe behind the parent's sign-in, so it never stands alone.
- **An avatar is saved as a list of parts and colors, not a picture.** -> Designs to be done later, as this might be fun for the kids.

## Results

- **A result records each question, the answer picked, whether it was right and how long it
  took.** The wrong answer shows what a player is mixing up, which a score alone does not.
- Metrics and tracking must be consistently measured and recorded. Lots of data. Lots of understanding. Time...xyz...etc

## Projects

- **The contract comes before the code.** Projects agree through `docs/api.md` and never by
  reading each other's source.
- **Nothing is copied in from another project.** Each behavior is chosen for the arcade and
  written down here.
