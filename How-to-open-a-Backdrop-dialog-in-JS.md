For the most part dialogs in Backdrop just wrap around jQuery UI dialogs. The code in dialog.js opens a dialog with just: `$element.dialog(settings)`, where `$element` is the contents of the dialog
But to open a dialog in Backdrop with all the wraping triggers in place it is:
``` var dialog = Backdrop.dialog(element, options);```
dialog.openDialog();
Again where element is already populated with the contents of the dialog

Although if you're trying to populate the contents of a dialog all with JavaScript via AJAX, there's an example in ckeditor/js/ckeditor.js:
```
       new Backdrop.ajax('ckeditor-dialog', $content.find('a').get(0), {
        accepts: 'application/vnd.backdrop-dialog',
        dialog: dialogSettings,
        selector: '.ckeditor-dialog-loading-link',
        url: url,
        event: 'ckeditor-internal.ckeditor',
        progress: {'type': 'throbber'},
        submit: {
          editor_object: existingValues
        }
      });

```


Via @quicksketch on Gitter