=== HDWebmobile Loyalty Points & Store Credit ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: loyalty points, store credit, rewards program, customer loyalty, points system
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.4
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Reward shoppers with points on completed orders and let them redeem balances at checkout, backed by a tamper-proof ledger and automatic point refunds.

== Description ==

HDWebmobile Loyalty Points & Store Credit rewards customers with points for every completed order, which they can redeem for a discount on a future purchase. Customers see their balance and full history on a new "Loyalty Points" tab in their account.

= Key Features =
* Configurable points-earning rate (points per currency unit spent) and the order status that triggers earning
* Configurable redemption rate (points required per currency unit of discount), a minimum-points-to-redeem threshold, and a maximum percentage of any single order that can be paid with points
* A simple redemption box on the cart page showing the customer's live balance, with an amount they can apply as a discount
* "Loyalty Points" tab in My Account showing current balance and full transaction history
* Automatic point reversal on cancelled, refunded, or failed orders
* Admin manual adjustment tool (grant or deduct points for a specific customer by email) plus a recent-activity ledger view, both under WooCommerce > HDWebmobile

= Technical & Security Highlights =
* **Tamper-proof ledger.** Every award, redemption and manual adjustment is a separate entry. The balance is always the sum of those entries.
* **Balance re-checked at checkout.** Points are checked against the live balance in the cart and again when the order is created.
* **Once per order.** Points are earned or redeemed only once per order, even after a page refresh or a repeated status change.
* **Automatic reversal** when an order is cancelled, refunded or fails. Manual adjustments record which admin made them.
* **Block and classic Checkout.** Points can be redeemed on the block-based Cart and the classic cart, and they are recorded when the order is created on either Checkout.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* Points can only be earned by logged-in customers with an account -- guest checkouts don't accrue points, since there's no account to credit them to
* No expiry date on points in this version
* The cart redemption box uses a plain form submission (not AJAX) -- applying or removing a redemption reloads the cart page

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-loyalty-points-store-credit/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-loyalty-points-store-credit/) first so it can be fixed.

= Need help with your store? =
This plugin is made by [HD Web Mobile](https://hdwebmobile.com/), a small WordPress and WooCommerce studio. If you'd like it set up or customised for your site, or your site has a speed, checkout or PHP update problem, there are [fixed-price fixes and custom work](https://hdwebmobile.com/pricing/). Questions about the plugin itself are always answered for free here in the support forum.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-loyalty-points-store-credit` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Adjust the earning/redemption rates under WooCommerce > HDWebmobile > Loyalty Points if the defaults don't suit your store.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Yes. Points can be redeemed on the block-based Cart and the classic cart, and they are recorded when the order is created on either Checkout.

= Will it work with my theme? =
It uses WooCommerce's My Account area and order emails, which every WooCommerce-compatible theme supports, classic or block.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Customers earn points automatically =
As soon as an order reaches the configured "earning" status (Completed, by default), the customer's account is credited with points based on the order total. Nothing else to configure.

= 2. Customers redeem points on the cart page =
Once a customer has enough points (the configured minimum), a box appears on the cart page showing their balance and an amount to redeem. Applying it adds a discount, capped at the configured maximum percentage of the order.

= 3. Customers track their balance =
"Loyalty Points" appears in the My Account menu, showing the current balance and a full history of every point earned, redeemed, or adjusted.

= 4. Customer service adjustments =
Under WooCommerce > HDWebmobile > Loyalty Points, an admin can grant or deduct points for any customer by email, with a note -- useful for compensating a delayed order or correcting an issue.

== Screenshots ==

1. The points redemption box on the cart page.
2. The "Loyalty Points" tab in My Account, showing balance and history.
3. The admin settings, manual adjustment, and recent-activity ledger under WooCommerce > HDWebmobile.

== Changelog ==

= 1.0.4 =
* New: an optional "Look up on WordPress.org" button on the WooCommerce > HDWebmobile page. When an administrator turns it on, newly released HDWebmobile plugins can be installed from that page. It is off by default; see External services in this readme.

= 1.0.3 =
* Improved: on the WooCommerce > HDWebmobile page, other HDWebmobile plugins that are on WordPress.org open WordPress's own plugin details window, where they can be installed. Plugins that are installed but inactive can be activated from their card.

= 1.0.2 =
* Declares compatibility with the WooCommerce Cart and Checkout blocks.
* The WooCommerce > HDWebmobile page is now a card grid with one card per plugin; each card opens its own view, and the page's styles and scripts load only on that page.

= 1.0.1 =
* The WooCommerce > HDWebmobile Overview page now has a short introduction to Store Guardian, a separate paid plugin that test-buys from your checkout every hour. It is hidden once Store Guardian is active. No changes to this plugin's own features.

= 1.0.0 =
* Initial release: append-only points ledger, automatic earning on order completion, cart-page redemption with live balance re-verification, automatic reversal on cancelled/refunded/failed orders, My Account balance and history, admin manual adjustment and ledger view.
