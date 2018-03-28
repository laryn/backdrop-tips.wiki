# Lando - update backdrop to git repo example

`git checkout -b update193`
`lando drush up backdrop`
`git add -A`
`git push origin update193`


# Deprecated? Kalabox

## Point Kalabox to an existing git-cloned directory

*From a Gitter discussion:*

> @klonos: I understand how to spin a new site, but is there any option to point Kalabox to an existing git-clone'd directory and have it spin a box for that codebase?

> @herbdool: you can copy over the files from the repo and copy over the .git folder. So long as you keep the files directory which is symlinked

> @cellear: Did that make sense to you? I had the same question, and I wasn't able to follow that answer. In the Kalabox GUI, I only see options to clone Pantheon sites, or add sites from distributions of Backdrop, Drupal, and Wordpress. I can't find any option to point it to your own codebase (and database) either in the GUI or in the menus. Is there somewhere else I should look? Are you guys using CLI Kalabox or something?

> @klonos: just installed Kalabox on a Mac mini at work, so not in front of it right now, but from memory I believe that for each site you spin, there is a cog wheel in the GUI that opens a menu with one of its options being "code" (has a folder icon). Clicking that should take you to the docroot of your site. If I understand @herbdool's and @serundeputy's suggestions correctly, you'd have to clone the git repo elsewhere and then copy-paste the contents of the git clone'd repo (including the hidden .git folder) inside the Kalabox docroot. Haven't tried it yet, but it makes sense.

> @serundeputy: Spin up either a vanilla Backdrop app or Pantheon Backdrop app in KB gui, Then replace out the codebase with the codebase you want to use (like 1.x for example)