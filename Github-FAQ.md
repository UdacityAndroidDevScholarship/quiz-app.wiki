## Remove tracked .idea files
Below commands will add .idea to .gitignore file and remove all files in .idea from index if already staged. Then commit and push to the current working branch.

    echo '.idea' >> .gitignore
    git rm -r --cached .idea
    git add .gitignore
    git commit -m '(some message stating you added .idea to ignored entries)'
    git push

## Syncing a fork


![](https://i.stack.imgur.com/LtFGa.png)

### 1. Clone your fork:

    git clone LOCAL-FORKED-REPO-URL

### 2. Add remote from original repository in your forked repository: 

    cd into/cloned/fork-repo
    git remote add upstream https://github.com/UdacityAndroidDevScholarship/quiz-app.git
    git fetch upstream

### 3. Updating your fork (local) from original repo to keep up with their changes:

    git merge upstream/BRANCH-NAME BRANCH-NAME (or)
    git rebase upstream/BRANCH-NAME BRANCH-NAME 

    we need to manually run this command for each branch.Resolve conflict if any and then do commit.
    Rebase - Rewrite your given branch so that any commits of yours that aren't already in upstream/branch-name are replayed on top of that other branch.


### 4. Updating your fork (remote) with your local state to keep remote fork up to date:

    git push origin BRANCH-NAME #for pushing a branch
    git push --all     #for pushing all branches

    You may need to use the -f the first time after you've rebased.

### 5. Pull Request - review and merge

Pull Requests (or PRs) will be reviewed after the deadline of a particular issue. The best of available PRs is merged and we will try our best to mention why this PR got chosen? We also provide feedback for individual PRs. Small mishaps are okay. No code changes after the deadline will be entertained, unless specified otherwise. If none of the PRs meet the standard, we might extend the deadline. The feedback is for informational purpose only. You can work on the feedback, but that will not be taken into consideration, as that will be after the deadline.

In cases where 2 or more PRs are exactly or almost similar, the PR which was raised earlier will be accepted. In case of any conflicts decision taken by moderators will be final. All the contributors are requested to take the feedback constructively.