Simple Instant Articles for Facebook
====================================

The plugin aims to provide basic functionality out of the box, but also allows for customization to meet your requirements.

## Customizing your content for Facebook Instant Articles.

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

## Ads

You can include your ads in the Facebook Instant Article version of your page. However you need to use the correct markup for these. 

It is advised to filter the content whilst in the context of an simple Facebook Instant Article as documented above, and append the ad code.

Note the ad code is sandboxed within an iFrame and any code within has no access to anything outside. All JS required by the ads must be included inside the iFrame.

Facebook Instant Article documentation: https://developers.facebook.com/docs/instant-articles/reference/ad

See an example below: 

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
    add_filter( 'the_content', 'simple_fb_ia_append_ad_code');
}

/**
 * Append FB IA ad code to content.
 * 
 * @param  string $content_html
 * @return string $content_html
 */

function simple_fb_ia_append_ad_code( $content_html );

	$ad_code = sprintf(
		'<figure class="op-ad"><iframe>%s</iframe></figure>'
		simple_fb_ia_get_ad_code()
	);

	return $content_html . $ad_code;

}

/** 
 * Get ad code
 * 
 * @return string
 */
function simple_fb_ia_get_ad_code() {

	ob_start(); ?>

	// Output all ad code here.
	// Can include scripts, both internal and external.
	// You can also give the iFrame an SRC to reference an external URL.

	<?php 

	return ob_get_clean();

}
```


## Analytics

Analytics code can be added to your Instant Article. However you need to use the correct markup for these. 

It is advised to filter the content whilst in the context of an simple Facebook Instant Article as documented above, and append the analytics code.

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
		'<figure class="op-ad"><iframe>%s</iframe></figure>'
		$analytics_code
	);

	return $content_html . $analytics_html;

}
```