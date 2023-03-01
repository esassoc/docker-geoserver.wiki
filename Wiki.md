# Usage Overview

Sitkatech fork incorporates changes pushed upstream to enable Geoserver username / password to be supplied via Docker secrets, a new environment variable to set the max HTTP header size and a resource overlay for Tomcat to enable CORS support.

Usage instructions are per kartoza with the exception that the Docker config still requires a custom entry point script if you want to force an update to the Geoserver user password on container initialization - see [Miradi Share](https://github.com/sitkatech/miradi-share/blob/fb40cb9f5b8a7c67252b197f77cb18c4846299e3/Build/docker/geoserver/scripts/sitka-entry-point.sh) for example.

# Branching strategy

## master

* forked from kartoza
* upstream changes auto merged into this
* ~~used as our base~~ (see comment on develop below)

## develop

* forked from kartoza
* upstream changes auto merged into this
* as-of 03/23 now used as our base (see upstream discussion wrt kartoza release strategy - https://github.com/kartoza/docker-geoserver/discussions/500)

## merge/feature/<jira #>

* purpose is for submitting PRs upstream from Sitka to kartoza
* branched from Kartoza develop
* sitka specific changes cherry-picked from below

## sitkatech/qa

* branched from Sitka's ~~master~~ develop
* PRs from ~~master~~ develop merged once we have reviewed upstream changes
* sitka specific changes merged from feature branches (see below)
* qa image built on demand from this branch
* merged to sitkatech/prod once testing complete

## sitkatech/feature/<jira #>

* branched from sitkatech/qa
* used for sitka specific dev
* named based on jira card
* PR merged to sitkatech/qa once complete

## sitkatech/prod

* branched from sitkatech/qa
* upstream and sitka features merged to this branch from sitkatech/qa
* prod image built on demand from this branch

# For Local Development
## For Kartoza

`git remote -v`

`kartoza https://github.com/kartoza/docker-geoserver.git (fetch)`

`kartoza https://github.com/kartoza/docker-geoserver.git (push)`

`origin  https://github.com/sitkatech/docker-geoserver.git (fetch)`

`origin  https://github.com/sitkatech/docker-geoserver.git (push)`