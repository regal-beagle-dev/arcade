# Arcade

Browser games at `arcade.regalbeagle.dev`, running on the cluster in
[the-place-lab](https://github.com/regal-beagle-dev/the-place-lab).

Argo CD watches `deploy/` on `main`, so merging a pull request is the deploy.

## Add a game

A game is its own repository that publishes a container image. The image:

- serves the game on port 8080, as a user other than root
- serves its files with `Cache-Control: no-cache`, so a new release reaches every device
  the next time the game is opened
- uses relative links only, because players find it at `/play/<name>/`
- includes an `arcade.json` with its `title`, a `picture`, the `awards` it gives if it
  gives any, and the `settings` a grown-up can adjust if it has any
- has a light look and a dark one, chosen the way [the contract](docs/api.md) says, so it
  matches the lobby
- shows "Back to the arcade", a link to `/`, under every screen.

Then add one file here, and the folder's name becomes the game's:

```yaml
# deploy/games/<name>/values.yaml
image:
  repository: ghcr.io/regal-beagle-dev/<name>
  tag: v1.0.0
```

and put the same name on the shelf, in `deploy/lobby/games.json`:

```json
{ "games": ["tic-tac-toe", "<name>"] }
```

The shelf shows the games in that order. The `check` run fails a pull request whose list
and folders don't match, so a game can't be added without being on the shelf, or the other
way round.

Deleting the folder, and the name, takes the game down. Dependabot opens a pull request
when a game releases a new version.

## The lobby

`lobby` is the front page at `/`: the shelf of games, at `/players`, the players and their
dressing rooms, at `/grown-ups`, what a grown-up can adjust, and at `/unsent`, what a device
is still holding. It also serves `jamma`, the script every game loads, at `/jamma.js`, and
the list of things an avatar can wear, at `/avatar/items.json`. Its files are in
`deploy/lobby/`, and it takes every address that conduit and the games don't.

The lobby's image doesn't know which games exist. `deploy/lobby/games.json` is mounted
into it, and it serves that as `/games.json`. Changing the list restarts the lobby with
the new one.

A new release is a pull request here that raises its image tag in
`deploy/lobby/deployment.yaml`.

## The API

`conduit` keeps players, saves and results, and is the only thing that opens its database,
`conduit-db`. Its files are in `deploy/conduit/`, and it answers `/api/`, `/admin/`,
`/static/` and `/healthz`. What it does is written in [`docs/api.md`](docs/api.md).

A new release is a pull request here that raises its image tag in
`deploy/conduit/deployment.yaml`. The new version upgrades the database as it starts.

## What the lab provides

[the-place-lab](https://github.com/regal-beagle-dev/the-place-lab) sets these up, and nothing
here creates or changes them:

- the `arcade` namespace
- a Secret named `conduit`, holding `database-password`, `secret-key` and
  `first-admin-password`
- a folder on the node, `/var/backups/arcade`, writable by user 70, that it sends off-site
  every night

