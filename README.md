OBS Gitea Bridge
================

This bridge is glueing Open Build Service(OBS) and Gitea together.

Currently the only task it handles is notifing OBS about changes
in gitea repositories. All packages or projects references are
handled without the need of any manual setups by the user.

Setup
=====

1. copy config.pm.template to config.pm
2. configure a shared cookie string
3. set the same string in your OBS 2.11 instance in /srv/www/obs/api/config/options.yml
   as

      scm_bridge_cookie: YOUR_STRING

Webhook
=======

The Gitea webhook pointing at the bridge's POST /repositoryevent endpoint
should deliver push events, branch/tag creation and deletion, and repository
events. The bridge classifies the delivered payloads:

- push: sets up or updates the build project of the branch and triggers the
  scmsync update in OBS
- branch deleted: deletes the OBS project created for that branch
- repository deleted: deletes the OBS projects created for all its branches
- repository renamed or transferred: deletes the OBS projects of the old name
  and creates them again for the new one, the gitea payload names the old
  name in its changes
- everything else (tag deletions, repository created, ...) is acknowledged
  and ignored

Deletions also clean up organisation wide package sets: packages synchronised
from the deleted branch or repository are removed from the OBS projects of the
other repositories of the organisation. Projects are purged including all
their packages by a delete on the project source.

Renaming a branch is not handled yet, the OBS project of the old branch name
stays around and must be removed manually.

Queue and retries
=================

Every delivered event is first written to the queue directory and then
processed in the order of arrival. When OBS cannot be reached, the failing
event stays at the head of the queue and the bridge retries the backlog
every queue_retry_interval seconds (60 by default). A backlog created by
a network outage is therefore delivered automatically once OBS is
reachable again, no new event and no service restart required.

A failing event only holds back the later events of its own repository, so
their order is kept, while the events of all other repositories continue
to be processed. An event OBS keeps refusing (for example a 401 because of
wrong api credentials) therefore cannot stall the whole bridge. After
queue_max_age seconds (one day by default) of failed retries such an event
is parked as `<name>.json.failed` in the queue directory and no longer
retried. Once the cause is fixed it can be queued again by renaming it back:

    cd /srv/obs-gitea-bridge/queue
    for f in *.json.failed; do mv "$f" "${f%.failed}"; done

Permissions
===========

The bridge reads the bare git repositories of the Gitea instance below
$gitea_root directly (for the _manifest lookups and the organisation
package_set enumeration). The service runs as user obs-gitea-bridge while
Gitea creates its repository store as user gitea with mode 0700, so read
access has to be granted explicitly. The recommended way are POSIX ACLs
on the repositories directory; the default ACL (-d) keeps repositories and
organisations created in the future accessible as well:

    REPOS=/var/lib/gitea/data/gitea-repositories   # your $gitea_root/gitea-repositories
    setfacl -R  -m u:obs-gitea-bridge:rX $REPOS
    setfacl -R -d -m u:obs-gitea-bridge:rX $REPOS
    # traverse permission on the parent directories, if not world-executable
    setfacl    -m u:obs-gitea-bridge:x $(dirname "$REPOS")

Gitea has no configuration option to create the repository store group
readable, so chmod alone would break again on the next created repository.

Without this access the _manifest files cannot be read: events are only
forwarded as triggerscmsync and no build projects are set up. The log then
shows "Permission denied" messages for the affected paths, and

    sudo -u obs-gitea-bridge git --git-dir=$REPOS/<org>/<repo>.git show <branch>:_manifest

reproduces the problem. Alternatively the service can run as the gitea
user (systemd drop-in with User=gitea, plus a chown of the queue
directory), trading away the privilege separation.


_manifest
=========

Build projects are configured by a `_manifest` file in the branch of a git
repository. It is a YAML file with these sections:

presets:
  List of build repositories. Each preset becomes a repository in the OBS
  project meta. `architectures` lists the build architectures, `repo` refers
  to download base urls (mapped to OBS path entries) or to the name of
  another preset in the same manifest (a same-project path entry).

subdirectories:
  Base directories below which the package sources of the repository live.
  Only used for fork change detection.

package_set:
  Use all repositories of a Gitea organisation that have a given branch as
  build packages of the project:

    package_set:
      # organisation: defaults to the owner/organisation of the repository
      #               carrying the _manifest
      # server:       defaults to (and must be) the Gitea instance hosting
      #               the repository, remote servers are not supported yet
      organisation: my-org
      branch: factory   # or "default" for each repository's default branch
      exclude:          # optional list of repositories to skip
        - old-stuff

  The project meta is created from the presets without a project level
  scmsync. The bridge enumerates the organisation's repositories with that
  branch below $gitea_root and creates one OBS package per repository with a
  package level scmsync url (GIT_URL#BRANCH), deleting packages whose
  repository or branch disappeared. The repository carrying the _manifest
  configures the project itself, it never becomes one of its packages. Fork
  handling does not apply to package_set projects.

  Show the resulting package list without touching OBS:

    gitea_obs_bridge --show-project https://gitea.example.com/org/repo.git#factory

Organisation scans
==================

The manifest declaring a package_set may live in any repository of the
organisation, so finding it means looking at the _manifest files of all
repositories of that organisation. The bridge does not do this on every push:

- a push to a repository with a _manifest sets up its own project and, when
  the manifest declares a package_set, reconciles that organisation project
  directly
- any other push only re-reads the manifests found by a previous discovery
  scan; repositories without the branch of the event are filtered by a
  pure-perl ref check, so even a scan stays cheap on large instances
- the full discovery scan runs when a branch is created (the only push that
  can add a member or a manifest), on a cache miss for (organisation,
  branch), and after orgset_scan_ttl seconds as a backstop for missed
  deliveries; repository and branch deletions and renames drop the cached
  scan results of the organisation

The scan results are kept in $queue_dir/.orgset-cache.json, shared by the
preforked children and preserved across restarts.

Organisations listed in org_scan_exclude (pool by default) are never scanned
at all: on a huge organisation even the filtered scan is too much work per
event, and their package_set projects are maintained through the push events
of the manifest repository itself, which always carry the manifest.


   

