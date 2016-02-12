### Release code to production.

This documents the new procedure for releasing code to the production servers PT and US1.

**Note** the following.
* Code is now released from the Lacuna-Server-Open repository into the PT and the US1 servers. This is to avoid the need to merge between the two repositories.
* Sensitive code (such as server certificates and config files) are only to be found in the Lacuna-Server repository.
* The Lacuna-Server repository has had all the common code that is present in Lacuna-Server-Open removed from it.
* A release to PT or US1 now requires an update from both repositories (but most commonly only from LSO for normal releases) LS releases will only be required if a config file has been changed.
* There is no longer a **develop** branch, we now use the **master** branch for this purpose.

### general development process. Standard changes to Lacuna-Server-Open

* Any code changes or new features must be created on a new branch created from the **master** branch.
* When a code change is completed, create a pull request.
* An administrator will then merge the changes, with a fast-forward, onto the master branch. If a fast-forward cannot be done, the pull request must be rebased.
* This will retain a linear history on the master branch.

### Standard code release to PT server

* When local testing is complete, and the code is ready for release to the PT server.
* fast-forward the **pt** branch so that it points at the head of **master**
  * note, this will always be possible, the **pt** branch is no more than a mutable tag.
* on the PT server:-
```
$ cd /data/Lacuna-Server
$ git pull origin pt
$ cd bin
$ ./restart_starman.sh
```

### Release of private data from Lacuna-Server repository

* Commit changes to **master** branch of the Lacuna-Server repository
* fast-forward the **pt** branch to point to the head of **master**
* on the PT server:-
```
$ cd /data/Lacuna-Server-Private
$ git pull origin pt
$ cd /data/Lacuna-Server/bin
$ ./restart_starman.sh
```

### Release to production US1

**TO BE DEFINED** (The first time we have to make a us1 release)
