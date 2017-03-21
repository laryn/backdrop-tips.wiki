# How to check out a specific pull request to test changes

Visit the PR link (usually posted in the first comment of an issue), then switch to the "Commits" tab and click on the "< >" button that shows "Browse the repository at this point in the history" when you hover over it:

![backdrop-github-getting_to_the_pr_branch](https://cloud.githubusercontent.com/assets/2423362/22174439/f9bf7bf2-e032-11e6-9b80-08baa0162bb6.png)

...then click the big, green "clone or download" button and download the zip file:

![backdrop-github-download_a_version_of_core_with_the_pr_changes](https://cloud.githubusercontent.com/assets/2423362/22174447/20fa95bc-e033-11e6-93d7-69697eabd037.png)

That gets you a version of Backdrop core that includes the PR changes 😉 

Credit: [@klonos](https://github.com/backdrop/backdrop-issues/issues/2480#issuecomment-274259376)

-----------

#How to get a PR into my fork 
*(in such a way that I can make sure it works with current dev and potentially update or replace the PR.)*

Example from @serundeputy on Gitter (and previously [here](https://github.com/backdrop/backdrop-issues/issues/2315#issuecomment-272640723)):

>issue these commands from your checkout of backdrop

```
git checkout -b your-branch-name 1.x
git pull https://github.com/git-path-to-PR/backdrop.git branch-of-PR
```

> that will give you a branch with 1.x + the changes in the PR in question

