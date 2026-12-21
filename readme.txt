=== Contact Us Page - Contact People ===

Contributors: a3rev, nguyencongtuan
Tags: Contact Us, Contact Us Page, WordPress Contact Us, People Contact, Contact Forms
Requires at least: 6.0
Tested up to: 7.2
Stable tag: 3.8.6
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Easily and instantly create an interesting, stylish, professional and highly functional Contact Us Page for any WordPress Theme.

== Description ==

Contact Us Page - Contact People allows you to easily transform your themes dull and boring contact us page into a stunning and vibrant, ultra-professional Contact Us Page not only for your General sites contact us but for individual profiles.

Features include:

= PROFILES =
The first thing the plugin does is allow you to create an unlimited number of profiles. Profiles can be anything you want - People, Head Offices, branch Offices. Profile card are displayed in rows on the Contact Us Page under the Google map if you have activated the map.

Profile Features are:

* Title / Position, name, Phone, fax, mobile, web address, and description
* Profile image or use the default no image
* Option to show or don't show profile location on the Contact Us Page Google map
* Option to turn ON | OFF profile display marker on the Contact Us Page map
* Sort Profile display order on the Contact Us Page by drag and drop on Profiles menu
* Add Profile unique email address and mail goes directly to them
* Any Profile Address or contact method can be left off the card

= PROFILE CARDS =

* Creates a contact card for each profile
* 3 Card Layout options, Image Left and Content Right or Image Right and Content Left or Image top and content below
* Full in plugin card style options means no coding required to style the profile cards.

= CONTACT POP UP FORMS =

* When click on email link on a profile card the contact form opens is a beautiful Bootstrap Modal pop up
* Form pop up shows beautifully in PC, tablet and mobile
* User can send email direct to any profile without leaving the page

= SHORTCODE & GUTENBERG BLOCK =

Insert Profile contact cards in any page or post. Support for

* Legacy Editor - via shortcode
* Gutenberg Editor - via Contact Profile Block


= CONTACT US PAGE =

The plugin when installed auto creates a stunning contact us page with this huge list of features:

* Optional Google Location Map that shows at the top with each contacts location (if required)
* Create unlimited Contact Profile Cards. Display each person, department, store or branch office on a profile card on the Contact Us Page.
* Features direct email submission from users to each contact profile card.
* Email address never visible.
* Contact Profile cards: Show as much or as little contact information as each profile desires / requires.
* Department Contact Profiles: Display each departments contact profile, e.g. support, sales, admin.
* Stores and branches local or worldwide - show on Google map.
* Google map features auto zoom. Opens to show all the profile location markers in the map viewer
* Contact Us Page display is fully mobile responsive.
* Set the number of profile Cards to show per row. Display up to 5 Cards per row.
* Mouse over profile card and if it is set on profile to show location on map the card changes colour
* Click on Card and the profile marker shows on the map, if map is not visible in the screen it auto scrolls up to the map
* Can click to email profile from the map marker
* Click to email. Contact form with smooth email pop-up forms for easy and quick submission.
* Pop-up submission success confirmation.
* Mobile device optimized, all tablets and phones.

= CONTACT US WIDGET =

The plugin includes a fully customizable Contact Widget that can be used in any theme widgetized area. Features include

* Apply all Widget content from the plugins admin panel.
* Enable/Disable google location map and map co-ordinate settings.
* 2 Content areas for adding information.
* Business / Organization address and contact fields.
* Default widget email contact form
* Add email contact from any plugin via shortcode.

= Languages =

* Full support for Right to Left RTL layout on mobile first admin dashboard.
* Full support for WPML
* Translation ready

= PREMIUM VERSION =

