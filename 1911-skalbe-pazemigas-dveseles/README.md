# Kārlis Skalbe: *Pazemīgas dvēseles* (1911)

*Latviski:* Kārļa Skalbes četri stāsti „Pazemīgas dvēseles“, diplomātiska transkripcija vecajā
rakstībā. Pirmā un otrā korektūra ir pabeigtas:
visi 8792 vārdi un visas 1292 rindas ir salīdzinātas ar skenējumu.

Four stories in prose by Kārlis Skalbe (1879–1945), "Humble souls".

| | |
|---|---|
| Title page | `Karła Ꞩkalbes / Paſemigàs / dwehꞩeles / Peterburgâ, 1911 / A. Gulbja apgahdibâ` |
| Published | Pēterburga (St Petersburg): A. Gulbis, 1911. Series „Uniwerſala Biblioteka“, no. 9; price 10 kopecks (cover). |
| Printed | Grahmatu drukatawa „Baltika“, Sloka |
| Contents | I *Karała krahꞩnkuris* (pp. 3–19), II *Nabaga bramins* (pp. 21–27), III *Derwiꞩchs* (pp. 29–42), IV *Namiꞥꞩch ſem wihtoleem* (pp. 43–56); each with a half-title. |
| Language | Latvian, old orthography, Fraktur. |
| Source | University of Toronto copy (owner's stamp „Dr. A. DORITSCH“), scanned by the Internet Archive: <https://archive.org/details/pazemigasdwehsel00skaluoft/>. Pages 19, 24 and 25 and two lines of the cover from the National Library of Latvia's copy (see below). |

## State

**Revision rev01** (23 December 2026): 49 words on 31 pages corrected since the first release, each decided at the scan: 17 with a
wrong or an extra letter (ten of them a `t` where the print has `k`), 21 with a stroke lost or added, 11 with a wrong accent. The
cover gained two printed lines, the number in the series and the price (`Nr. 9`, `10 kap.`). See [`CORRECTIONS.md`](CORRECTIONS.md).

**Review before the release** (1 December 2026): 52 places corrected after a comparison of the
word forms with the other volumes and measurements on the scan, each decided at the image: 45
words (most often a worn `k` that had been read as `t`, and strokes and accents), three
punctuation marks and four paragraph indents on p. 39.

**Second proofreading complete** (17 October 2026): all 1,292 printed lines compared with their
image on the scan, for punctuation, hyphens, line breaks, paragraph indents and lost or doubled
lines. On the way 70 words were corrected (mostly strokes and accents the first pass had
missed) and 94 places of punctuation and hyphens; the first line of p. 23, lost when the text
was set up, was put back, and six lines of digits that the OCR had made of specks and asterisks
were removed.

**First proofreading complete** (13 October 2026): every word compared with its image on the
scan and confirmed or corrected; every stroke and accent decided at the image. Now 8,792 words.

**Cover** (17 October 2026): transcribed and checked at the image, in `transcription/cover.txt`.
Its lines 9 and 10 were added in rev01. The title page is p. 1.

## PDFs and plain text

Typeset versions of the corrected text are attached to the release
[`pazemigas-rev01`](https://github.com/just-a-book-archivist/latvian-fraktur-books/releases/tag/pazemigas-rev01)
and on the Internet Archive:
<https://archive.org/details/skalbe-1911-pazemigas-dveseles-edition>. The first release,
[`pazemigas-2-lesung`](https://github.com/just-a-book-archivist/latvian-fraktur-books/releases/tag/pazemigas-2-lesung)
(1 December 2026), stays as it was. A reading version (the text
in paragraphs, line-end hyphens resolved, each story on a new page under its title, a table of
contents) and a diplomatic version (the cover and every printed page line by line), each in roman
type and in Fraktur, as PDF/A, and both as plain text. In the Fraktur PDFs the stroked letters are
drawn over their base letter, so their text layer holds the base letter (`ſ` for `ꞩ`).

The repository as it stood at the release of rev01 is archived on Zenodo, citable as
[doi:10.5281/zenodo.25580225](https://doi.org/10.5281/zenodo.25580225); the first release stays
citable as [doi:10.5281/zenodo.24732235](https://doi.org/10.5281/zenodo.24732235).

## Notes on the print

Two kinds of damaged type are easy to misread; both are kept as what the printer meant:

- A worn **`k`** whose small stroke at the stem did not print looks like **`l`** (`kà` looking
  like `là`, p. 32 and 41).
- A **circumflex** whose left stroke did not print looks like a **grave**: `brihdî` on p. 33
  looks like `brihdì`. A real grave sits further towards the middle of the letter.

The places where the reading was in doubt are noted in `transcription/anmerkungen.tsv`.

## Layout of the files

The general rules are in [`../EDITORIAL_GUIDELINES.md`](../EDITORIAL_GUIDELINES.md). In this
book:

- **Paragraphs** begin with four spaces, after a blank line (not at the top of a page).
- **Verse** within the prose (p. 41): one line of verse per line, eight spaces indent, a blank
  line before and after.
- **Section break:** the three asterisks of the print (two above, one below in the middle) are
  written as two lines, `*   *` and `  *`, with a blank line before and after.
- **Half-titles** (pp. 3, 21, 29, 43) as printed, line by line.
- **Cover:** `transcription/cover.txt`, with the series title „Uniwerſala Biblioteka“ at the
  top; its notes are under `cover` in `anmerkungen.tsv`, its image in `pages.tsv`.

## The scans

`pages.tsv` gives the image for every printed page. The Internet Archive's set
(`pazemigasdwehsel00skaluoft_jp2.zip`) contains four extra camera shots of the open book (images
8, 9, 42, 43), so page *p* is image *p* + 6 for p. 1, *p* + 8 for pp. 2–33 and *p* + 10 from
p. 34.

In that scan the text of pp. 19, 24 and 25 is cut off at the inner margin. These three pages are
read from the copy of the National Library of Latvia (shelf mark LA/4297,
<https://gramatas.lndb.lv/viewerOpener?id=676815>), same setting, same line breaks; `pages.tsv`
links the images. On the cover, the library's binding strip hides the number and the price; these two lines are read from the same
copy ([image](https://gramatas.lndb.lv/periodika2-viewer/img/page?pid=IMG00005&issue=676815)).
