Via Gitter (@serundeputy and @jackaponte):

```
<?php

// Load file from disk.
$img = file_get_contents('/Users/geoff/Pictures/plus.jpg');
$file = file_save_data($img, 'public://plus.jpg', FILE_EXISTS_RENAME);
file_usage_add($file, 'user', 'user', '1');

print_r('did something.');

```

> which I run via drush: `drush scr --user=1 script_name.php`

# @jackaponte's Gist

``` 
<?php
// Load file from disk.
echo 'Managing unmanaged files:\n';
// Change the DIRECTORY_NAME below for each directory you'd like to process.
foreach (new DirectoryIterator('DIRECTORY_NAME') as $unmanaged_file) {
  if(($unmanaged_file->isDir()) | ($unmanaged_file->isDot()) | (!$unmanaged_file->valid())) continue;
  $filename = $unmanaged_file->getFilename();
  if($filename == '.htaccess') continue;
  $pathname = $unmanaged_file->getPathname();
  echo $pathname. "\n";
  $contents = file_get_contents($pathname);
  $file = file_save_data($contents, 'public://' . $filename , FILE_EXISTS_REPLACE);
  file_usage_add($file, 'user', 'user', '1');
  $count++;
}
print_r('Managed ' . $count . ' files!');
```

https://gist.github.com/jackaponte/c053c4aa201fbf948698d519b07c87e2