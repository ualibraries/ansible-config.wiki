## Prerequisites

You will need:

* A work-related Github account with an SSH key registered, with access to the ualibraries/ansible-config repository.
* A command-line installation of a recent version of Git.

## Process

### Clone

Clone origin repository to create local repository:

    **% git clone git@github.com:ualibraries/ansible-config.git ual-ansible-config**
    [ ... ]

    % cd ual-ansible-config

    % git status
    On branch master
    Your branch is up-to-date with 'origin/master'.
    nothing to commit, working tree clean

### Branch

Branch from master to create local feature branch:

    % git checkout -b feature/mikes_new_thing
    Switched to a new branch 'feature/mikes_new_thing'

    % git status
    On branch feature/mikes_new_thing
    nothing to commit, working tree clean

### Code

Code and test against local feature branch:

    % vi README.md

Commit frequently to local feature branch:

    % git add README.md
    % git commit -m '... adjusted readme file content.'
    [feature/mikes_new_thing d0065b7] ... adjusted readme file content.
    1 file changed, 5 insertions(+), 2 deletions(-)

% touch project.clj
% mkdir src test
% touch src/.empty test/.empty
% git add project.clj src tst
% git commit -m '... stubbed out very basic Clojure project structure.'
[feature/req_000 26f5805] ... stubbed out very basic Clojure project structure.
 2 files changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 src/.empty
 create mode 100644 test/.empty

    % git log --oneline --no-decorate
    26f5805 ... stubbed out very basic Clojure project structure.
    d0065b7 ... adjusted readme file content.
    1687a32 Initial commit


### Publish

### Review

### Rebase

### Merge
