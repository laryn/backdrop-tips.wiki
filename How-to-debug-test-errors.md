]A particular example from @serundeputy](https://github.com/backdrop/backdrop-issues/issues/2315#issuecomment-272624819):

  * Enable the `Testing` module on `admin/modules`
  * Visit the `/admin/config/development/testing` page
    * from here you can run any or all tests: In this case I ran the `Update` tests

In the output of the tests it gives you links to static markup versions of what the pages looked like at the various steps.  Here is the step we care about in this case:

![screen shot 2017-01-14 at 8 21 54 am](https://cloud.githubusercontent.com/assets/6763671/21955177/752dbb38-da33-11e6-8b69-f4d66e65a0ab.png)

So, the test as you pointed out is looking for the markup:
```
$this->assertRaw('<div class="version-status">' . t('Failed to get available update data'));
```

but now that markup is a link to the modules page:

```
<div class="version-status">
  <a href="/admin/modules/update">Failed to get available update data.</a><span class="icon"></span>
</div>
```

There are at least two ways to fix this.

1.  We could update the test to `assertRaw` for this new markup; we would have to swap out the link `href` to check for module, theme, or layout (unless the test is always against a module we'd have to look more closely at the test setup to see if it always against modules)

or 

2.  In the case that `Failed to get update data.` occurs forgo the new link since we are linking the user to a page where presumably they can update, but in this case there is nothing to update as the update data for said module could not be found.

Wanna take a shot a `PR`?

thanks for all your help; hope this info helps you.

----
You can also run tests from the command line which I find to be more convenient.  To run the same tests mentioned here the command would be:

```
sudo -u _www core/scripts/run-tests.sh PathPatternBulkUpdateTestCase UpdateTestContribCase --url http://backdrop/ --verbose --color
```

where:
  * `_www` this is your web user; I'm on a mac so that is `_www` but different OSs have different apache owners; Ubuntu: `www-data`, CentOS: `apache`
  * `PathPatternBulkUpdateTestCase` this is the test class you want to run; you could also do `--all` to run all tests
* `--url http://backdrop/` this is my local URL to the codebase I'm running the tests against.  So you would want to swap that out with your local URL.
* `--cache` this flag is not in the above command, but if you are running a lot or all the tests this will speed things up considerbly.
* `--clean` not mentioned in the above command, but if your testing state gets into an unusable state (perhaps from a previously broken test run) you can use this to clear out the testing env and start fresh.
