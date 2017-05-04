Via Gitter (@serundeputy):

```
<?php

// Load file from disk.
$img = file_get_contents('/Users/geoff/Pictures/plus.jpg');
$file = file_save_data($img, 'public://plus.jpg', FILE_EXISTS_RENAME);

print_r('did something.');

```

> which I run via drush: `drush scr --user=1 script_name.php`