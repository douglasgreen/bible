# Translating Names

## Purpose

Translate English biblical text to Esperanto with 100% consistency for proper names, place names,
and the divine name, using standard Esperanto orthography (one sound per letter) and the naming
conventions below.

## When to Use

- Translating any verse/pericope/book EN -> EO
- Normalizing drafts or building `glossary.json`
- QA for `Javeo`, `s/z`, `-ujo/-io`, capitalization, and accusative handling

## Workflow

### 1. Classify

`PERSON_MALE` / `PERSON_FEMALE` / `PLACE` / `PEOPLE_GROUP` / `DIVINE_NAME`. Look up Hebrew/Greek
IPA. Prefer established Esperanto biblical forms; the rules below resolve uncertain cases.

### 2. Personal Names

**2.1 Vowel endings preserved:** If the source form ends in `-a, -i, -e, -u` and the name is not
routinely made into an adjective or verb, keep that vowel. Do NOT force `-o`: `Jehuda` (the
person), `Elija`, `Levi`, `Joŝua`.

**2.2 Consonant endings gendered:** Only consonant-final names add a vowel:

- male `+o`: `Johano`, `Davido`, `Simono`, `Arono`
- female `+a`: `Elizabeta`, `Tamara` (from `Tamar` + `-a`)

**2.3 Do not cross-correct:** Never add a gendered ending to a name that already ends in a vowel:
`*Jonao` (from `Jona`), `*Noao` (from `Noa`). Keep the original vowel even when the name's gender
suggests a different ending.

**2.4 Accusative `-n` on any vowel:** Add `-n` directly to a vowel-final name: `Javeo` ->
`Javeon`, `Elizabeta` -> `Elizabetan`, `Maria` -> `Marian`, `Johano` -> `Johanon`. For an
established consonant-final name left unchanged, add `-on`: `Abraham` -> `Abrahamon`.

### 3. Yahweh

Use `Javeo` for the divine name (YHWH). Do not use the bare transliterations `Jave`/`Jahve` or
the hybrid `Jehova`, and do not replace the name with `la Eternulo` when the Hebrew text has YHWH.
`Jehova` is a hybrid: the consonants of YHWH (JHVH) combined with the vowel signs of `Adonai`
(a-o-a, adapted to e-o-a), giving `Yᵉhôvâh`; it is not the original pronunciation.

- Nominative: `Javeo`
- Accusative: `Javeon`

```text
EN: Yahweh said to Moses
EO: Javeo diris al Moseo
WRONG: Jehova diris al Moseo / La Eternulo diris al Moseo
```

### 4. Place Names

| Base Type                      | Suffix                     | Example                                      |
| ------------------------------ | -------------------------- | -------------------------------------------- |
| Root is ethnonym, not toponym  | `-ujo` (land of a people)  | `judo` -> `Judujo`, `hispano` -> `Hispanujo` |
| Root is toponym in Latin `-ia` | `-io`                      | `Egiptio`, `Babilonio`, `Asirio`             |
| Simple consonant-final toponym | `+o`                       | `Sinajo` (from `Sinaj`), `Karmelo`           |
| Compound `Bet-, Beer-`         | First element no `-o`      | `Bet-Leĥem`, `Beer-Ŝeba`                     |

**4.1** The Greek nominative `-s` is dropped and the Esperanto ending added: `Mōusēs` -> `Moseo`,
`Iēsous` -> `Jesuo`. Do not drop other final consonants mechanically.

**4.2** Adjectives from place names replace `-io` with `-a` and are lowercase: `Egiptio` ->
`egipta`; `Babilonio` -> `babilona`. It is not enough to drop `-i-`.

### 5. Capitalization

- Proper names of persons, places, and the divine name: capitalized: `Egiptio`, `Judujo`, `Javeo`.
- Ethnonyms and people-group nouns are common nouns: lowercase: `judo`, `hebreo`, `ĥaldeo`,
  `fariseo`, `filiŝto`, `levido`.
- Adjectives derived from proper names or ethnonyms: lowercase: `egipta`, `juda`, `babilona`,
  `hebrea`.
- Capitalize the first word of a sentence as usual.

### 6. Transliteration

`s` = /s/, `z` = /z/, `ŝ` = /ʃ/, `ĵ` = /ʒ/, `c` = /t͡s/, `ĥ` = /x/.

Never use `s` for /z/; use `z` only for /z/. Use `c` for Hebrew ṣadi /ts/ and `ĥ` for ḥet /x/.
Do not use `x` for `ĥ`; `x` is not an Esperanto letter.

## Example Names

Consolidated glossary, sorted alphabetically and grouped by base name.

