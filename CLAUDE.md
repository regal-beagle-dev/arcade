# arcade

The arcade's contract and its deploy. There is no program here: `docs/api.md` is what
every part of the arcade agrees to, `charts/game/` is how one game runs, and `deploy/` is
what is running. Argo CD makes the cluster match `deploy/` on `main`, so merging here is
the deploy.

## Read first

- `README.md`: how a game is added, where each thing's version is pinned, and how to
  check a deploy.
- `docs/api.md`, the contract: what `jamma` gives a game, what conduit answers, and what
  the lobby shows.
- `docs/decisions.md`: how the arcade behaves on purpose, and why.

## The repositories

Each is `regal-beagle-dev/<name>`, checked out beside this one. Each has a `CLAUDE.md` of
its own, which is the place to start for work in it.

| Repository | What it is | Its version is in |
|---|---|---|
| `arcade` | This one: the contract and the deploy | |
| `conduit` | The API: players, sessions, saves and results | `VERSION` |
| `lobby` | The front page, and `jamma`, the script every game loads | `VERSION` |
| `tic-tac-toe`, `keepy-uppy`, `catch-the-answer`, `critter-trail`, `sandlot` | The games | `site/js/version.js` |

The cluster they run on is another repository, `the-place-lab`. Nothing there is an
agent's to change for the arcade's sake, and nothing is run on its machines.

## Rules

- **The contract changes first.** Something conduit, the lobby or a game needs from
  another is written on the contract page, in a pull request here that is merged before
  the code that counts on it. They agree through that page and never by reading each
  other's source.
- **If the contract is missing something, wrong or undecided, stop and ask.** Don't fill
  the gap here or in the code.
- **Changes go in order**: the contract, then conduit, then the lobby, then a game. Each
  is released and pinned before the next thing that needs it is.
- **Every version is pinned**, to a tag and never to `latest`.
- **This repository is public.** Nothing private goes in it: no real names, and nothing
  about the house it runs in beyond what `README.md` already says.

## Pinning a release

A release reaches the arcade when this repository names it. That is one line:

| What | The line |
|---|---|
| A game | `tag:` in `deploy/games/<name>/values.yaml` |
| The lobby | `image:` in `deploy/lobby/deployment.yaml` |
| conduit | `image:` in `deploy/conduit/deployment.yaml` |

1. **See that the release is out.** Its repository's workflow on `main` has finished, and
   the image answers 200:

   ```sh
   name=sandlot version=v1.2.3
   token=$(curl -s "https://ghcr.io/token?scope=repository:regal-beagle-dev/$name:pull" | jq -r .token)
   curl -s -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer $token" \
     -H "Accept: application/vnd.oci.image.index.v1+json" \
     "https://ghcr.io/v2/regal-beagle-dev/$name/manifests/$version"
   ```

   A pin to an image that isn't there leaves a game that can't start.
2. **Open a pull request that changes that one line**, on a branch named for it, such as
   `crr/sandlot-1.2.3`, called "Moves Sandlot to v1.2.3". Say what the release has in it,
   with a link to its pull request, and what to look at once it is out.

   Make the branch in a worktree of your own, and leave the checkout beside you as it
   is. More than one agent pins from that checkout, and one that switches its branch
   pulls it out from under another:

   ```sh
   git -C ../arcade fetch origin
   git -C ../arcade worktree add /tmp/arcade-sandlot-1.2.3 -b crr/sandlot-1.2.3 origin/main
   # change the line there, commit, push and open the pull request, and then
   git -C ../arcade worktree remove /tmp/arcade-sandlot-1.2.3
   ```
3. **Both checks pass**, `games` and `lobby`.
4. **It is merged**, and that is the deploy. Argo CD has it running within a few minutes.

Dependabot opens the same pull request by itself, once a week. If it already has one open
for the version, use that one.

## Who merges what

- **The owner merges** every pull request that changes the contract, a chart, what is
  deployed beyond a pin, or code in any of the repositories.
- **An agent that was asked to ship a change may merge its own pin**, once the release it
  names was merged by the owner, the image is out and the checks are green. It may merge
  a green Dependabot pull request the same way.
- **Only the owner looks at the cluster.** An agent has no way in, and doesn't run
  `kubectl`, `ssh` or anything else against the machines. Give the owner the commands from
  "Check a deploy" in `README.md`, and say what a good answer looks like.

## Handing work back

- Finish with numbered steps and the exact commands: what to merge, then what to look at.
- Several merges are one line, joined with `&&`, in the order they have to go.
- Never `--delete-branch`. Every repository deletes a branch when it is merged, and
  deleting the base of a pull request stacked on it closes that one unmerged.
- After hearing that something was merged, look: `gh pr view <n> --repo <repo> --json
  state,mergedAt`. Then see the release through to its pin.
- Change a pull request's words yourself, with `gh api -X PATCH
  repos/regal-beagle-dev/<repo>/pulls/<n> -F body=@file`. Don't hand the owner a
  `gh pr edit`.

## Check it

What CI runs on every pull request, in `.github/workflows/check.yml`:

```sh
helm lint charts/game --strict -f deploy/games/<name>/values.yaml
helm template <name> charts/game --namespace arcade -f deploy/games/<name>/values.yaml
kubectl kustomize deploy/lobby
```

It also fails a pull request whose `deploy/lobby/games.json` and folders in
`deploy/games/` don't name the same games.
