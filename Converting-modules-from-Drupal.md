# [Official API Guide](https://api.backdropcms.org/converting-modules-from-drupal)

## Replacing system_settings_form()

*@docwilmot on Gitter:*

> the submit function is whatever the form function name is, with a "_submit" on the end. So modulename_admin_settings_form_submit()

> or you can add a '#submit' => array('other_name_for_my_submit_function') to the submit button and that function becomes your new submit function name