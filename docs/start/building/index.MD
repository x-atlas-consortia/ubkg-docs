---
layout: default
---
# Unified Biomedical Knowledge Graph (UBKG) 
<br>
# Building a New Instance of UBKG
---

Following are general instructions for building a new instance of 
UBKG. Because the build workflow is complex, only general instructions are 
possible--i.e., **Your Mileage Will Definitely Vary**.

# Establish Build Environment
The architecture for building UBKG instances is based on 
* MacOs, Tahoe or later
* Python
* Bash 
* GitHub

## Install Python IDE
UBKG instances to date were built using [PyCharm](https://www.jetbrains.com/pycharm/) as the Python IDE.

## Clone repositories
Each version of the UBKG has its own set of source repositories:
* [UBKG-CSV](/ubkg-csv/#github-repositories)
* [UBKG-JKG](/ubkg-jkg/#github-repositories)

Clone the repositories appropriate to the version of UBKG.

## Build import files
### Starting context
It is possible to append assertions from a [source](/about/glossary/#source) to an existing [UBKG context](/about/contexts),

1. Obtain the appropriate [import file distribution](/start/using/#import-file-distributions) from the UBKG Download site.
2. Expand the distribution.
3. Configure the build environment to point to the import files.

### Execute ETL workflows
1. Determine the form of the source--e.g., OWL file.
2. Configure the appropriate translator script in the ETL workflow.
3. Execute the appropriate [ETL workflow](/about/etl).

## Execute distribution workflows
[Create a turnkey distribution](/about/distribution/#build-workflows) by importing into a Docker container.
