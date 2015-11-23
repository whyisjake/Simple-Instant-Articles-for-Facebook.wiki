Analytics code can be added to your Instant Article. However you need to use the correct markup for these. 

It is advised to filter the content whilst in the context of an simple Facebook Instant Article [as documented here](https://github.com/whyisjake/Simple-Instant-Articles-for-Facebook/wiki/Customizing-your-content), and append the ad code.

Note the analytics code is sandboxed within an iFrame and any code within has no access to anything outside. All JS required by the ads must be included inside the iFrame.

Facebook Instant Article documentation: https://developers.facebook.com/docs/instant-articles/reference/analytics

See an example below: 

```php
<?php

add_action( 'simple_fb_pre_render', 'simple_fb_ia_content_modifications' );
add_action( 'simple_fb_before_feed', 'simple_fb_ia_content_modifications' );

/**
 * Setup Content Modifications.
 *
 * By calling this on simple_fb_pre_render and simple_fb_before_feed,
 * the changes will only be made when rendering the post in the Facebook Instant Article feed and single post view. 
 */ 
function simple_fb_ia_content_modifications() {
    add_filter( 'the_content', 'simple_fb_ia_append_analytics_code');
}

/**
 * Append FB IA analytics code to content.
 * 
 * @param  string $content_html
 * @return string $content_html
 */
function simple_fb_ia_append_analytics_code( $content_html );

	$analytics_code = '// Output all analytics code here.';

	$analytics_code = sprintf(
		'<figure class="op-tracker"><iframe>%s</iframe></figure>'
		$analytics_code
	);

	return $content_html . $analytics_html;

}
```