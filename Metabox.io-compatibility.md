# Metabox customization.

For meta tracks, you can use professional plugins, such as [Metabox](https://metabox.io/). To do this, simply specify the following parameters when registering tracks.

```php
function register_tracks_mlp__utm( $tracks ) {

	$tracks[] = array(
		'type'          => 'meta',
		'track_id'      => 'utm_term',
		'post_type'     => array( 'page' ),
		'meta_box'      => false, // disable standard metabox WP
	);

	$tracks[] = array(
		'type'          => 'meta',
		'track_id'      => 'utm_content',
		'post_type'     => array( 'page' ),
		'meta_box'      => false, // disable standard metabox WP
	);

	return $tracks;
}
add_filter( 'mlp_register_url_tracks', 'register_tracks_mlp__utm' );
```

### You can then combine the tracks into one metabox.

```php
function register_meta_boxes( $meta_boxes ) {

    $meta_boxes[] = array(
        'id'         => 'utm_tracks',
        'title'      => 'UTM Tracks',
        'post_types' => array( 'page' ),
        'fields'     => array(
            array(
                'name'  => 'UTM Term',
                'id'    => 'utm_term', // same as track_id
                'type'  => 'text',
            ),
            array(
                'name'  => 'UTM Content',
                'id'    => 'utm_content', // same as track_id
                'type'  => 'text',
            ),
        )
    );

    return $meta_boxes;
}
add_filter( 'rwmb_meta_boxes', 'register_meta_boxes' );
```

> ### Note
> Use: `'meta_box' => false` for disable standard WP metabox.
> Don't forget to specify the same identifiers between `track_id` & metabox `id`.