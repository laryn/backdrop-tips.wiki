`field_config_instance` is the **Drupal** Field module configuration for each individual instance of a field on a bundle. e.g. the instance of the "field_image" field on the Node article content type.

For example: 
`$query = "SELECT field_name FROM {field_config_instance} WHERE field_name=:field_name AND bundle=:bundle AND entity_type=:entity_type";`

In **Backdrop**, the equivalent would be:

`$instance_settings = config_get("field.instance.$entity_type.$bundle.$field_name");`


[Source](https://github.com/backdrop-contrib/date_tools/issues/3)