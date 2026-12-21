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
- includes an `arcade.json` with its `title` and a `picture`.

Then add one file here, and the folder's name becomes the game's:

```yaml
# deploy/games/<name>/values.yaml
image:
  repository: ghcr.io/regal-beagle-dev/<name>
  tag: v1.0.0
```

Deleting the folder takes the game down. Dependabot opens a pull request when a game
releases a new version.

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

