# Kārlis Skalbe: *Kā es braucu Ziemeļmeitas lūkoties* (1911)

*Latviski:* Kārļa Skalbes pasaka „Kā es braucu Ziemeļmeitas lūkoties“, diplomātiska transkripcija
vecajā rakstībā. Pirmā un otrā korektūra ir pabeigtas:
visi 6873 vārdi un visas 1082 rindas ir salīdzinātas ar skenējumu.

A literary fairy tale in prose by Kārlis Skalbe (1879–1945), "How I went to woo the Northern
Maiden".

| | |
|---|---|
| Title page | `K. Ꞩkalbes / Kà es brauzu Seemeł- / meitas luhkotees / Peterburgâ / A. Gulbja apgahdibâ` |
| Published | Pēterburga (St Petersburg): A. Gulbis, no year printed; [1911]. Series „Uniwerſalà Biblioteka“. |
| Printed | Grahmatu drukatawa „Hanſa“, Riga |
| Contents | p. 1 title, p. 2 imprint, text pp. 3–38. |
| Language | Latvian, old orthography, Fraktur. |
| Source | University of Toronto copy, scanned by the Internet Archive: <https://archive.org/details/kaesbraucuzeemel00skaluoft/> |

The print spells the title `brauzu`; the folder name follows the modern *braucu*.

## State

**Second proofreading complete** (21 October 2026): all 1,082 printed lines compared with their
image on the scan, for punctuation, hyphens, line breaks, paragraph indents and lost or doubled
lines. On the way about 100 words were corrected (mostly strokes and accents the first pass had
missed, and 35 words where the OCR had read the Fraktur `U` as `A`) and about 100 places of
punctuation and hyphens; specks that the OCR had read as letters or digits were removed.

**First proofreading complete** (8 October 2026): every word compared with its image on the
scan and confirmed or corrected; every stroke and accent decided at the image.

The printed **cover** is in `transcription/cover.txt`, checked at the scan (21 October 2026).
Not included: the series list and the publisher's advertisements (pp. 41–42).

## PDFs and plain text

**Revision rev02** (23 December 2026): 48 words corrected on 22 pages, each decided at the scan:
29 accents (20 that the text had lost or had with the wrong sign, `debeꞩîs` three times, `azîs`, `ꞩmiltîs`; nine that are
not in the print, `wiꞥam` for `wiꞥàm` six times), 14 strokes (`ꞩołeem`, `baꞧ`, `ſchaineem`), one word with both
(`kuſteꞩchanàs`), and four words with a letter wrong, lost or too many (`ꞩkaidri`, `iſjautat`, `bij`, `paꞩkatijàs`). Found by measuring the accents on the scan and by reading the whole book with two more OCR
models. One word stays open: `puhpoli` (p. 29) may have a stroke through the `l`; it is too faint on the
scan to decide, and the word stays without it.

**Revision rev01** (3 December 2026): 32 places corrected since the first release, each decided
at the scan. 29 words, mostly strokes and accents (`łoti` for `koti` twice, `eeꞩpłahwis` for
`eeꞩplahwis` twice, `krekliꞥâ`, `krehꞩlâ`), five misread letters (`kà`, `akmeꞥeem`, `atkal`,
`ꞩkata`, `zilweks`) and one real `f` (`ꞡiftigi`, p. 20); three punctuation marks (pp. 9, 17,
27). Found by measuring on the scan and by comparing the word forms with the other Skalbe
volumes. Every place is listed in [`CORRECTIONS.md`](CORRECTIONS.md).

Typeset versions of the corrected text are attached to the release
[`ziemelmeitas-rev02`](https://github.com/just-a-book-archivist/latvian-fraktur-books/releases/tag/ziemelmeitas-rev02)
and on the Internet Archive: <https://archive.org/details/skalbe-1911-ka-es-braucu-ziemelmeitas-lukoties-edition>.
The earlier releases, [`ziemelmeitas-2-lesung`](https://github.com/just-a-book-archivist/latvian-fraktur-books/releases/tag/ziemelmeitas-2-lesung)
(22 October 2026) and [`ziemelmeitas-rev01`](https://github.com/just-a-book-archivist/latvian-fraktur-books/releases/tag/ziemelmeitas-rev01)
(3 December 2026), stay as they were. A reading version (paragraphs,
line-end hyphens resolved) and a diplomatic version (page by page, line by line), each in roman
type and in Fraktur, as PDF/A, and both as plain text. In the Fraktur PDFs the stroked letters
are drawn over their base letter, so their text layer holds the base letter (`ſ` for `ꞩ`).

The repository as it stood at the release of rev02 is archived on Zenodo, citable as
[doi:10.5281/zenodo.25578805](https://doi.org/10.5281/zenodo.25578805); the first release stays
citable as [doi:10.5281/zenodo.23572163](https://doi.org/10.5281/zenodo.23572163). Zenodo did not archive the
release of rev01 separately, so rev01 has no DOI of its own; its text is contained in the
snapshot of the whole repository of 19 December 2026,
[doi:10.5281/zenodo.25416532](https://doi.org/10.5281/zenodo.25416532) (listed there under the
release `kara-gleznas-2-lesung`).

## Layout of the files

The general rules are in [`../EDITORIAL_GUIDELINES.md`](../EDITORIAL_GUIDELINES.md). In this
book:

- **Paragraphs** begin with four spaces, after a blank line.
- **Verse** within the prose: one line of verse per line, eight spaces indent, a blank line before
  and after.
- **Section break:** the three asterisks of the print (two above, one below in the middle) are
  written as two lines, `*   *` and `  *`, with a blank line before and after.

## The scans

`pages.tsv` gives the image for every printed page: page *p* is image *p* + 8 of the Internet
Archive's JPEG 2000 set (`kaesbraucuzeemel00skaluoft_jp2.zip`), e.g. p. 4 =
`kaesbraucuzeemel00skaluoft_0012.jp2`.
