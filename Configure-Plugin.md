## Configure the plugin

Once the plugin has been activated you will need to enter your Narnoo API access key into the Settings->Narnoo Widget page.
![WordPress configuration](https://s3.amazonaws.com/staticdn.narnoo.com/assets/widget-wp-config.jpg)
* A: This is where you place your Narnoo API access key.
* B: This is an optional setting that helps you place a form on specific pages where you can add Narnoo Operator ID's and Operator Product ID's. The widget requires these keys to link your page to the products in question.

Make sure to save the page.

## "Custom Post Type Name" setting.

When you have this custom post type name input field set, a form will display on the page where you can enter the related product's Narnoo details.

![Widget Custom Post Type Form](https://s3.amazonaws.com/staticdn.narnoo.com/assets/widget-custom-meta-form.jpg)

To access this information through your theme template page you can use the flowing code:

```php
$operatorId = get_post_meta($post->ID,'noo_widget_operator',	true);

$bookingId  = get_post_meta($post->ID,'noo_widget_product',    true);
```
Within the template page you can use the following condition to only show the shortcode when the conditions are met.

```php
if(!empty($operatorId) && !empty($bookingId)){   
   echo do_shortcode("[narnoo_booking operator_id=".$operatorId." booking_id=".$bookingId."]");
}
```
