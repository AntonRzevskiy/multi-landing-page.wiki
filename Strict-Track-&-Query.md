### Track::is_strict()

The track must be indicated in the URL or the post must not be tied to the track (_only for META_). Taxonomy tracks must be recorded in URL.

### Query::is_strict()

This means that the query result will not be processed additionally. Otherwise, post processing is assumed. Also, all tracks receive information about this value.

### How to

We register tracks of two types, strict and not. Then we execute the query. The query compiler will bypass all tracks by calling the appropriate methods from them. Next, we send a request to the database and just before returning the result we can intervene if the request is not strict.

It is worth noting that each track knows about the query for which it generates a part.

```php
Track::fill_meta_query( $url, $track, $strict ) // -> from query
{
    $track->is_strict(); // from track
}

Track::fill_tax_query( $url, $track, $strict ) // -> from query
{
    $track->is_strict(); // from track
}
```