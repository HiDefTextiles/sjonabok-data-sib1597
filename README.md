# Schön Neues Modelbuch (1597)

Digitised counted charts from Johann Sibmacher’s 1597 edition held by The Metropolitan Museum of Art, accession 20.16(1-43). The Met marks the source as [public domain](https://www.metmuseum.org/art/collection/search/357195).

This snapshot contains 35 text grids extracted from [Sjonabok at 95e1da9a465e](https://github.com/HiDefTextiles/Sjonabok/tree/95e1da9a465e922baab56e9cf1b975b8845d2edd). The CSV files preserve the source record, scan URLs, chart readings, review statuses, symbols and corrections recorded upstream. See the charts CSV for entries that still need review. The catalogue describes this edition as partly digitised.

## Use with Sjonabok

From the Sjonabok code checkout, build the gallery using this dataset’s grids.

```sh
make gallery-data BOOKS_DIR=/path/to/sjonabok-data-sib1597/patterns/books
```

Sjonabok still supplies the gallery’s shared catalogue and its other pattern collections. Each chart also works directly with its `convert_to_png.py` tool.

[Browse the motif gallery](https://hideftextiles.github.io/sjonabok-data-sib1597/).

[Browse source images and licence information](images/README.md).

[Browse the Met catalogue metadata and references](metadata/README.md).

## CEPR reconstruction comparisons

The [CEPR plate index](books/cepr-plate-index.csv) lists the plates in
volume 1 of *Design Elements of Renaissance Embroidery* with a Sibmacher
attribution. CEPR uses a shared creator label across editions. The
[comparison ledger](books/comparisons.csv) links visually checked excerpts
to the Met’s 1597 scans and records each crop, rotation, and cell agreement.
The gallery shows aligned excerpts. Each TXT download contains the full
historical draft grid. The plate index also records visually confirmed motifs
with a historical scan and a grid still to prepare. A visual scan match does
not establish which copy the CEPR editors consulted.

For plate 10, run `python sjonabok/books/woodcut.py DP363482.jpg output`
on the Met original. The draft grid takes every second row and column of
`DP363482_b2.txt`, starting at zero-based row 1 and column 1. The comparison
uses the crop and placement recorded in the ledger. The wider border still
needs a grid fit that follows the scan's local distortion.

The plate index records gray cell fills found in the CEPR PDF for the
18 plates with a Sibmacher attribution. The audit is plate-wide because
some plates include charts from several creators. The RGB values describe
how CEPR rendered the cells. Their meaning in the historical pattern still
needs to be checked against the source. Existing gallery comparisons use
binary grids. Gray cell fills should be kept as separate values when
preparing new reference grids.

## Facsimile plate concordance

The [plate mapping](books/facsimile-plate-map.csv) links visually corresponding pages in later facsimiles and a surviving original copy. PDF pages are one-based. Plate sequence counts pattern plates in scan order, excluding front matter. The matched copy is a comparison witness. The publisher’s source copy is unverified. Each mapped plate can contain several motifs.

The [plate versions gallery](https://hideftextiles.github.io/sjonabok-data-sib1597/plate-versions.html) groups draft TXT grids by original plate and sorts the versions by publication year. The woodcut reader processed each historical PDF page independently. See the [version ledger](books/plate-versions.csv) for the corresponding source page and review status. The draft grids need visual review before cell-by-cell comparison.

## Licence

The grids, previews and metadata in this repository are released under the
[Creative Commons Attribution 4.0 International licence (CC BY 4.0)](LICENSE).
Credit: *Helga Ingimundardóttir, Háskóli Íslands (HiDef Textiles)*, and name the
source shown above.

The source manuscript or book is in the public domain. Photographs and scans of it
are not covered by this licence: they keep the terms of the institution that holds
them, as stated above.
