=== BaseLinker–WooCommerce Attributes Sync ===
Contributors: meloniq
Tags: baselinker, woocommerce, products, attributes, sync
Requires at least: 6.0
Tested up to: 6.9
Requires PHP: 7.4
Stable tag: 1.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Synchronize product attributes from BaseLinker to WooCommerce, converting pipe-separated values into properly mapped WooCommerce attributes.

== Description ==

**BaseLinker–WooCommerce Attributes Sync** is a third-party integration plugin that synchronizes product attributes between BaseLinker and WooCommerce.

BaseLinker provides multiple-choice attribute values as pipe-separated strings (e.g. `Red|Blue|Green`).
This plugin automatically parses and converts those values into structured WooCommerce attribute arrays, ensuring correct attribute mapping, variation handling, and data consistency.

The plugin is designed for store owners who need reliable attribute synchronization when importing or updating products from BaseLinker into WooCommerce.

**Key features:**
* Converts pipe-separated attribute values into WooCommerce-compatible arrays
* Maps BaseLinker attributes to existing WooCommerce attributes
* Works with product updates and imports
* Lightweight and focused on attribute synchronization only
* No modification of core WooCommerce or BaseLinker data

> This plugin is a **third-party integration** and is **not affiliated with, endorsed by, or developed by BaseLinker or WooCommerce**.


== Installation ==

1. Upload the plugin folder to the `/wp-content/plugins/` directory, or install it via the WordPress Plugins screen.
2. Activate the plugin through the **Plugins** menu in WordPress.
3. Configure attribute mapping via plugin settings.
4. Run your BaseLinker product sync/import as usual.


== Frequently Asked Questions ==

= Does this plugin require BaseLinker and WooCommerce? =
Yes. Both BaseLinker integration plugin and WooCommerce must be installed and active.

= What attribute format does the plugin handle? =
The plugin converts pipe-separated values such as:
`Red|Blue|Green`
into proper WooCommerce attribute arrays.

= Does it create new WooCommerce attributes automatically? =
It can map to existing attributes. Automatic creation depends on configuration.

= Is this an official BaseLinker or WooCommerce plugin? =
No. This is an independent, third-party integration plugin.


== Screenshots ==

1. Settings page for attribute mapping
2. Example of pipe-separated values coming from BaseLinker
3. Product attributes visible in WooCommerce product editor

== Changelog ==

= 1.0 =
* Initial version
