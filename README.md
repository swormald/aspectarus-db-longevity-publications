# Aspectarus Publications

The Aspectarus longevity publication catalog includes five research PDFs. Each PDF is
an unchanged copy distributed under the [Creative Commons Attribution 4.0 International
license](https://creativecommons.org/licenses/by/4.0/). Original copyright and attribution notices are retained.
Separately credited material may carry its own terms.

## Publication shard

[datapackage.json](datapackage.json) is a
[Frictionless Data Package](https://specs.frictionlessdata.io/data-package/)
manifest with resource paths and SHA-256 hashes.
[data/publications.jsonl](data/publications.jsonl) uses [JSON Lines](https://jsonlines.org/)
and has 1,191 publication records, including the five bundled PDFs. The
[record schema](schemas/publication.schema.json) defines the fields for compatible shards.

Each row uses a normalized DOI with a doi: prefix, or a PubMed ID with a pmid:
prefix when the DOI is unavailable. The local catalog ID has meaning within
this shard. Source entries identify PDF pointers and landing pages, where we
found each link, and whether access requires an API key. Bundled assets record
their relative paths, hashes, and individual licenses.

[data/longevity-publications.bib](data/longevity-publications.bib) contains the other
1,186 publications. In the BibTeX file, url is the publication record, pdfurl
is the preferred external PDF pointer when identified, and pdfurls lists all known
PDF pointers separated by a vertical bar. The PDF fields are custom. Use the
JSONL for structured source data. External links and access requirements can
change.

To combine shards, import the JSONL from each repository at a pinned commit.
Merge publications by normalized DOI and use PMID to match records where
necessary. Preserve source provenance and deduplicate PDF bytes by SHA-256.
Apply private-shard access controls to any combined index.

## Caloric restriction improves health and survival of rhesus monkeys

Julie A. Mattison, Ricki J. Colman, T. Mark Beasley, David B. Allison, Joseph W. Kemnitz, George S. Roth, Donald K. Ingram, Richard Weindruch, Rafael de Cabo, Rozalyn M. Anderson.

Copyright © 2017, The Author(s)

[PDF](data/pdfs/mattison-2017-caloric-restriction-rhesus-monkeys.pdf) · [DOI](https://doi.org/10.1038/ncomms14063) · [PubMed Central](https://pmc.ncbi.nlm.nih.gov/articles/PMC5247583/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Somatic mutation rates scale with lifespan across mammals

Alex Cagan, Adrian Baez-Ortega, Natalia Brzozowska, Federico Abascal, Tim H. H. Coorens, Mathijs A. Sanders, Andrew R. J. Lawson, Luke M. R. Harvey, Shriram Bhosle, David Jones, Raul E. Alcantara, Timothy M. Butler, Yvette Hooks, Kirsty Roberts, Elizabeth Anderson, Sharna Lunn, Edmund Flach, Simon Spiro, Inez Januszczak, Ethan Wrigglesworth, Hannah Jenkins, Tilly Dallas, Nic Masters, Matthew W. Perkins, Robert Deaville, Megan Druce, Ruzhica Bogeska, Michael D. Milsom, Björn Neumann, Frank Gorman, Fernando Constantino-Casas, Laura Peachey, Diana Bochynska, Ewan St. John Smith, Moritz Gerstung, Peter J. Campbell, Elizabeth P. Murchison, Michael R. Stratton, Iñigo Martincorena.

© The Author(s) 2022

[PDF](data/pdfs/cagan-2022-somatic-mutation-rates-mammal-lifespan.pdf) · [DOI](https://doi.org/10.1038/s41586-022-04618-z) · [PubMed Central](https://pmc.ncbi.nlm.nih.gov/articles/PMC9021023/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Interventions to Slow Aging in Humans: Are We Ready?

Valter D Longo, Adam Antebi, Andrzej Bartke, Nir Barzilai, Holly M Brown-Borg, Calogero Caruso, Tyler J Curiel, Rafael de Cabo, Claudio Franceschi, David Gems, Donald K Ingram, Thomas E Johnson, Brian K Kennedy, Cynthia Kenyon, Samuel Klein, John J Kopchick, Guenter Lepperdinger, Frank Madeo, Mario G Mirisola, James R Mitchell, Giuseppe Passarino, Karl L Rudolph, John M Sedivy, Gerald S Shadel, David A Sinclair, Stephen R Spindler, Yousin Suh, Jan Vijg, Manlio Vinciguerra, Luigi Fontana.

© 2015 The Authors.

[PDF](data/pdfs/longo-2015-interventions-to-slow-aging-in-humans.pdf) · [DOI](https://doi.org/10.1111/acel.12338) · [PubMed Central](https://pmc.ncbi.nlm.nih.gov/articles/PMC4531065/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Metformin Induces a Dietary Restriction–Like State and the Oxidative Stress Response to Extend C. elegans Healthspan via AMPK, LKB1, and SKN-1

Brian Onken, Monica Driscoll.

© 2010 Onken, Driscoll.

[PDF](data/pdfs/onken-driscoll-2010-metformin-c-elegans-healthspan.pdf) · [DOI](https://doi.org/10.1371/journal.pone.0008758) · [PubMed Central](https://pmc.ncbi.nlm.nih.gov/articles/PMC2807458/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Deletion of the Mitochondrial Superoxide Dismutase sod-2 Extends Lifespan in Caenorhabditis elegans

Jeremy M. Van Raamsdonk, Siegfried Hekimi.

© 2009 Van Raamsdonk, Hekimi.

[PDF](data/pdfs/van-raamsdonk-hekimi-2009-sod-2-c-elegans-lifespan.pdf) · [DOI](https://doi.org/10.1371/journal.pgen.1000361) · [PubMed Central](https://pmc.ncbi.nlm.nih.gov/articles/PMC2628729/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
