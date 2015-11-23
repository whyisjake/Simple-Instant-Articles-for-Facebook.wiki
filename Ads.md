You can include your ads in the Facebook Instant Article version of your page. However you need to use the correct markup for these. 

It is advised to filter the content whilst in the context of an simple Facebook Instant Article [as documented here](https://github.com/whyisjake/Simple-Instant-Articles-for-Facebook/wiki/Customizing-your-content), and append the ad code.

Note the ad code is sandboxed within an iFrame and any code within has no access to anything outside. All JS required by the ads must be included inside the iFrame.

Facebook Instant Article documentation: https://developers.facebook.com/docs/instant-articles/reference/ad

See an example below: 

```php
/**
 * Append FB IA ad code to content.
 * 
 * Should be added as a filter on the_content when in the context of a FB IA.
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