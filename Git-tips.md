# Changing your remote's URL (e.g. after transferring the repo to `backdrop-contrib`)

```
$ git remote set-url origin https://github.com/backdrop-contrib/REPOSITORY.git
```

Source: [1](https://help.github.com/articles/changing-a-remote-s-url/)

# Pulling changes from a ported module's Drupal upstream

```
$ git remote add upstream https://git.drupal.org/project/drupal_project.git
$ git fetch upstream
$ git checkout 1.x-1.x           _//Or whichever branch you are working in_
$ git merge upstream/master      _//Or whichever branch you want to merge from_
$ git push
```

# Rebasing 

@quicksketch on Zulip: 
> For what it's worth, I usually rebase when I'm updating PRs to get my changes on top of everything new. I also fix them locally and then force push over my previous PR branch.

```
git checkout 1.x
git pull backdrop 1.x
git checkout [my-branch-with-conflicts]
git rebase 1.x
(fix conflicts)
git rebase --continue
git push origin [my-branch-with-conflicts] -f
```

# Syncing a PR branch with the latest 1.x

From @klonos [in a comment](https://github.com/backdrop/backdrop-issues/issues/5995#issuecomment-1504389163):


> As for your troubles with syncing your PR branch with the latest 1.x, I have a script on my local, that roughly does the following:

> 1. It starts by cloning the official backdrop repo (NOT from my `klonos/backdrop` fork - always the "origin" `backdrop/backdrop` repo - keep reading to see why):
>    `git clone https://github.com/backdrop/backdrop docroot && cd docroot`
> 2. Adds my fork of backdrop as a remote:
>    `git remote add klonos https://github.com/klonos/backdrop`
> 3. (force-)Pushes latest 1.x to my fork (so that my fork has an up-to-date 1.x branch, in sync with the 1.x branch of the "origin" official repo - I never touch the 1.x branch in my repo):
>    `git push -u klonos 1.x:1.x --force`
> 4. It then fetches the PR branch on my local origin:
>    `git fetch origin pull/[NUMBER_OF_PR_ON_GITHUB]/head:[NAME_OF_PR_BRANCH]`
> 5. Then, it checks out the PR branch:
>    `git checkout [NAME_OF_PR_BRANCH]`
> 6. Then, it stashes any local changes I may have:
>    `git stash`
> 7. Then, it merges origin 1.x into the PR branch:
>    `git merge origin/1.x -m "Merge 'origin/1.x' into klonos/[NAME_OF_PR_BRANCH]"`
> 8. It finally re-applies any stashed changes:
>    `git stash apply`

> The key difference is that when I want to push my changes, the default origin is not where I want to push - I always need to "manually" push to my fork/branch with the following:
> `git push -u klonos [NAME_OF_PR_BRANCH]`

> ...if the name of the local branch for some reason is different to the remote, then the above command should be:
> `git push -u klonos [LOCAL_BRANCH]:[REMOTE_PR_BRANCH]`

> (of course you will need to use the name of your own GitHub repo or organization instead of `klonos` in the above commands 😉 )

> The reason why I never touch my 1.x should be obvious now: when I want to start working on a fresh issue, the script has made sure that my forked 1.x has what's in origin 1.x. Re-running the script always refreshes my fork's 1.x, so when I checkout a new branch to work of, that has the latest 1.x.

> YMMV of course, but I have been using this script for years now, so I hope that the above helps.

Some sources: [1](http://digitaldrummerj.me/git-sync-fork-to-master/) [2](http://serundrop.staffordtavern.com/backdropcms-core-repo) [3](https://help.github.com/articles/syncing-a-fork/) 