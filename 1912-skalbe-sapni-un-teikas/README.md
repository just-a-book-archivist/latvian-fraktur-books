# Kārlis Skalbe: *Sapņi un teikas. Dzejoļi* (1912)

*Latviski:* Kārļa Skalbes dzejoļu krājums „Sapņi un teikas“, diplomātiska transkripcija vecajā
rakstībā. Pirmā un otrā korektūra ir pabeigtas:
visi 5263 vārdi un visas 1229 rindas ir salīdzinātas ar skenējumu.

Poems by Kārlis Skalbe (1879–1945), "Dreams and legends".

| | |
|---|---|
| Title page | `Karła Ꞩkalbes / Ꞩapꞥi un teikas / Dſejołi / Peterburgâ / A. Gulbja apgahdibâ` |
| Published | Pēterburga (St Petersburg): A. Gulbis, no year printed; [1912]. Series „Uniwerſala Biblioteka“, no. 85/86 (series list, p. 85). |
| Printed | Grahmatu drukatawa „Hanſa“, Riga |
| Contents | p. 3 `Seedi un ꞩneegs` (Flowers and snow), poems; p. 69 `Teikas` (Legends), ballads and legends, to p. 81. |
| Language | Latvian, old orthography, Fraktur. |
| Source | University of Toronto copy, scanned by the Internet Archive: <https://archive.org/details/sapiunteikasdzej00skaluoft/> |

## State

**Revision rev02** (25 December 2026): 41 words corrected on 25 pages, each decided at the scan:
19 accents (14 that the text had lost or had with the wrong sign, `naktî` twice, `gaiꞩmâ`,
`iſmiꞩìs`; five that are not in the print, `ka` for `kà` three times), 17 strokes (`ꞩmarſcho` for
`ꞩmarꞩcho` four times, `tahłàm` for `tahlàm` three times, `ꞩiltàm` twice) and five words with a letter
wrong or too many (`Uſ` for `Uſe`, `runzis` for `erunzis`, `ꞩkumju` for `ꞩtumju`, `Wehjꞩch`, `paꞩakâ`).
Found by reading the whole book with two more OCR models and looking at the scan where they differed from
the text. Every place is listed in [`CORRECTIONS.md`](CORRECTIONS.md).

**Revision rev01** (2 December 2026): 23 places corrected since the first release, each decided
at the scan. 21 words, mostly strokes and accents (`dwehꞩeli` for `dwehꞩełi` four times,
`mehneſtiꞥꞩch` for `mehneſtiꞥſch`), three misread letters (`Peleks`, `Ꞩkaiſtas`, `rudeꞥa`) and
one real `f` (`fabrikâ`, p. 65); two punctuation marks (pp. 62, 75). Found by measuring on the
scan and by comparing the word forms with the other Skalbe volumes.

**Second proofreading complete** (24 October 2026): all 1,229 printed lines compared with their
image on the scan, for punctuation, line breaks, stanza breaks and lost or doubled lines. On the
way about 45 words were corrected (mostly strokes and accents the first pass had missed;
`ꞩkuhpſtit` had been read with a `y`, `feja` "fairy" with a long `ſ`, and `debeꞩîs` had been split
into three pieces) and about 25 places of punctuation, most of them `...` that the OCR had read
as `..` or `.`. Before that, 27 words were checked against the same words in the other Skalbe
volumes and corrected at the image (e.g. `ꞩapꞥo` for `ꞩapno`).

**First proofreading complete** (10 October 2026): every word compared with its image on the
scan and confirmed or corrected; every stroke and accent decided at the image.

The printed **cover** is in `transcription/cover.txt`, checked at the scan (24 October 2026); the
series number at its left edge, of which a library strip leaves only `86` to see, is not reproduced.
Not included: the series list and the publisher's advertisements (pp. 85–86).

## PDFs and plain text

Typeset versions of the corrected text are attached to the release
[`sapni-rev02`](https://github.com/just-a-book-archivist/latvian-fraktur-books/releases/tag/sapni-rev02)
and on the Internet Archive: <https://archive.org/details/skalbe-1912-sapni-un-teikas-edition>.
The earlier releases, [`sapni-2-lesung`](https://github.com/just-a-book-archivist/latvian-fraktur-books/releases/tag/sapni-2-lesung)
(24 October 2026) and [`sapni-rev01`](https://github.com/just-a-book-archivist/latvian-fraktur-books/releases/tag/sapni-rev01)
(2 December 2026), stay as they were. A reading version (the poems
set anew, every line of verse on a line of its own, a table of contents at the end) and a
diplomatic version (page by page, line by line), each in roman type and in Fraktur, as PDF/A,
and both as plain text. In the Fraktur PDFs the stroked letters are drawn over their base
letter, so their text layer holds the base letter (`ſ` for `ꞩ`).

The repository as it stood at each release is archived on Zenodo. Citable, newest first:
rev02 as [doi:10.5281/zenodo.25625352](https://doi.org/10.5281/zenodo.25625352), rev01 as
[doi:10.5281/zenodo.24758609](https://doi.org/10.5281/zenodo.24758609), the first release as
[doi:10.5281/zenodo.23623980](https://doi.org/10.5281/zenodo.23623980).

## Layout of the files

The general rules are in [`../EDITORIAL_GUIDELINES.md`](../EDITORIAL_GUIDELINES.md). In this
book:

- **One line of verse per line.** The first line of each stanza is indented by four spaces, as
  in the print; the other lines have no indent. A stanza that runs on from the previous page
  starts without indent.
- **Stanzas** are separated by a blank line.
- **Poem titles** on a line of their own with a blank line before and after. Titles of several
  lines, numbers over parts of a poem (`I`, `II` …) and dedications in brackets stay together as
  one block. Bold type is not marked.
- **Untitled poems** begin with three asterisks, written `* * *`, followed by a blank line.
- **Place and year** under a poem (p. 10) on a line of their own, after a blank line.

## The scans

`pages.tsv` gives the image for every printed page: page *p* is image *p* + 6 of the Internet
Archive's JPEG 2000 set (`sapiunteikasdzej00skaluoft_jp2.zip`), e.g. p. 7 =
`sapiunteikasdzej00skaluoft_0013.jp2`.
