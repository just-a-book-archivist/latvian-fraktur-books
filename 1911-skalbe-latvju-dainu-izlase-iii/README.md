# Kārlis Skalbe (ed.): *Latvju dainu izlase* III (1911)

*Latviski:* Kārļa Skalbes sakārtotās „Latvju dainu izlases“ III daļa „Dziesmas un jaunība“,
diplomātiska transkripcija vecajā rakstībā. Pirmā un otrā korektūra ir pabeigtas:
visi 6142 vārdi un visas 2198 rindas ir salīdzinātas ar skenējumu.

A selection of Latvian folk songs (*dainas*) made by the poet Kārlis Skalbe (1879–1945), volume
III, *Dſeeꞩmas un jauniba* (modern: *Dziesmas un jaunība*, "Songs and youth").

| | |
|---|---|
| Title page | `K. Ꞩkalbes / Latwju Daiꞥu / iſlaꞩe / III / Dſeeꞩmas un jauniba / Peterburgâ / A. Gulbja apgahdibâ` |
| Published | Pēterburga (St Petersburg): A. Gulbis, no year printed; [1911]. Series „Uniwerſalà Biblioteka“, no. 79. |
| Printed | Grahmatu drukatawa „Hanſa“, Riga |
| Contents | p. 3 half-title `I` / `Dſeeꞩmas par dſeedaꞩchanu` (songs about singing), songs pp. 5–22; p. 23 half-title `II` / `Jauniba` (youth), songs pp. 25–72. |
| Language | Latvian, old orthography, Fraktur; one song in roman type and Latgalian spelling (p. 40). |
| Source | University of Toronto copy, scanned by the Internet Archive: <https://archive.org/details/latvjudainuizlas00skaluoft/> |

## State

**Second proofreading complete** (25 October 2026): all 2,145 printed lines compared with their
image on the scan, for punctuation, line breaks, stanza breaks and lost or doubled lines. Over the
pass about 85 words were corrected, nearly all strokes and accents the first pass had missed
(`ꞥ` in the diminutive, `ꞣ`, `ł`); 17 words beginning with `U` had been read with `A`; a few words
had been misread (`labaki`, `Patihk`, `loka`, `runajot`) and three had lost their first letter.
The asterisk between songs is always a single `*` (three had been read as `.` or `*.`, corrected when the PDFs were set).
Afterwards (25 October 2026) the text was checked against the same words in the other Skalbe
volumes; one word was corrected at the image (`ꞩchꞣehres`, p. 27; the PDFs of the first release
still have `ꞩchkehres`, those of rev01 the right form). After the first release the text was reviewed
again (rev01, below).

**First proofreading complete** (4 October 2026): all 6,142 words compared with their image on
the scan and confirmed or corrected; every stroke and accent decided at the image.

The printed **cover** is in `transcription/cover.txt`, checked at the scan (25 October 2026); the
series number `79` at its left edge, half hidden under a library strip, is not reproduced.
Not included: the series list and the publisher's advertisements (pp. 73–74).

## PDFs and plain text

**Revision rev01** (22 December 2026). The first release ran many songs together: the OCR had lost 55 of
the asterisks between them, and nobody had noticed. They are back, and the reading version now has 408
songs instead of 312. Besides the asterisks this counts the 42 pages that begin with a new song, which the
print shows only by the indent of the first line (below). 27 words are corrected, found by a second OCR with another
model and by reading the word forms that no other volume has, each decided at the scan: lost or misread
letters (`Pretim` for `retim`, `Iſꞩkandini` for `Iſꞩtandini`, `Pahr` for `Gubr`), strokes (`ꞩchꞣelmi`,
`kaꞧâ`, `Wainadſiꞥa`) and accents (`Glabà`, `kalniꞥâ`). On p. 58 one line stood in the wrong song. Every
place is listed in [`CORRECTIONS.md`](CORRECTIONS.md).

Typeset versions of the corrected text are attached to the release
[`dainas-rev01`](https://github.com/just-a-book-archivist/latvian-fraktur-books/releases/tag/dainas-rev01)
and on the Internet Archive: <https://archive.org/details/skalbe-1911-latvju-dainu-izlase-iii-edition>.
The first release, [`dainas-2-lesung`](https://github.com/just-a-book-archivist/latvian-fraktur-books/releases/tag/dainas-2-lesung)
(25 October 2026), stays as it was. A reading version (the 408 songs set anew, every
line of verse on a line of its own, an asterisk between two songs, each song in one piece) and a
diplomatic version (page by page, line by line), each in roman type and in Fraktur, as PDF/A,
and both as plain text. In the Fraktur PDFs the stroked letters are drawn over their base
letter, so their text layer holds the base letter (`ſ` for `ꞩ`); the one song printed in roman
type (p. 40) stays in roman type there.

The repository as it stood at each release is archived on Zenodo, citable as
[doi:10.5281/zenodo.25541004](https://doi.org/10.5281/zenodo.25541004) (rev01); the first release stays citable as
[doi:10.5281/zenodo.23650147](https://doi.org/10.5281/zenodo.23650147).

## Layout of the files

The general rules are in [`../EDITORIAL_GUIDELINES.md`](../EDITORIAL_GUIDELINES.md). In this
book:

- **Verse without indent**, one line of verse per line. The print indents the first line of each song (all
  but two, pp. 48 and 54); this is not marked, the asterisk shows where a song begins. There are no
  blank lines within a song.
- **Songs** are separated by the asterisk the print sets between them, on a line of its own with a
  blank line before and after, so each daina stays a unit. At the top or foot of a page the print sets no
  asterisk. These 42 pages begin with a new song, as the indent of their first line shows:
  pp. 6, 7, 8, 9, 10, 11, 13, 14, 16, 17, 18, 20, 21, 27, 28, 30, 31, 32, 34, 35, 37, 39, 41, 43,
  44, 47, 48, 51, 52, 53, 55, 56, 57, 58, 60, 61, 64, 65, 67, 69, 70, 72.
  The reading version separates the songs there too.
- **Half-titles** (pp. 3 and 23) as printed, line by line.

## The scans

`pages.tsv` gives the image for every printed page: page *p* is image *p* + 4 of the Internet
Archive's JPEG 2000 set (`latvjudainuizlas00skaluoft_jp2.zip`), e.g. p. 9 =
`latvjudainuizlas00skaluoft_0013.jp2`.