This plugin features a an [Ultimate version upgrade](https://a3rev.com/shop/contact-people-ultimate/) that adds 3 advanced functionalities:

* Custom Profile Contact Forms
* Profile Groups

= CONTRIBUTE =

When you download Contact Us Page - Contact People, you join our the a3rev Software community. Regardless of if you are a WordPress beginner or experienced developer if you are interested in contributing to the future development of this plugin head over to the Contact Us Page - Contact People [GitHub Repository](https://github.com/a3rev/contact-us-page-contact-people) to find out how you can contribute.

Want to add a new language to WP Email Template! You can contribute via [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/contact-us-page-contact-people)


== Installation ==

= Minimum Requirements =

* PHP version 7.4 or greater is recommended
* MySQL version 5.6 or greater is recommended

== Screenshots ==

1. Contact Us Page
2. Contact Pop Up Form
3. Contact Form Success Message
4. Add Profiles
5. Profiles
6. Profile cards admin panel


== Usage ==

1. Install and activate the plugin
2. On wp-admin click on Contact Us menu
3. Profiles Menu > Add New, Add some profiles.
4. Settings Menu > Contact Us Page tab where you will find the plugins general settings
5. Settings Menu > Profile Card tab where you style the profile cards
6. Settings Menu > Profile Email Tab where you style the contact form
7. Settings Menu > Contact Us Widget tab where you set layout and content for the widget
8. WordPress Appearance Menu > Widgets and add contact widget to sidebar.
9. WordPress Appearance > Menus and add the Page Contact Us page to your menu.
10. Enjoy your dynamite looking contact us page.


== Changelog ==

= 3.8.6 - 2026/12/21 =
* This maintenance release has security hardening.
* Security - Hardened the email enquiry and contact widget form submissions, the profile map output, the shortcode generator and the contact widget form shortcode setting.

= 3.8.5 - 2026/12/14 =
* Tweak - Coding standards update from a WordPress Plugin Check review: output escaping, translation strings, database queries and asset loading. Tested for compatibility with WordPress 7.2

= 3.8.4 - 2026/12/10 =
* Fix - WordPress 7.2: the a3 menu icon in the admin sidebar now lines up with its label instead of sitting too high
* Tweak - The admin menu stylesheet now loads with the plugin version, so browsers fetch the updated file after each update
* Tweak - Tested for compatibility with WordPress 7.2

= 3.8.3 - 2026/06/30 =
* This maintenance release has security hardening and minor bug fixes.
* Security - Hardened the email enquiry and contact widget form submissions, the admin settings event handler and several database lookups.
* Tweak - Improved output escaping across the contact widget and profile map output.
* Fix - Corrected the WPML translated page lookup query.

= 3.8.2 - 2026/06/25 =
* This maintenance release has an SEO improvement.
* Tweak - Profile name heading changed from an H3 tag to a div element on profile cards to prevent duplicate H3 headings on pages where multiple profiles are displayed, improving page SEO heading hierarchy and accessibility compliance.

= 3.8.1 - 2026/06/23 =
* This maintenance release has an SEO improvement and security hardening.
* Tweak - Profile name heading changed from an H3 heading tag to a div element on profile cards to prevent duplicate H3 headings on pages where multiple profiles are displayed, improving the page SEO heading hierarchy and accessibility compliance.
* Security - Strengthened sanitization of the profile About content on both display and save to prevent potential cross-site scripting on profile cards.
* Security - Added administrator capability check to profile order update requests to ensure only authorised administrators can change profile display order.

= 3.8.0 - 2026/03/31 =
* This maintenance release has bug fixes and compatibility with WordPress 7.0
* Tweak - Tested for compatibility with WordPress 7.0
* Tweak - Update Blocks for compatibility with WordPress 7.0 Block Editor
* Tweak - Improved plugin initialization sequence for better reliability
* Fix - Resolved PHP warnings on image size registration when settings are not yet saved
* Fix - Resolved admin interface loading issue on taxonomy edit pages
* Framework - Updated LESS compiler for compatibility with PHP 8.2 onwards

= 3.7.5 - 2025/06/16 =
* This maintenance release has 1 bug fix and compatibility with WordPress 6.8.1
* Tweak - Tested for compatibility with WordPress 6.8.1
* Security - Escape all variable before output

= 3.7.4 - 2024/07/15 =
* This release has various tweaks for compatibility with WordPress 6.6
* Tweak - Tested for compatibility with WordPress 6.6
* Tweak - Validate and correct block.json based schema from WordPress Block

= Earlier versions =

The full changelog, back to 1.0.0, is in [changelog.txt](https://plugins.svn.wordpress.org/contact-us-page-contact-people/trunk/changelog.txt).

== Upgrade Notice ==

= 3.8.6 =
* This maintenance release has security hardening. Update recommended.

= 3.8.5 =
* This maintenance release has coding standards updates and compatibility with WordPress 7.2.

= 3.8.4 =
* This maintenance release fixes the position of the a3 menu icon in the admin sidebar on WordPress 7.2, and has compatibility with WordPress 7.2.

= 3.8.3 =
* This maintenance release has security hardening and minor bug fixes. Update recommended.

= 3.8.2 =
* This maintenance release has an SEO improvement.

= 3.8.1 =
* This maintenance release has an SEO improvement and security hardening.

= 3.8.0 =
This maintenance release has bug fixes and compatibility with WordPress 7.0

= 3.7.5 =
This maintenance release has 1 bug fix and compatibility with WordPress 6.8.1

= 3.7.4 =
This release has various tweaks for compatibility with WordPress 6.6

= 3.7.3 =
This maintenance release has plugin framework updates for compatibility with PHP 8.1 onwards, a Google Maps Bug fix and compatibility with WordPress 6.4.1

= 3.7.2 =
This release has 1 page validation bug fix and compatibility with WordPress 6.2.1

= 3.7.1 =
This release has a patch for a security vulnerability - please run it now.

= 3.7.0 =
This feature release removes the fontawesome lib and replaces icons with SVGs plus adds Default Topography option to font controls.

= 3.6.3 =
This maintenance release has 1 bug fix

= 3.6.2 =
This maintenance release has a security vulnerability patch, plus compatibility with WordPress major version 6.1.0

= 3.6.1 =
This maintenance release is for compatibility with WordPress major version 6.0 and includes various code tweaks, bug fixes plus tweaks to harden code security.

= 3.6.0 =
This release has a new Google Maps and Google Fonts API Validation features plus compatibility with WordPress major version 5.9

= 3.5.5 =
This maintenance release has a bug fix for compatibility with PHP 8.x

= 3.5.4 =
This maintenance release has code tweaks for WordPress 5.8 compatibility plus Security hardening

= 3.5.3 =
This small maintenance release contains a security patch

= 3.5.2 =
This maintenance release updates 23 deprecated jQuery functions for compatibility with the latest version of jQuery in WordPress 5.7

= 3.5.1 =
* This maintenance release is for compatibility with WordPress 5.7 and Gutenberg 10.0

= 3.5.0 =
This feature release adds the option to add a unique text ID to each Profile. This is for admin use when a Profile has multiple contact cards that have different contact forms.

= 3.4.9 =
This is an important maintenance release that updates our scripts for compatibility with the latest version of jQuery released in WordPress 5.6

= 3.4.8 =
This maintenance release adds a block preview image for block discovery

= 3.4.7 =
This maintenance release has tweaks and a fix for compatibility with WordPress major version 5.6, PHP 7.4.8 and Gutenberg 9.4

= 3.4.6 =
This maintenance release is for compatibility with WordPress major version 5.5 and WooCommerce 4.3.1.

= 3.4.5 =
This maintenance release has a performance tweak, plus compatibility with WordPress 5.4.2, Gutenberg 8.5.1 and WooCommerce 4.3.0

= 3.4.4 =
This maintenance release updates a depreciated email validating function

= 3.4.3 =
This maintenance release is for compatibility with WordPress 5.4, Gutenberg 7.5 and introduces Travis CI build unit testing and fixes for compatibility issue with PHP 7.0 to 7.4

= 3.4.2 =
This maintenance release completes the upgrade to PHP Composer, plus compatibility with WordPress v 5.3.2

= 3.4.1 =
This feature release a full security review plus compatibility with WordPress 5.3.0

= 3.4.0 =
This feature upgrade is a full refactor of the plugins PHP to PHP dependency manager Composer with autoloading plus compatibility with WordPress 5.2.3

= 3.3.0 =
This feature upgrade adds 2 new features. Add profile cards to post and pages via shortcode for legacy editor and via Contact Profile block in the Gutenberg editor

= 3.2.6 =
This is a maintenance upgrade to fix a potentially fatal error conflict with sites running PHP 7.3

= 3.2.5 =
This maintenance update adds support for ALT text on images.

= 3.2.4 =
This maintenance update is for compatibility with WordPress 5.0.2 and PHP 7.3. It also includes performance updates to the plugin framework.

= 3.2.3 =
This maintenance update is focused on a rework of the Google Maps API settings in the plugin, Maps API error notices. It also resolves a display issue with Gravity Forms added by shortcode and compatibility with WordPress 4.9.8, WooCommerce 3.4.4 and Gravity Forms 2.3.3

= 3.2.2 =
This maintenance upgrade is a small tweak for improved compatibility with a3 Lazy Load and WordPress v 4.9.7

= 3.2.1 =
Maintenance update with fixes for when profile card is embedded on a page in shortcode plus tweaks for modal pop up in mobile and added background colour for third party forms pop up

= 3.2.0 =
This is a major upgrade to the Default Email Inquiry form with 7 new features. Upgrade of the modal popup script for enhanced UI and UX

= 3.1.6 =
Maintenance Update. Compatibility with WordPress 4.9.6 and the new GDPR compliance requirements for users in the EU

= 3.1.5 =
Maintenance Update. Fix compatibility issues with a3 Lazy Load and close icon position on popup. Also compatibility with WordPress 4.9.5

= 3.1.4 =
Maintenance Update. Fixed issue with admin settings not saving in version 3.1.3

= 3.1.3 =
Maintenance Update. This version updates the Plugin Framework to v 2.0.2, adds full compatibility with a3rev dashboard and WordPress v 4.9.4

= 3.1.2 =
Maintenance Update. 1 bug fix for bootstrap modal pop up

= 3.1.1 =
Maintenance Update. Update of Bootstrap Modal pop up script - Important - be sure to clear all caching after you run this upgrade!

= 3.1.0 =
Feature Upgrade. Tweaks for compatibility with WordPress major version 4.8.0 plus launch of plugins public Github repo

= 3.0.1 =
Maintenance Update. 3 Code tweaks on new Bootstrap Modal pop up for improved user Experience. No option changes are required, just clear caching to see the changes in the pop up

= 3.0.0 =
Major Feature Upgrade. 10 awesome new features, 6 code improvements and 2 bug fixes for enhanced functionality, performance and compatibility with WordPress v 4.7.5 and PHP 7.0

= 2.3.0 =
Feature Upgrade. Added support for Google Maps API key requirement. Option on Framework Global settings option box on dashboard.

= 2.2.0 =
Feature Upgrade. 3 new features plus 9 tweaks for full compatibility with WordPress major version 4.5

= 2.1.0 =
Feature Upgrade. 2 new features plus 3 Tweaks for full compatibility with WordPress major version 4.4

= 2.0.3 =
Maintenance Upgrade. 2 bug fixes for full compatibility with SEO plugin

= 2.0.2 =
Major Maintenance Upgrade. 5 Code Tweaks plus 4 bug fixes for full compatibility with WordPress v 4.3.0

= 2.0.1 =
Maintenance Upgrade. Version 2.0 upgrade file name change for support for servers that don't support file name syntax 2.0.0.php

= 2.0.0 =
Major Feature Upgrade. Complete rebuild of the plugin with a massive 30 new Features 6 Tweaks and 1 Bug fix. Check the changelog for full details. Check it out on the all new mobile first admin once you have updated

= 1.2.7 =
Important Maintenance Upgrade. 2 x major a3rev Plugin Framework Security Hardening Tweaks

= 1.2.6 =
Maintenance Upgrade. Various Tweaks to harden security plus full compatibility with WordPress Version 4.2.2

= 1.2.5 =
Maintenance Update. 1 Bug fix for full compatibility with PHP caching plugins and full compatibility with WordPress version 4.2.1

= 1.2.4 =
Maintenance upgrade! Code tweaks for full compatibility with WordPress 4.2.0

= 1.2.3 =
Upgrade now for full compatibility with WordPress 4.1.0. Includes Profile page UX tweaks, 2 performance tweaks and 2 bug fixes.

= 1.2.2 =
Update now for small bug fix when Contact Widget is placed in a left aligned sidebar.

= 1.2.1 =
Update now for 2 Contact Us widget code tweaks for improved widget display.

= 1.2.0 =
Major Version upgrade. Upgrade now for full front end conversion to Sass #dynamic {stylesheets} and admin panel to Sass.

= 1.1.4.5 =
Upgrade your plugin now for a Framework code tweak and full compatibility with WordPress Version 4.0

= 1.1.4.4 =
Update now for 2 important framework code tweaks to keep you plugin in tip top running order.

= 1.1.4.3 =
Upgrade now for full compatibility with WordPress version 3.9.1 and launch of Pro Version Free Trail Evaluations.

= 1.1.4.2 =
Important Upgrade! Upgrade now for full compatibility with WordPress version 3.9 and backwards to WP v3.7

= 1.1.4.1 =
Security upgrade. Please update now, 5 security Tweaks, 1 performance Tweak, 1 bug fix and full compatibility with WordPress Version 3.8.1.

= 1.1.4 =
Upgrade now for full a3rev Plugin Framework compatibility with WordPress version 3.8.0 and backwards. New admin interface full mobile and tablet responsive display.

= 1.1.3 =
Scheduled major upgrade of mobile responsiveness of the Profiles email inquiry Default Form, Pop-up tools and success message plus 1 bug fix.

= 1.1.2.2 =
Upgrade now for 1 important bug fix and upgrades to the a3rev Plugin Framework.

= 1.1.2.1 =
! Important. Urgent shortcode bug fix. Please update you plugin now for this fix.

= 1.1.2 =
Upgrade now for an admin panel app interface Radio Switch bug fix on the Android platform

= 1.1.1 =
Upgrade your plugin now for the all new a3rev admin panel app type interface plus Map Marker not showing bug fix.

= 1.1.0 =
Upgrade now for very important conflict with Minify bug fix.

= 1.0.9 =
Upgrade now for great new 'Help' feature - links from each admin page straight to that section of the docs. Plus 5 new tweaks and 2 Bug Fixes.

= 1.0.8 =
Upgrade your plugin now for a Google Map not loading on some sites bug fix.

= 1.0.7 =
Upgrade now for 2 important profiles with no Location Address bug fixes.

= 1.0.6 =
Recommended Upgrade. New improved Mobile and Tablet display and 1 IE7 and IE8 render bug fix.

= 1.0.5 =
Update now for render in IE7, IE8 bug fix.

= 1.0.4 =
Update now for 100% compatibility with WordPress v3.6.0. Includes 3 bug fixes - 3 New 3RD Party Contact form features, 1 new Default Form feature.

= 1.0.3 =
Important Update! Major bug fix. Please upgrade to this version now to fix this and have support added for special characters, Cyrillic Symbols and Chinese Characters.

= 1.0.1 =
Update your plugin now for 3 Bug Fixes to initial release.

