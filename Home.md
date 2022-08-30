
## Sendy Fulfillment WooCommerce Plugin

## Introduction 

***(on Wordpress Plugins Store & API documentation)***

This WooCommerce extension uses the Sendy Fulfilment API  to allow you to automate the processes of consigning and delivering with Sendy Fulfilment. 
## Features
- **Collect geolocation**: this extension adds a geolocation field to your checkout page that uses the google address autocomplete API to collect geolocation info from your customers.
- **Request deliveries**: when your buyer completes a checkout on your site, the extension will automatically create a delivery request on the Sendy fulfilment app with the buyer and the product information. You will also get an email alert confirming that the order has been created on the Sendy Fulfilment app.
- **Track deliveries**: this extension will create a track delivery button on your order confirmation page which will allow your buyers to open and track the order in realtime.
- **Manage inventory**: feature will allow you to sync your product inventory between your woocommerce store and the Sendy Fulfilment app. 

## Installation
### Minimum requirements
* Wordpress 5.8.3
* Woocommerce 6.1.0

### Other prerequisites:
* You need to have a Sendy Fulfilment account. 
* If you don’t have one, you can sign-up [here](https://fulfillment.sendyit.com/auth/sign-up)
* A Sendy Fulfilment API key. The API key is a unique identifier for your business, you can get one by sending an email to merchantapi@sendyit.com
* Once you’ve installed the plugin, open the Sendy Fulfilment app to ensure the  products are synced and then consign your items to the Sendy fulfilment centres

## Automatic Installation _(Work in progress, currently not available)_
- Search for “Sendy Fulfillment WooCommerce” from your Wordpress dashboard  under Plugins > Add new
- After installation has finished, click the ‘activate plugin’ link.

## Manual Installation 
### (option 1)via the Wordpress interface
- Download the plugin zip file to your computer from here [Download ZIP](https://github.com/sendyit/woocomerce-sendy-fulfillment/archive/refs/heads/master.zip). 
- Go to the WordPress admin panel menu Plugins > Add New
- Choose upload
- Upload the plugin zip file, the plugin will now be installed
- After installation has finished, click the ‘activate plugin’ link
- Go to the Sendy Fulfilment tab on the left and set the API, inventory and order configurations using the instruction guides on each
- Use the FAQ to incase you have any issues but you can also get support via email at merchantapi@sendyit.com


### (option 2)direct file upload
- Download the plugin zip file to your computer from here
- move the zipped file to your wordpress setup at `wp-content/plugins/` and unzip the file
- The plugin will be listed in the plugins tab in your wordpress admin
- Click the ‘activate plugin’ link
- Go to the Sendy Fulfilment tab on the left and set the API, inventory and order configurations using the instruction guides on each
- Use the FAQ to incase you have any issues but you can also get support via email at merchantapi@sendyit.com

## Development

### Change-log
**2.0.0 (2022-08-26)**
- Sync your products from your woo-commerce store to the Sendy Fulfillment app, also adds ***sendy_product_id*** to your product metadata
- Create a Fulfilment request on checkout
- Add a delivery tracking button to the order confirmation page

### Contributors & licenses
* Contributors: Evanson, Lewis , Dervine
* Tags: WooCommerce, E-Commerce, Consignment, Delivery, Sendy , Fulfillment
* Requires at least: 5.7
* Tested up to: 6.0
* Stable tag: 5.3
* Requires PHP: 7.0
* License: GPLv2 or later
* License URI: https://www.gnu.org/licenses/gpl-2.0.html
* Plugin Url : https://github.com/sendyit/woocomerce-sendy-fulfillment

