---
layout: default
---
# Unified Biomedical Knowledge Graph (UBKG)

# Licensing 
---

The University of Pittsburgh's Department of Biomedical Informatics (**DBMI**)
identifies below the license agreements under which source materials for the
UBKG were obtained.

For questions about licensing or access, contact the UBKG steward:

**Jonathan Silverstein, MD**
<br>
Chief Research Information Officer
<br>
Department of Biomedical Informatics
<br>
University of Pittsburgh

[j.c.s@pitt.edu](mailto:j.c.s@pitt.edu)


# UMLS content 
---
If a UBKG context is [seeded](/about/glossary/#seed-source) with UMLS data, the UBKG will include content 
from biomedical vocabularies that are maintained by the National Library of Medicine. 

By agreement with the National Library of Medicine, DBMI 
distributes content originating from the UMLS by means of a distributor license.

Use of the UMLS content in an instance of UBKG requires two licenses:
1. The DBMI's UMLS distributor license.
2. A consumer's individual UMLS license. Consumers of the UBKG have access to UMLS content through the license that is part of their [UMLS Technology Services](https://uts.nlm.nih.gov/uts/) (UTS) accounts.

Use of the UMLS content in the UBKG is governed by the [UMLS License Agreement](https://uts.nlm.nih.gov/uts/assets/LicenseAgreement.pdf).

Consumers of instances of UBKG that include UMLS sources agree to abide by the restrictions of their UMLS license. 
Consumers of instances of UBKG assume all responsibilities with respect to the use of UMLS source data in the UBKG.

# UMLS Source Restriction Levels
---
Sources that are managed by the UMLS may have restrictions or notices in addition to those of the UMLS license. 
UMLS sources are categorized by [Source Restriction Level](https://uts.nlm.nih.gov/uts/license/license-category-help.html),
or _SRL_.

By default, a UBKG instance that is seeded with UMLS data includes UMLS sources without regard to
Source Restriction Level. 

It is possible to build a UBKG distribution that contains only sources with certain SRLs. For example, 
it is possible to build a distribution that does not contain SNOMED CT, which has an SRL of 9 that involves a [separate license agreement](https://www.nlm.nih.gov/research/umls/knowledge_sources/metathesaurus/release/license_agreement_snomed.html?_gl=1*olujyu*_ga*MTc3MTg2Nzg2MS4xNzgxNTMwMDgx*_ga_P1FPTH9PL4*czE3OTU4OTY0NzQkbzg5JGcxJHQxNzk1ODk2ODIxJGo3JGwwJGgw*_ga_7147EPK006*czE3OTU4OTY0NzQkbzg5JGcxJHQxNzk1ODk2ODIxJGo3JGwwJGgw).

Consumers of instances of UBKG that include UMLS data agree to abide by additional requirements of Source Restriction Levels.
Consumers of instances of UBKG assume all responsibilities with respect to the use of non-UMLS source data with Source Restriction Levels in the UBKG.

# non-UMLS content
---

## Licensing
As shown in the [Contexts](/about/contexts) page, DBMI has sought to identify licensing under which non-UMLS sources are distributed. 

The majority of non-UMLS sources use [Creative Commons](https://creativecommons.org/) licenses. Other non-UMLS sources have some form of public access.

Consumers of instances of UBKG that include non-UMLS sources agree to abide by source license requirements.
Consumers of instances of UBKG assume all responsibilities with respect to use of non-UMLS source data in the UBKG.

## Adaptations
The following is intended to satisfy requirements for licenses that require descriptions of adaptation (e.g., [CC BY-SA](https://creativecommons.org/licenses/by-sa/4.0/)).

Adaptations to source data include:
1. Use of subsets of data from the source--i.e., selected codes
2. Modifications of code IDs for the purpose of standardization. See **CodeID Standardization** below.
3. Use of content from multiple sources to generate new "mappings" sources--e.g., between HGNC and HPO.
4. Transformation of downloaded content into files in UBKG Edge/Node format--e.g., as done with UniProtKB and GENCODE data.