| Esperanto       | English                   | Notes                                                                                                  |
| --------------- | ------------------------- | ------------------------------------------------------------------------------------------------------ |
| `Abrahamo`      | Abraham                   | consonant `m` + `-o` male (2.2)                                                                        |
| `Abramo`        | Abram                     | consonant `m` + `-o` (2.2)                                                                             |
| `Aĥabo`         | Ahab                      | `ĥ` = /x/ (Hebrew ḥet), `b` + `-o` (2.2)                                                               |
| `Aarono`        | Aaron                     | `n` + `-o` (2.2)                                                                                       |
| `Asirio`        | Assyria                   | Latin `-ia` -> `-io` (rule 4)                                                                          |
| `Baalo`         | Baal                      | `l` + `-o` (2.2); both vowels of Hebrew `Baʿal` are retained                                           |
| `Babelo`        | Babel (Hebrew city)       | `l` + `-o` simple toponym (rule 4)                                                                     |
| `babilona`      | Babylonian                | adj lowercase: `Babilonio` -> `babilona` (4.2)                                                         |
| `Babilonio`     | Babylonia (empire/region) | Latin `-ia` -> `-io` (rule 4)                                                                          |
| `Babilono`      | Babylon (capital city)    | `n` + `-o` simple toponym (rule 4)                                                                     |
| `Baruĥo`        | Baruch                    | `ĥ` = /x/ (Hebrew ḥet), consonant + `-o` (2.2)                                                         |
| `Belŝacaro`     | Belshazzar                | `c` = /ts/ for Hebrew ṣadi; `r` + `-o` (2.2); not `*Belŝazaro`                                         |
| `Benjameno`     | Benjamin                  | `n` + `-o` (2.2)                                                                                       |
| `Bet`           | Beth; house               | first element of compound, no `-o` (rule 4): `Bet-Leĥem`                                               |
| `Bet-Leĥem`     | Bethlehem                 | compound: `Bet` without `-o`; `ĥ` = /x/; not `*Bet-Lehxem` (`x` is not Esperanto)                     |
| `betleĥema`     | Bethlehemite (adj)        | proper adjective lowercase; hyphen dropped in derivation (rule 5)                                      |
| `Cebaoto`       | Sabaoth; of Armies        | `c` = /ts/ for Hebrew ṣadi; `t` + `-o` (2.2)                                                           |
| `Ciono`         | Zion                      | `c` = /ts/ for Hebrew ṣadi; simple toponym + `-o` (rule 4)                                             |
| `Danielo`       | Daniel                    | `l` + `-o` (2.2)                                                                                       |
| `Davido`        | David                     | `d` + `-o` (2.2)                                                                                       |
| `Edomo`         | Edom                      | `m` + `-o` (2.2)                                                                                       |
| `Efraimo`       | Ephraim                   | `m` + `-o` (2.2)                                                                                       |
| `egipta`        | Egyptian                  | adj lowercase: `Egiptio` -> `egipta` (4.2)                                                             |
| `Egiptio`       | Egypt                     | Latin `-ia` -> `-io` (rule 4)                                                                          |
| `Eleazaro`      | Eleazar                   | `r` + `-o` (2.2)                                                                                       |
| `Elija`         | Elijah                    | ends in `-a`; do not force `-o` (2.1)                                                                  |
| `Estera`        | Esther                    | consonant `r` female + `-a` (2.2)                                                                      |
| `Ezra`          | Ezra                      | vowel `-a` kept (2.1); not `*Ezro`                                                                     |
| `fariseo`       | Pharisee                  | common noun, lowercase; `ph` -> `f`, `/s/` -> `s` (rule 6)                                             |
| `Fenicio`       | Phoenicia                 | Latin `-ia` -> `-io`; `ph` -> `f`, `oe` -> `e`; not `*Finicio`                                         |
| `filiŝto`       | Philistine                | common noun, lowercase; `ŝ` = /ʃ/ (Hebrew shin); plural `filiŝtoj`                                      |
| `Galileo`       | Galilee                   | already ends in `-o`, not `*Galileio`                                                                  |
| `Gileado`       | Gilead                    | `d` + `-o` (2.2)                                                                                       |
| `Hamano`        | Haman                     | `n` + `-o` (2.2)                                                                                       |
| `hebrea`        | Hebrew (adj)              | derived adjective, lowercase (rule 5)                                                                  |
| `hebreo`        | Hebrew (noun)             | common noun, lowercase (rule 5; cf. `judo`)                                                            |
| `Hispanujo`     | Spain                     | `-ujo`: base `hispano` = person, not place (rule 4)                                                    |
| `ĥaldeano`      | Chaldean                  | common noun, lowercase; `ĥ` = /x/; `-ano` person                                                       |
| `ĥaldeo`        | Chaldee                   | common noun, lowercase; synonym of `ĥaldeano`; `ĥ` = /x/                                               |
| `Isaako`        | Isaac                     | `k` + `-o` (2.2)                                                                                       |
| `Izraelo`       | Israel (biblical)         | `l` + `-o` (2.2); the modern state is `Israelo`                                                        |
| `Jakobo`        | Jacob                     | `b` + `-o` (2.2)                                                                                       |
| `Javeo`         | Yahweh                    | standard Esperanto form; not `Jave`/`Jahve`/`Jehova` or `la Eternulo` (rule 3); acc. `Javeon`         |
| `Jehoŝafato`    | Jehoshaphat               | `ŝ` = /ʃ/, `t` + `-o` (2.2)                                                                            |
| `Jehuda`        | Judah (person/tribe)      | keep `-a` (2.1); cf. `judo` (Jew), `juda` (Jewish)                                                     |
| `Jeremia`       | Jeremiah                  | ends in `-a`; do not force `-o` (2.1)                                                                  |
| `Jeroboamo`     | Jeroboam                  | `m` + `-o` (2.2)                                                                                       |
| `Jerusalemo`    | Jerusalem                 | `m` + `-o` (2.2)                                                                                       |
| `Jesaja`        | Isaiah                    | ends in `-a` male; do not force `-o` (2.1)                                                             |
| `Jesuo`         | Jesus                     | drop final `-s` (4.1); acc. `Jesuon`                                                                   |
| `Joabo`         | Joab                      | `b` + `-o` (2.2)                                                                                       |
| `Johano`        | John                      | Greek nominative final `-s` dropped (cf. 4.1), `n` + `-o` (2.2)                                        |
| `Jonatano`      | Jonathan                  | `n` + `-o` (2.2)                                                                                       |
| `Jordano`       | Jordan (river & region)   | `n` + `-o` (2.2); disambiguate by `rivero Jordano`                                                     |
| `Joŝua`         | Joshua                    | ends in `-a` male; `ŝ` = /ʃ/ (2.1)                                                                     |
| `Jozefo`        | Joseph                    | `f` + `-o` (2.2)                                                                                       |
| `juda`          | Jewish                    | adj lowercase: `judo` -> `juda` (rule 5)                                                               |
| `Judita`        | Judith                    | consonant `t` female + `-a` (2.2)                                                                      |
| `judo`          | Jew                       | common noun, lowercase (rule 5)                                                                        |
| `Judujo`        | Judea                     | `-ujo`: base `judo` = people, not place (rule 4); cf. Luko 1:5                                          |
| `Kanaano`       | Canaan                    | `n` + `-o` (2.2)                                                                                       |
| `Kapernaumo`    | Capernaum                 | `m` + `-o` (2.2)                                                                                       |
| `levido`        | Levite                    | common noun, lowercase; `Levi` + `-ido` descendant                                                     |
| `Manase`        | Manasseh                  | Greek `Manassēs` -> drop final `-s` (4.1); keep `-e`, not `*Manaseo`; the preface uses `Manase`        |
| `Maria`         | Mary                      | vowel `-a` female kept (2.1)                                                                           |
| `Mateo`         | Matthew                   | from Latin `Matthaeus`; `th` -> `t`, final `-o` (2.2)                                                  |
| `Miriama`       | Miriam                    | consonant `m` female + `-a` (2.2, cf. `Tamara`); acc. `Miriaman`                                       |
| `Moabo`         | Moab                      | `b` + `-o` (2.2)                                                                                       |
| `Moseo`         | Moses                     | drop final `-s` (4.1)                                                                                  |
| `Naamano`       | Naaman                    | `n` + `-o` (2.2)                                                                                       |
| `Nazareto`      | Nazareth                  | `t` + `-o` (2.2)                                                                                       |
| `Nebukadnecaro` | Nebuchadnezzar            | `r` + `-o`; `c` = /ts/ (2.2, rule 6)                                                                   |
| `Noa`           | Noah                      | Hebrew `Noaḥ`; final `ḥ` not represented; keep `-a`, not `*Noao` (2.3)                                 |
| `Pereco`        | Perez (Peretz)            | `c` = /ts/ for Hebrew ṣadi (rule 6)                                                                    |
| `Rebeka`        | Rebecca                   | vowel `-a` female kept (2.1)                                                                           |
| `Ruta`          | Ruth                      | from Hebrew `Rut`; consonant `t` female + `-a` (2.2, cf. `Tamara`)                                     |
| `Salomono`      | Solomon                   | `n` + `-o` (2.2)                                                                                       |
| `Samario`       | Samaria                   | Latin `-ia` -> `-io` (rule 4)                                                                          |
| `Samuelo`       | Samuel                    | `l` + `-o` (2.2)                                                                                       |
| `Saŭlo`         | Saul                      | `ŭ` = /w/, `l` + `-o` (2.2)                                                                            |
| `Simono`        | Simon                     | `n` + `-o` (2.2)                                                                                       |
| `Sinajo`        | Sinai                     | from `Sinaj` + `-o`; simple toponym (rule 4)                                                           |
| `Sirio`         | Syria                     | Latin `-ia` -> `-io`; `s` = /s/                                                                        |
| `Susana`        | Susanna; Susan            | vowel `-a` female kept (2.1)                                                                           |
| `Tamara`        | Tamar                     | consonant `r` female + `-a` (2.2)                                                                      |
| `Tobito`        | Tobit                     | consonant `t` + `-o` (2.2)                                                                             |
