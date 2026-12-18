# forkstify-catalog

The reference catalog of [forkstify](https://github.com/aropixel/forkstify):
one TOML card per artist — description, tags, tops, doors, links. It is the
raw material the branch engine works from.

This repository is made to be **forked**: clone it, declare it the active
catalog in forkstify, bend the cards to your taste and commit. Its top
tracks for The Cure are not everyone's.

The card format is described in the application's repository,
[`docs/design/catalog.md`](https://github.com/aropixel/forkstify/blob/main/docs/design/catalog.md),
until it is specified here.

**Patches** — `patches/` holds forkstify's own patches: a label's roster,
a scene, a family tree, a style — a set of artists and links a listener
lays over their catalog when they choose to, and takes off the same way.
One file per patch; the format is
[decision 0069](https://github.com/aropixel/forkstify/blob/main/docs/decisions/0069-the-patch-format.md).
An official patch carries no cards: its artists have theirs in `cards/`.

**Licence** — [CC0 1.0](LICENSE): the catalog is in the public domain,
like MusicBrainz's core data. Take it, fork it, build on it, with no
condition.

**Contributing** — how a proposal is made from forkstify, what the action
checks, how it is read: [`CONTRIBUTING.md`](CONTRIBUTING.md).
