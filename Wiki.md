# Branching strategy

## master

* forked from kartoza
* upstream changes auto merged into this
* used as our base

## develop

* forked from kartoza
* upstream changes auto merged into this

## merge/feature/<jira #>

* purpose is for submitting PRs upstream from Sitka to kartoza
* branched from Kartoza develop
* sitka specific changes cherry-picked from below

## sitkatech/qa

* branched from Sitka's master
* PRs from master merged once we have reviewed upstream changes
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