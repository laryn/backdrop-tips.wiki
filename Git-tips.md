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

Some sources: [1](http://digitaldrummerj.me/git-sync-fork-to-master/) [2](http://serundrop.staffordtavern.com/backdropcms-core-repo) [3](https://help.github.com/articles/syncing-a-fork/) 