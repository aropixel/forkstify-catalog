# Contributing to the reference catalog

forkstify's reference catalog is one TOML card per artist, and beside it
one discography per artist (`discography/<slug>.toml`, MusicBrainz data
only), forked by every listener. What you write in your fork — a card generated when you
arrived at an artist, a top you fixed, a link you drew — is yours; some of
it is worth sharing. This page says how it comes back here, and how it is
read.

## How a proposal is made

From forkstify, on your fork: `Cp` (or `:catalog propose`). It compares
your cards and discographies to the reference, puts their **state** on a
branch `proposal`
— never your learned data, never the vectors — pushes it, and opens the
pull request (through `gh` after your `y`, or as a comparison page in the
browser). One proposal is open at a time: proposing again rewrites the
same branch and updates the same pull request.

The pull request's body is written for the reviewer, in two lists:

- **New cards** — pipeline output (MusicBrainz, then Deezer), one line
  each. Nothing to read: things to check, and the action checks them.
- **Edited cards** — what you changed on an existing card, with the
  sections touched and, for a link, the note that says where it came from.
- **Discographies** — what `forkstify discography` harvested from
  MusicBrainz for your cards: albums, EPs, singles and soundtracks, with
  their tracks. Listed by slug; nothing to read.

## What the action checks

On every pull request, `forkstify validate` runs on the whole catalog:

- only `cards/` and `discography/` may change — `learned/`, `vectors/`,
  tooling stay out;
- every card reads as TOML, carries `format = 1`, a `name`, an `mbid`;
- the `mbid` is **unique across the catalog** — the same artist under two
  files is refused, whatever the names;
- the file name is a slug (lower case, digits, hyphens); a name that no
  longer matches it is a warning, not an error — the file is the key;
- every link's target is a slug (a target without a card is a proposal,
  not a mistake), and its type is one of `member`, `collab`, `similar`,
  `family`, `scene`, `influence`, `audience`, or a type `catalog.toml`
  declares;
- every discography belongs to a card, starts its `artists` (when it has
  one) with that card's `mbid`, and every release carries an `mbid`, a
  `title`, a `type` (`album`, `ep`, `single`) and tracks with `n`, a
  `title` and a recording `mbid`.

After a merge — by the action or by hand — the action regenerates
`vectors/` and commits it. Never include the index in a proposal.

## How a proposal is read

- **New cards or discographies only** (files added, nothing edited,
  nothing removed): the
  action **merges it on its own** as soon as the check is green, says so
  in a comment, and regenerates the index on `main`. Nobody reads a
  generated card before it enters; the one thing the check cannot see —
  a homonym resolved to the wrong artist — is fixed afterwards, by an
  edit, like any mistake in a card.
- **Edited cards**: read by a maintainer.
  - Facts — `member`, `collab`, `family` links, a corrected `mbid` or
    Spotify id, a date, an origin — are taken.
  - A `similar` link is taken when it carries its note of provenance
    ("linked while listening, 2026-09-06"). It is a matter of taste,
    written down as such.
  - A change of `tops` is taken when it **fixes an error** — a wrong
    title, a live version, a track that is not the artist's — not when it
    expresses a taste. The reference's tops are only the doors a fresh
    fork enters by; yours live in your fork, and forkstify learns from
    what you play.
  - A description is welcome when it says something the tags do not.

## Patches

A patch (`patches/<slug>.toml`, format in
[decision 0069](https://github.com/aropixel/forkstify/blob/main/docs/decisions/0069-the-patch-format.md))
is proposed like a card, by a pull request. It names its artists by slug
and MBID, and its links read both ways with a strength from 1 to 5; no
`audience`, a patch is an opinion. It carries no cards: an artist the
reference lacks comes as a card in the same pull request. Changing a
patch raises its `version`.

## Language

Cards are read by people: descriptions and notes may be in any language.
Field names, slugs and link types are the format's and stay in English.

## Licence

The catalog is dedicated to the public domain under [CC0 1.0](LICENSE).
By proposing a change, you dedicate what you contribute — cards, links,
notes, descriptions — under the same terms, and you confirm it is yours
to give: written by you, or taken from a source in the public domain
such as MusicBrainz. Do not paste text from elsewhere (an encyclopedia, a
label's biography): say it in your own words.
