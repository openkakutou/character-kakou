# CLAUDE.md — character-kakou

Kakou, an original character. See `README.md` for the files; the tools and the rules of drawing are in the sibling `character-maker`.

- **Language:** everything in the repository is written in English.
- **Compatibility (MUST):** loads and plays in Ikemen GO v1.0.0, checked in the real program before a version is tagged.
- `kakou/kakou.sff` and `kakou/kakou.air` are made, never edited: change `source/`, then run the chain of `character-maker`.
- `doc/sheets` and `doc/animations` are made too: run `sheets.py` and `gifs` again whenever a picture, a time or an action changes, before the commit.
- The numbers of `source/numbers.json` stay fixed: the user names pictures by them.
- A version is tagged with its `CHANGELOG.md` section; the game takes a version, never the head.
