You may need to modify what posts are shown in the feed.

You can use the action `simple_fb_pre_get_posts` and manipulate the WP_Query object before the query is run. This is just the same as `pre_get_posts`, but we've done all the checks for you to make sure you're manipulating the right query.

For example, excluding some posts by ID.

```php
add_action( 'simple_fb_pre_get_posts', function( $query ) {

	$exclude_posts = array( 2, 11, 731 );

	// Merge with existing post_not_in.
	$exclude_posts = array_unique( array_merge( $query->get( 'post__not_in' ), $exclude_posts ) );

	$query->set( 'post__not_in', $exclude_posts );

} );
```