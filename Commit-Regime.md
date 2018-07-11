## Prerequisites

You will need:

*   A work-related Github account with an SSH key registered, with access to the
    ualibraries/ansible-config repository.

*   A command-line installation of a recent version of Git.

## Process

### Clone

Clone origin repository to create local repository:

    % git clone git@github.com:ualibraries/ansible-config.git ual-ansible-config
    % cd ual-ansible-config

        % git status
        On branch master
        Your branch is up-to-date with 'origin/master'.
        nothing to commit, working tree clean

### Branch

Branch from master to create local feature branch:

    % git checkout -b feature/mikes_new_thing

        % git status
        On branch feature/mikes_new_thing
        nothing to commit, working tree clean

### Code

Code against local feature branch:

    % vi README.md

Commit to local feature branch:

    % git add README.md
    % git commit -m '... adjusted readme file content.'

Repeat with frequent small commits:

    % mkdir -p roles/newservice/files \
               roles/newservice/tasks \
               roles/newservice/handlers \
               roles/newservice/templates
    % touch roles/newservice/files/.empty \
            roles/newservice/tasks/.empty \
            roles/newservice/handlers/.empty \
            roles/newservice/templates/.empty
    % git add roles/newservice/*
    % git commit -m '... stubbed out role structure for newservice role.'

Differentiate branch micro-commits from merge commits on master branch:

    % git log --oneline --no-decorate
    26f5805 ... stubbed out role structure for newservice role.
    d0065b7 ... adjusted readme file content.
    1687a32 Initial commit

### Publish

Push feature branch to origin repository:

    % git push -u origin feature/mikes_new_thing

Create pull request on master for feature branch:

*   On Github site, select feature branch, then click "New Pull Request".
*   Verify that "base:" is set to "master", and "compare:" is set to the feature branch.
*   Add a comment, then click "Create pull request".

### Review

*   Other staff may leave comments on commits or files using Github's pull request/review functions.
*   Use these comments to adjust your code and push new branch commits until everyone is satisfied.

### Rebase

Rebase completed feature branch on master as single commit:

    % git pull origin master
    % git rebase -i master

        [ Pick the first (oldest) commit and squash all the other commits
          into it. Then change the commit message to a one line summary,
          followed by a blank line, followed by a more complete summary
          of the changes made, e.g. a proper commit message describing
          the total activity on the feature branch. See older commits on
          the master branch for an example of what this should look like. ]

    % git commit --amend --no-edit --date=now

Push rebased feature branch to origin:

    % git push origin feature/mikes_new_thing --force-with-lease

### Merge

Merge feature back to master:

*   In Github, at the bottom of the pull request, you should see
    "This branch has no conflicts with the base branch".
*   Select the dropdown arrow and pick "Squash and merge".
*   Review the comment headline and descriptive text one last time, and then
    select "Confirm squash and merge".
*   Verify that the new commit is now showing in the master branch.

Clean up now-merged feature branch:

    % git push -d origin feature/mikes_new_thing
    % git checkout master
    % git branch -D feature/mikes_new_thing
    % git pull
