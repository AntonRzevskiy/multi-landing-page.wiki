Everyone knows that you can filter posts in the admin panel, for example, by date. By tracks that are registered as **taxonomies**, you can filter too.

To do this, when registering a track, you need to pass a couple of additional parameters `filter` & `filter_args`:

```php
add_filter( 'mlp_register_url_tracks', 'my_new_tracks' );
function my_new_tracks( $tracks ) {
	$tracks[] = array(
		'type'        => 'taxonomy',
		'track_id'    => 'utm_source',
		'post_type'   => array( 'post' ),
		'filter'      => true, // enable filter
		'filter_args' => array( // args for fn wp_dropdown_categories (optional)
			'show_option_none' => 'All Source',
			'show_count'       => false,
			'hide_empty'       => true,
		),
	);
	return $tracks;
}
```