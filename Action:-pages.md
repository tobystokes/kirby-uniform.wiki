This action can call a remote webhook url and send the form data to it.

Example controller:

```php
<?php
return function($site, $pages, $page) {

	$form = uniform(
		'contact-form',
		array(
			'required' => array(
				'_from' => 'email'
			),
			'actions' => array(
				array(
					'_action' => 'pages', // where to send the data
					'template'    => 'widget', // what template to use for new entries
					'parent'    => 'home' // what template to use for new entries
				)
			)
		)
	);
	return compact('form');
};
```

## Options

### template 

Which tempalte / blueprint to use for new entries.

