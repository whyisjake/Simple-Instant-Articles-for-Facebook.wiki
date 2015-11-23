Customizing your content for Facebook Instant Articles.
=======================================================

If may wish to make changes to a post content ONLY when viewed as a Facebook Instant Article. The plugin fires 2 actions before the article is rendered. If you add any further actions or filters here, they will only be applied for Instant Articles.

`simple_fb_pre_render` is fired before a single article is rendered.
`simple_fb_before_feed` is fired before the feed is rendered.
You probably want to hook in on both.

```php

add_action( 'simple_fb_pre_render', 'simple_fb_ia_content_modifications' );
add_action( 'simple_fb_before_feed', 'simple_fb_ia_content_modifications' );

/**
 * Setup Content Modifications.
 *
 * By calling this on simple_fb_pre_render and simple_fb_before_feed,
 * the changes will only be made when rendering the post in the Facebook Instant Article feed and single post view. 
 */ 
function simple_fb_ia_content_modifications() {

    // Make changes to the content that will only show in facebook Instant Articles
    add_filter( 'the_content', 'fb_ia_content_filter');

    // Change the output of a shortcode.
    // Registering a new one overrides the existing, allowing you make changes to the output.
    add_shortcode( 'my-shortcode', 'fb_ia_shortcode_custom_callback' );

}
```