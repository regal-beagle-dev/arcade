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

## Check a deploy

Merging a pull request here is the deploy. Argo CD looks at this repository every few
minutes and makes the cluster match it. To see that it did, sign in to the node that runs the
cluster and ask:

```sh
kubectl -n argocd get applications
```

```
NAME                    SYNC STATUS   HEALTH STATUS
arcade                  Synced        Healthy
conduit                 Synced        Healthy
game-catch-the-answer   Synced        Healthy
game-critter-trail      Synced        Healthy
game-keepy-uppy         Synced        Healthy
game-sandlot            Synced        Healthy
game-tic-tac-toe        Synced        Healthy
lobby                   Synced        Healthy
```

Every line should say `Synced` and `Healthy`. Each game is `game-` and its folder's name.
The same list, with pictures, is at `https://argo.regalbeagle.dev`.

To see which version of each thing is running:

```sh
kubectl -n arcade get deployments \
  -o custom-columns='NAME:.metadata.name,IMAGE:.spec.template.spec.containers[*].image,READY:.status.readyReplicas'
```

The `IMAGE` column should end in the tag the pull request named, and `READY` should be 1.

What the other words mean, and what to do:

| It says | It means | Do |
|---|---|---|
| `OutOfSync` | Argo CD hasn't caught up with the merge yet | Wait three minutes and ask again, or tell it to look now, below |
| `Progressing` | The new version is starting | Wait a minute and ask again |
| `Degraded` | The new version can't start | Look at its pods, below. The lobby and the games keep serving the old version meanwhile; conduit does not |
| `Missing` | Something this repository names isn't in the cluster | Look at the app in Argo CD's own page, which says what |

To tell Argo CD to look now, name the app:

```sh
kubectl -n argocd annotate application lobby argocd.argoproj.io/refresh=normal --overwrite
```

When something won't start, these say why:

```sh
kubectl -n arcade get pods
kubectl -n arcade describe pod <a pod's name from that list>
kubectl -n arcade logs deployment/lobby
```

`ImagePullBackOff` in the list of pods means the image isn't there to pull: the release
hasn't finished publishing, the tag is misspelled, or the package isn't public. The other
deployments are `conduit` and `game-<name>`, and conduit's database is the pod `conduit-db-0`.

conduit is the one that stops before its new version starts, so the arcade's API is away for
a few seconds while it deploys. Everything else swaps over without a gap.

## What the lab provides

[the-place-lab](https://github.com/regal-beagle-dev/the-place-lab) sets these up, and nothing
here creates or changes them:

- the `arcade` namespace
- a Secret named `conduit`, holding `database-password`, `secret-key` and
  `first-admin-password`
- a folder on the node, `/var/backups/arcade`, writable by user 70, that it sends off-site
  every night

