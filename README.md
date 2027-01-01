# Animal sounds and first words in many languages

How 10 animals sound in 50 languages and 30 first words (fruit, colors, parts of the body) in 50 languages. Every row has two independent sources with links and the day they were checked.

- `data/animal-sounds.csv` and `.json`: 464 rows, 50 languages
- `data/first-words.csv` and `.json`: 1,536 rows, 50 languages

## Example

| Animal | Language | Sound | Latin |
| --- | --- | --- | --- |
| rooster | French | cocorico |  |
| dog | Japanese | ワンワン | wan wan |
| cat | Russian | мяу | myau |
| frog | German | quak |  |

## How the rows were checked

1. For each word we opened the entry in dictionaries, or in Unicode CLDR, the open list of names used by phones and computers.
2. A row is here only when two independent sources give the word with that meaning. In 25 animal rows, a dictionary gives a longer form or a verb built on the same sound, and the note says so. Two dictionaries from one publisher count as one source, and two editions of Wiktionary do too.
3. The rows rest only on sites that allow programs, and on old printed dictionaries scanned by the Internet Archive.
4. We don’t use machine translators, search results or AI answers as sources.

## Limits, please read

- People who have spoken these languages since childhood haven’t checked the tables yet.
- The work was done with AI tools that opened the sources and compared the entries.
- Some sources are dictionaries printed before 1940, so a few words may sound old-fashioned.
- Not every animal has an imitation in every language. When the dictionaries give only a verb or a name for the sound, like English *neigh*, the note says so. That is the case in 222 of the 464 animal rows.
- Missing pairs are missing because we don’t have two sources yet, not because the word doesn’t exist.

## Columns

**Animal sounds**

| Column | What it holds |
| --- | --- |
| `animal` | the animal, in English |
| `language` | language code; Spanish, Portuguese and Chinese have two versions |
| `language_name` | name of the language in English |
| `variant` | 1 for the first form, 2 and more for other words or forms we confirmed |
| `sound` | the sound, or the word for it, in the usual script |
| `latin` | reading in Latin letters for other scripts |
| `source_1` | link to the first source |
| `source_1_name` | name of the first source |
| `source_2` | link to the second source, or an old book with its year and a link to the scan |
| `source_2_name` | name of the second source |
| `status` | always “verified” in this release: two independent sources |
| `checked_on` | day we opened the sources (YYYY-MM-DD) |
| `note` | for example, that the word is a verb and not an imitation |

**First words**

| Column | What it holds |
| --- | --- |
| `set` | fruit, color or body |
| `item` | the thing, in English (orange-color is the color, orange is the fruit) |
| `language` | language code; Spanish, Portuguese and Chinese have two versions |
| `language_name` | name of the language in English |
| `variant` | 1 for the first form, 2 and more for other words or forms we confirmed |
| `word` | the word in the usual script |
| `latin` | reading in Latin letters for other scripts |
| `source_1` | link to the first source |
| `source_1_name` | name of the first source |
| `source_2` | link to the second source, or an old book with its year and a link to the scan |
| `source_2_name` | name of the second source |
| `status` | always “verified” in this release: two independent sources |
| `checked_on` | day we opened the sources (YYYY-MM-DD) |
| `note` | for example, that the same word can also mean the whole arm |

## License

[Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0). Credit Woomimoo, say what you changed, and share your version the same way. The license covers only the tables of words. The Woomimoo name, characters, pictures, songs, texts and logo are not covered.

We chose the words and arranged them in the table ourselves. These sources share their work under open licenses: [Wiktionary](https://www.wiktionary.org/), written by volunteers ([CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)); [CC-CEDICT](https://cc-cedict.org/wiki/) ([CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)); [Bokmålsordboka](https://ordbokene.no/) by the Language Council of Norway and the University of Bergen ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)); JMdict by the Electronic Dictionary Research and Development Group, read on [Jisho](https://jisho.org/about) ([the group’s own license](http://www.edrdg.org/edrdg/licence.html)); [Korean Basic Dictionary](https://krdict.korean.go.kr/) by the National Institute of Korean Language ([CC BY-SA 2.0 KR](https://creativecommons.org/licenses/by-sa/2.0/kr/)); [Alar](https://alar.ink/p/about) by V. Krishna (ODbL); [Tra từ](http://tratu.soha.vn/) (CC BY-SA); [Unicode CLDR](https://cldr.unicode.org/), © Unicode, Inc. ([Unicode License v3](https://www.unicode.org/license.txt)). The other dictionaries are named as the place where you can check the word. We don’t copy their definitions.

1,772 rows use Wiktionary and 929 rows use Unicode CLDR. The link to each entry is in the row.

## How to cite

Woomimoo (2027). Animal sounds and first words in many languages (version 1.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25873973

The pages made from these tables: [woomimoo.club/animal-sounds](https://woomimoo.club/animal-sounds) and [woomimoo.club/first-words](https://woomimoo.club/first-words). Found a mistake? Write to contact@woomimoo.club.
