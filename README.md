# Homer

A reader for the Iliad, the Odyssey and the thirty-three Homeric Hymns in Greek, with canonical line numbers and word lookups.

Served at https://rookie2401.github.io/homer/

This repository holds only the built site. The source is in the go-v0 repository (`packages/homer`, an edition of the shared Biblia reader).

## Sources and licences

- **Greek text:** Perseus Digital Library, [PerseusDL/canonical-greekLit](https://github.com/PerseusDL/canonical-greekLit) at commit `cc8a039fd0cecbf2d03738b8bf013f0335595303`, licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The editions and files used are listed in [`data/SOURCES.json`](data/SOURCES.json); the licence text is in [`data/LICENSE-CC-BY-SA-4.0.md`](data/LICENSE-CC-BY-SA-4.0.md).
- **Changes made:** the Perseus TEI XML was converted to JSON for this reader; where the source records a correction, the corrected reading is shown; editorial notes and markup are not displayed. The converted text is offered under the same licence, CC BY-SA 4.0. These changes are not endorsed by Perseus.
- **Word forms and tables:** Ancient and Modern Greek entries from Wiktionary contributors, via [kaikki.org](https://kaikki.org/), rearranged into sharded JSON and offered under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Koine forms:** [MorphGNT: SBLGNT Edition](https://github.com/morphgnt/sblgnt) (morphology [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/); SBLGNT text CC BY 4.0), grouped into a compact index, with glosses from the public-domain Dodson, Abbott-Smith and Strong's lexicons.
- **Fonts:** EB Garamond and Frank Ruhl Libre, SIL Open Font License 1.1; see [`fonts/FONTS.md`](fonts/FONTS.md) and the licence files beside it.

The same notices are shown in the app under Sources.
