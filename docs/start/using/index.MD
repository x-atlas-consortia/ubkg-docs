---
layout: default
---
# Unified Biomedical Knowledge Graph (UBKG) 
<br>
# Downloading and deploying an existing instance of UBKG
---

Instances of different [contexts](/about/contexts) of the UBKG are available for download and deployment.

# UBKG Download Site
---
The University of Pittsburgh's Department of Biomedical Informatics (DBMI) provides distributions of the UBKG on the
[UBKG Download site](https://ubkg-downloads.xconsortia.org/).

## UMLS API Key
Because all instances of the UBKG are [seeded](/about/glossary/#seed-source) with data from the [UMLS](/about/glossary/#umls), 
the use of an instance of UBKG is governed by the [UMLS License agreement](/about/licensing). 

Users wishing to download UBKG distributions will need to provide the UBKG Download site a UMLS API key from a UMLS user license. 

To obtain a UMLS API key,
1. Create a [UTS user profile](https://uts.nlm.nih.gov/uts/).
2. [Sign in](https://uts.nlm.nih.gov/uts/login) to the UTS. This will require multi-factor authentication.
3. Select [My Profile](https://uts.nlm.nih.gov/uts/profile) from the top right menu.
4. Copy the value of **API KEY** in the **UMLS Licensee Profile** page.

<br>

# Downloading a distribution
---
Once a consumer provides a UMLS API key, they will be able to download distributions from the 
UBKG Download site.

Consumers select distributions by:
* context
* format
* version

## Context
Distributions are grouped by [UBKG context](/about/contexts), including:
* Base (UMLS + 21 non-UMLS sources)
* Data Distillery (Base + 39 non-UMLS sources)
* Petagraph

## Format
Distribution formats are indicated by icons.

### Turnkey distributions
[Turnkey distributions](/about/glossary/#turnkey-distribution) are designed 
to allow consumers to deploy a local, containerized instance of the 
UBKG without requiring a local installation of neo4j.

Turnkey distributions will be indicated with a Docker whale icon.
<img src="../../images/turnkey_distribution.png" alt="turnkey">

### Import file distributions
[Import file](/about/glossary/#import-files) distributions contain import files that can be used to build a UBKG instance.
Import file distributsions will be indicated with a CSV or JSON icon.
<img src="../../images/import_file_distribution.png" alt="turnkey">

### neo4j database dumps
The [Petagraph](/about/implementations/#petagraph) distribution is available as a neo4j database dump. Database dumps are indicated with a truck icon.
<img src="../../images/dump_distribution.png" alt="turnkey">

### UBKG Box
UBKG Box distributions are distributions of [UBKG Box](https://github.com/x-atlas-consortia/ubkg-box), a prototype Docker Container application that includes an instance
of UBKG-CSV with a reverse proxy and client applications. UBKG Box distributions are indicated with a bento box icon.
<img src="../../images/box_distribution.png" alt="turnkey">

## Version

The version of the UBKG System used to build the UBKG instance will be indicated in the filename.

| version  | distribution date | filename contains |
|----------|:------------------|-------------------|
| UBKG-CSV | prior to 2027     | neo               |
| UBKG-JKG | from 2027         | jkg               |

## Filename
Distribution files are named with format
_Context_release date(YYYY-MM-DD)_format and version_.zip

For example, the distribution with filename **base_2025_02_DEC_NEO.zip** 
is for the following:
* **context**: base
* **format**: turnkey
* **version**: UBKG-CSV version
* **release date**: December 2, 2025.

# Deploying a turnkey distribution
---
After downloading a turnkey distribution zip, the consumer
can follow [deployment instructions](/about/distribution/#deployment-workflow) for the appropriate version of the UBKG.
## Dependency
As the deployment instructions indicate, Docker Desktop must be running on the host machine for a turnkey UBKG distribution.