# Aspectarus Publications

1,191 longevity publications with citations and links, and PDF copies of five of them.

- `db/records.json`: one record per publication.
- `db/schemas/publications.v1.schema.json`: the `aspectarus.publications.v1` format.
- `db/pdfs/`: the five PDFs. Their records give the file's path, size, SHA-256 and license.
- `db/publications.bib`: BibTeX for the other 1,186 publications, with full author names,
  volume, issue and pages.

## Records

A record's `id` is its DOI with a `doi:` prefix, or its PubMed ID with a `pmid:` prefix when it
has no DOI. `catalog_id` has meaning only within this repo. Each entry in `sources` is a PDF or
landing page, with where the link was found and whether access requires an API key. External
links and access requirements can change.

In the BibTeX file, `url` is the publication record, `pdfurl` is the preferred external PDF
when one is known, and `pdfurls` lists all known PDF links separated by a vertical bar.

To combine these records with others, match publications by DOI, then by PubMed ID.

## PDFs

Each PDF is an unchanged copy distributed under the [Creative Commons Attribution 4.0 International
license](https://creativecommons.org/licenses/by/4.0/). Original copyright and attribution notices are retained.
Separately credited material may carry its own terms.

### Caloric restriction improves health and survival of rhesus monkeys

Julie A. Mattison, Ricki J. Colman, T. Mark Beasley, David B. Allison, Joseph W. Kemnitz, George S. Roth, Donald K. Ingram, Richard Weindruch, Rafael de Cabo, Rozalyn M. Anderson.

Copyright © 2017, The Author(s)

[PDF](db/pdfs/mattison-2017-caloric-restriction-rhesus-monkeys.pdf) · [DOI](https://doi.org/10.1038/ncomms14063) · [PubMed Central](https://pmc.ncbi.nlm.nih.gov/articles/PMC5247583/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### Somatic mutation rates scale with lifespan across mammals

Alex Cagan, Adrian Baez-Ortega, Natalia Brzozowska, Federico Abascal, Tim H. H. Coorens, Mathijs A. Sanders, Andrew R. J. Lawson, Luke M. R. Harvey, Shriram Bhosle, David Jones, Raul E. Alcantara, Timothy M. Butler, Yvette Hooks, Kirsty Roberts, Elizabeth Anderson, Sharna Lunn, Edmund Flach, Simon Spiro, Inez Januszczak, Ethan Wrigglesworth, Hannah Jenkins, Tilly Dallas, Nic Masters, Matthew W. Perkins, Robert Deaville, Megan Druce, Ruzhica Bogeska, Michael D. Milsom, Björn Neumann, Frank Gorman, Fernando Constantino-Casas, Laura Peachey, Diana Bochynska, Ewan St. John Smith, Moritz Gerstung, Peter J. Campbell, Elizabeth P. Murchison, Michael R. Stratton, Iñigo Martincorena.

© The Author(s) 2022

[PDF](db/pdfs/cagan-2022-somatic-mutation-rates-mammal-lifespan.pdf) · [DOI](https://doi.org/10.1038/s41586-022-04618-z) · [PubMed Central](https://pmc.ncbi.nlm.nih.gov/articles/PMC9021023/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### Interventions to Slow Aging in Humans: Are We Ready?

Valter D Longo, Adam Antebi, Andrzej Bartke, Nir Barzilai, Holly M Brown-Borg, Calogero Caruso, Tyler J Curiel, Rafael de Cabo, Claudio Franceschi, David Gems, Donald K Ingram, Thomas E Johnson, Brian K Kennedy, Cynthia Kenyon, Samuel Klein, John J Kopchick, Guenter Lepperdinger, Frank Madeo, Mario G Mirisola, James R Mitchell, Giuseppe Passarino, Karl L Rudolph, John M Sedivy, Gerald S Shadel, David A Sinclair, Stephen R Spindler, Yousin Suh, Jan Vijg, Manlio Vinciguerra, Luigi Fontana.

© 2015 The Authors.

[PDF](db/pdfs/longo-2015-interventions-to-slow-aging-in-humans.pdf) · [DOI](https://doi.org/10.1111/acel.12338) · [PubMed Central](https://pmc.ncbi.nlm.nih.gov/articles/PMC4531065/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### Metformin Induces a Dietary Restriction–Like State and the Oxidative Stress Response to Extend C. elegans Healthspan via AMPK, LKB1, and SKN-1

Brian Onken, Monica Driscoll.

© 2010 Onken, Driscoll.

[PDF](db/pdfs/onken-driscoll-2010-metformin-c-elegans-healthspan.pdf) · [DOI](https://doi.org/10.1371/journal.pone.0008758) · [PubMed Central](https://pmc.ncbi.nlm.nih.gov/articles/PMC2807458/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### Deletion of the Mitochondrial Superoxide Dismutase sod-2 Extends Lifespan in Caenorhabditis elegans

Jeremy M. Van Raamsdonk, Siegfried Hekimi.

© 2009 Van Raamsdonk, Hekimi.

[PDF](db/pdfs/van-raamsdonk-hekimi-2009-sod-2-c-elegans-lifespan.pdf) · [DOI](https://doi.org/10.1371/journal.pgen.1000361) · [PubMed Central](https://pmc.ncbi.nlm.nih.gov/articles/PMC2628729/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

Part of [Aspectarus](https://github.com/swormald/aspectarus).

## License

[CC BY-SA 4.0](LICENSE). A repo that copies this data must use the same license. Third-party material keeps its own license, as listed above.
