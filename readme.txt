=== Anonco - Announcement Bar for WooCommerce ===
Contributors: motylanogha
Tags: woocommerce, announcement bar, notification bar, promo bar, sale banner
Requires at least: 6.5
Tested up to: 7.2
Requires PHP: 8.1
Stable tag: 1.1.8
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

A dismissible store-wide announcement bar for WooCommerce: message, link and colours.

== Description ==

Anonco adds one announcement bar to the top of your WooCommerce store. Use it to
promote a sale, a free-shipping threshold, a shipping cut-off or any store-wide
message, with an optional call-to-action button and your own colours.

The bar is rendered server-side at `wp_body_open` and ships a small,
dependency-free stylesheet. The CSS loads only when the bar is enabled and has a
message, and the dismissal script only when the bar is also dismissible, so a
disabled bar adds nothing to your pages.

= Documentation and links =

* **Documentation**: [plogins.com/anonco/docs/](https://plogins.com/anonco/docs/)
* **Plugin page**: [plogins.com/anonco/](https://plogins.com/anonco/)
* **Source code**: [github.com/wppoland/anonco](https://github.com/wppoland/anonco)
* **Bug reports and feature requests**: [github.com/wppoland/anonco/issues](https://github.com/wppoland/anonco/issues)


= Features =

* A single store-wide announcement bar pinned to the top of every page.
* Message with a small safe-HTML allow-list (**bold**, *italic*, links, line breaks).
* Optional call-to-action button with its own URL and new-tab option.
* Custom background, text and accent colours with a live preview.
* Dismissible with the choice remembered in the browser (localStorage, no cookies, no personal data).
* Changing the message text re-shows the bar to everyone automatically.
* Accessible: ARIA region, keyboard-operable close button, focus-visible styles, respects reduced motion.
* No layout-shift beyond the bar's own height; assets load only when the bar is active.
* Translation ready (POT included) and a clean uninstall.
* HPOS and cart/checkout blocks compatible.

Reporting a security issue: email security@wppoland.com, and under our [coordinated disclosure policy](https://plogins.com/security/) we acknowledge reports within 72 hours, assess within 5 working days, and aim to patch or withdraw a confirmed critical issue within 7 days. Security updates are provided for 5 years from the release of each major version.

== Anonco Pro ==

Anonco Pro is a separate paid plugin that extends Anonco.

Included in Anonco:

* Store-wide bar
* Message with safe HTML
* CTA button
* Custom colours
* Dismissal without cookies

Anonco Pro adds:

* CTA click analytics
* Impression analytics
* Page targeting
* Multiple bars
* A/B testing
* Role targeting
* Geo and device targeting

The free edition is not a trial and its features stay available without a time limit.

* **Anonco Pro** - [plogins.com/anonco-pro/](https://plogins.com/anonco-pro/)
* **Compare editions and pricing** - [plogins.com/anonco-pro/pricing/](https://plogins.com/anonco-pro/pricing/)
* **PRO documentation** - [plogins.com/anonco-pro/docs/](https://plogins.com/anonco-pro/docs/)

== Installation ==

1. Upload the plugin to `/wp-content/plugins/anonco`, or install via Plugins > Add New.
2. Activate it. WooCommerce must be active.
3. Go to **WooCommerce > Announcement Bar**, write your message, set colours, then enable the bar.

== Frequently Asked Questions ==

= Does it require WooCommerce? =

Yes.

= Where does the bar appear? =

At the very top of every front-end page, via the theme's `wp_body_open` hook. Most
modern themes support it.

= Can shoppers close the bar? =

Yes, when "Dismissible" is on. The choice is stored in the visitor's browser using
localStorage, no cookies and no personal data. You can set how many days the
dismissal lasts (0 = forever). Editing the message text re-shows the bar to everyone.

= Does it slow down my store? =

No. The CSS and dismissal script are only enqueued when the bar is actually active,
and the markup is plain HTML. There is no front-end JavaScript framework.

= Does the bar work on mobile? =

Yes. The bar spans the viewport width and the dismiss control stays reachable on small screens.


= Does this plugin work on WordPress Multisite? =

Yes. This plugin is compatible with WordPress Multisite. Network activate it or activate it on individual sites; each site keeps its own settings and data.

== Screenshots ==

1. Announcement bar with a call-to-action button across the top of the shop.
2. Settings under WooCommerce > Announcement Bar, with a live preview.
3. The bar on a phone.

== External Services ==

Anonco does not connect to any external services. Your bar settings (message, link, colours and the dismissal options) are kept on your own site in the `notice_settings` option, with a `notice_db_version` marker for upgrades. The dismissal choice lives only in each visitor's browser via localStorage, no cookies, no personal data, and nothing leaves your store.

== Translations ==

Anonco is fully translatable and ships the `anonco.pot` template. Translations are delivered by WordPress.org language packs from translate.wordpress.org, which is where Polish, German and Spanish are being contributed; the package itself carries no compiled translation files.

== Privacy ==

Anonco stores its settings in your WordPress database and, when a bar is dismissible, remembers a visitor's dismissal in their browser's localStorage (no cookies, no personal data); it sends no data off-site.

Full details: [plogins.com/anonco/privacy/](https://plogins.com/anonco/privacy/)

== Changelog ==

= 1.1.8 =
* Removed an unused field from the PRO notice config that still carried old release wording.

= 1.1.7 =
* PRO notice on the settings screen: plainer wording and plain quotes in the feature cards.

= 1.1.6 =
* Fixed: the live preview showed allowed HTML such as `<strong>` and links as raw tags. It now renders the message with the same tags the bar keeps on save.

= 1.1.5 =
* Fixed: clearing the announcement text on the settings screen now shows the placeholder in the live preview instead of the previously saved message.

= 1.1.4 =
* Fixed: deleting the plugin on a multisite network now removes its settings from every site, not only the main one.

= 1.1.3 =
* Links point at the new plogins.com address and the renamed GitHub repository.

= 1.1.2 =
* The upgrade notice's "Coming soon" and "Get notified" labels are English source strings for every language; Polish sites used to get their own Polish source text, which translators in other languages then saw untranslated.

= 1.1.1 =
* The sidebar upgrade promo now follows the same dismissal as the banner. Dismissing the banner used to leave a full-height advert on the settings screen for good, which is not what the WordPress.org guideline on upgrade prompts means by used with moderation.

= 1.1.0 =
* Renamed to Anonco. The WordPress.org review team asks a plugin name to lead with a distinctive, coined identifier rather than a generic descriptive word. Anonco is Esperanto for an announcement. The text domain follows the name; the stored data, the settings and every hook are unchanged.

= 1.0.13 =
* Fixed: the PRO upgrade promo kept selling to people who had already bought the paid edition. Only the banner could be dismissed, so the sidebar promo and the locked feature cards followed a paying customer around for good. The promo now checks whether the paid edition is active and steps aside when it is.
* Fixed: arrow glyphs in the admin menu paths, and in the strings handed to translators. An arrow inside a translatable string makes the glyph every translator's problem and changes the layout in any locale that drops it.

= 1.0.12 =
* Fixed: deleting the plugin left the per-user "dismiss" flag from the PRO notice in the database. Uninstall now removes it for every user, not just the one who dismissed it.

= 1.0.11 =
* The translation template was regenerated. It still named an older version of the plugin and pointed at source lines that had since moved, which is what translation tools read to show a string in context.

= 1.0.10 =
* Renamed to Plogins Notice - Announcement Bar for WooCommerce so the name leads with the brand rather than a generic word, which is what the WordPress.org plugin review team asks for. The plugin slug is unchanged.

= 1.0.9 =
* Removed the "Tested up to" header from the main PHP file. It belongs in readme.txt only, where it is already declared; present in both, the header can override the readme and show a compatibility version that was never intended.

= 1.0.8 =
* Tested against WordPress 7.1. Verified by activating this build on a clean 7.1 install with WooCommerce 11.1, not by editing the header.

= 1.0.7 =
* Fixed the PRO promo on the settings screen quoting a price in PLN. PRO is priced and charged in EUR, so an admin on a Polish site was shown a zloty amount and then billed in euro, and the zloty figure was a fixed conversion that drifted from the real charge as the rate moved. The promo now shows the euro price that is actually taken.

= 1.0.6 =
* A colour typed without the leading "#", such as ff0000, is now saved and shown on the bar instead of falling back to the default palette.
* Three-digit shorthand such as #f00 now works in the colour fields, in the live preview and on the storefront.

= 1.0.4 =
* Translations: completed Polish, German and Spanish for the PRO upgrade panel.

= 1.0.3 =
* Fixed low-contrast admin headings under an OS dark-mode preference.

= 1.0.2 =
* Added bundled Polish, German and Spanish translations for the plugin interface.

= 1.0.1 =
* First stable release.

= 0.1.4 =
* Renamed to Plogins Notice for WooCommerce for a more distinctive plugin name.

= 0.1.3 =
* Add `notice/bar_rendered` action after each active announcement bar renders, for aggregate impression analytics in extensions.

= 0.1.3 =
* `notice/bar_rendered` action after each active bar is printed, for PRO impression hooks.

= 0.1.2 =
* Multi-bar support via `notice/bars` filter; `notice/bar_active` now receives a bar id. Front-end dismissal handles stacked bars.

= 0.1.1 =
* Add `notice/bar_active` filter so PRO and custom code can narrow bar visibility.

= 0.1.0 =
* Initial release: store-wide announcement bar with message, CTA link, colours and dismissal.
