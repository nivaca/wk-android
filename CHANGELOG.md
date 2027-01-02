# Changelog

All notable changes to Wiktionary Reader (called wk in 1.0). The source is on
[GitHub](https://github.com/nivaca/wk-android).

## 1.7 — 2027-01-01

- The F-Droid repository is now at `https://nicolasvaughan.org/fdroid/repo`,
  on GitHub Pages; the old address on Codeberg is no longer updated. Its key
  is the same, but it has to be added again in F-Droid.
- The READMEs give the DOI of the app on Zenodo, 10.5281/zenodo.24737757,
  which always leads to the newest version.
- `tools/zenodo.py` gathers the deposit in `build/zenodo/`, not in `dist/`,
  which keeps only the release. `upload --resume [ID]` finishes a draft
  whose upload was cut: it keeps the files that arrived whole and sends the
  rest.
- The documents in `docs/` give the present address of the F-Droid repository.

## 1.6 — 2026-12-27

- **A Home button** in the bar at the bottom, between Forward and Contents:
  it returns to the first page, with the search box empty and the recent
  words. Back returns to the word that was open.
- The progress bar no longer stays on when another word, already saved, is
  opened before a download ends.
- The Spanish texts of the app use “ ” as quotation marks.
- The Zenodo deposit holds the source of the tag as a `.zip`
  (`wiktionary-reader-VERSION-source.zip`, made by `git archive`), with its
  signature, a signed `SHA256SUMS` and the public key; before, it was a
  `.tar.gz`. `tools/zenodo.py` still takes a deposit with a `.tar.gz`, as
  older drafts have.
- The release script (`tools/release.py`) makes the tag with
  the address of the signing key as the tagger's, so that GitHub shows
  the tag as verified.
- The public key, `GPG-KEY-wiktionary-reader.asc`, was exported again.
  The key is the same one, and the earlier signatures are still valid.

## 1.5 — 2026-12-01

- The app is also in my own F-Droid repository,
  `https://nivaca.codeberg.page/fdroid/repo`: `tools/release.py` puts each
  new APK there and publishes it, with the notes for the stores, which
  `tools/store_notes.py` now writes from this changelog. The README has an
  Installing section: the releases, Obtainium and that repository.
- The source and the releases are on GitHub only; the Codeberg repository
  is no longer kept up to date (the F-Droid repository stays where it is).
- The icon of the store changed in one transparent pixel, which is not
  seen, so that F-Droid clients fetch it again.
- `tools/release.py` adds to a release already made the files it lacks, if
  those it has are the ones in `dist/`.
- Each release's source is deposited on Zenodo: `tools/zenodo.py` collects
  the tree of the tag, signed, with `SHA256SUMS` and the public key, and
  uploads it.
- `tools/zenodo.py`: the description of the deposit is now the whole README
  of the tag, in HTML. The draft also gets the contributor (the project
  leader), the languages, the copyright, the repository on GitHub, the
  programming language and the development status, these last through
  Zenodo's records API (its deposit API does not take them). The token can
  be kept in the desktop keyring
  (`secret-tool store --label="Zenodo token" service zenodo`) instead of
  `$ZENODO_TOKEN`; `tools/zenodo.py check-token` says whether there is one.
- `tools/zenodo.py`: the description of the deposit leaves out the line
  that points to the README in other languages and the Screenshots section,
  whose images Zenodo does not show.
- `tools/release.py` now publishes each release on Zenodo
  (`tools/zenodo.py upload --publish`), instead of leaving a draft;
  `--zenodo-draft` still leaves one. `tools/zenodo.py publish` publishes a
  draft already there (by default the one waiting with the project's title).

## 1.4 — 2026-11-23

- Each release also carries `SHA256SUMS`, with the SHA-256 of the APK,
  and its OpenPGP signature `SHA256SUMS.asc`. Before publishing,
  `tools/release.py` checks every signature and the signed tag with only
  the public key, as a user would, and stops if one fails.

## 1.3 — 2026-11-22

- `tools/release.py` publishes a version in one command: it raises the
  version, commits, signs the tag, builds the APK from it and makes the
  releases on GitHub and Codeberg, with the notes of this changelog. The
  notes say how to get each new version by itself with Obtainium.

## 1.2 — 2026-11-21

Changes to the interface, after the window of py-wk:

- A bar at the bottom with Back, Forward, Contents and Find in page.
  Forward history, as in a browser; a long touch on Back lists the
  recent words.
- Contents: the languages of the page and their sections; touching one
  goes there, and opens it if it was hidden or closed.
- Find in page, with the count of matches and the previous and next one.
- Quotations and Tables in the menu, switched on and off at once,
  without loading the page again.
- Selecting text in an entry gives "Look up" in the menu of the
  selection.
- Recent words, in the menu and on the first page.
- Settings… in one dialog: languages, quotations, tables, whether
  Translations start closed, suggestions while typing, text size, theme
  (system, light or dark, from Android 12), and the buttons to delete
  saved pages and to forget the recent words.
- The APK in `dist/` is also signed with OpenPGP (`.apk.asc`), with the
  key of py-wk, whose public half is `GPG-KEY-wiktionary-reader.asc`;
  the releases carry both.

## 1.1 — 2026-11-21

- The app is now called Wiktionary Reader (it was wk).
- The About dialog, the first page of the app, the READMEs and the
  description for F-Droid say that the author has no association with
  Wiktionary, Wikipedia or the Wikimedia Foundation.
- The signed APK in `dist/` is now `wiktionary-reader-VERSION.apk`.

## 1.0 — 2026-11-21

- First version: a search box with suggestions from Wiktionary, and the
  whole entry in a WebView, with a stylesheet and a script of its own.
- A bar with the languages of the page; preferred languages first, and
  the others hidden if wanted (Languages…).
- Section titles that open and close (Translations start closed), and
  wide tables that scroll sideways.
- Links to entries open in the app, at their language; history with Back.
- Light and dark mode, with Wiktionary's palette for the tables.
- Lookup from other apps: selected text, shared text and Wiktionary links.
- Pages kept for a week; text size; English and Spanish interface.
