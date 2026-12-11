=== FreedomTranslate WP ===
Contributors: thefreedom
Tags: translate, multilingual, libretranslate, localization, language
Requires at least: 5.0
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 2.4.5
License: GPLv3 or later
License URI: https://www.gnu.org/licenses/gpl-3.0.html

Translate your WordPress site on-the-fly using LibreTranslate (local or remote) with caching, language detection, and admin options.

== Description ==

FreedomTranslate WP is a lightweight plugin that translates your frontend WordPress content in real-time using a self-hosted instance of LibreTranslate or similar engine with remote URL and with API.

**Features include:**
* Real-time translation of posts, pages, titles, and other frontend content
* Caching system to reduce API requests
* Exclude posts or pages from translation via checkbox
* Admin settings for selecting available languages, managing cache, and excluded words
* Language selector via shortcode `[freedomtranslate_selector]`
* HTML-aware translation
* Works entirely offline with your own LibreTranslate instance or with a remote URL

No need for external APIs or translation keys — 100% self-hosted.

== Installation ==

1. Download and extract the plugin zip
2. Upload the folder to `wp-content/plugins/freedomtranslate-wp`
3. Activate the plugin from the Plugins admin page
4. Make sure LibreTranslate is running (default: http://localhost:5000)
5. Optional: go to **Settings > Freedom Translate** to configure

== Usage ==

* Use `[freedomtranslate_selector]` shortcode to show the language switcher
* Set words to exclude from translation via settings page
* Exclude specific posts/pages by checking the box in the editor sidebar
* Cache can be cleared from settings

== Frequently Asked Questions ==
= Can i setup permalinks? =
Yes! You can activate or deactivate permalinks (for example example.com/blog/it/hello-world) in the admin panel of the plugin

= Can i use Google API translator? =
Yes! You can also use your Google Translator API to translate in a professional way without AI inference or consuming local resources

= Can I use Ollama installed in local or via API? =
Yes! You can use your own installation of ollama with an ai model to translate text; system prompt are already set. You can also use a custom python script or a remote API.

= Can I use a remote LibreTranslate server? =  
Yes! You can change the API URL and port in the plugin settings to use a local or remote server. Remember that the libretranslate server reuire an API key

= What happens if LibreTranslate or AI is not reachable? =  
The original untranslated text will be shown.

== Screenshots ==

1. Admin panel to select various settings
2. Admin panel to select languages and excluded words
3. Admin panel queue monitor (when you start translation here will be show the progress)
4. Admin panel direct translation (to start the post translation manually with the link)

== Changelog ==

= 2.4.5 =
Bump version to 2.4.5 and update language Handling

= 2.4.4 =
Update plugin version to 2.4.4 and fixed gutemberg blocks

= 2.4.3 =
Update plugin version to 2.4.3 and refactor URL Handling

= 2.4.1 =
Added add OpenAI/MLX-LM engine

= 2.4.0 =
Added role-based credits system, author language limits, and remove on-visit translation (v2.4.0)

= 2.3.2 =
Performance fix and version bump

= 2.3.1 =
Performance and security fix and version bump

= 2.3.0 =
Enhance API translation with retry logic and version bump

= 2.2.9 =
Enhance formatting space protection and update version

= 2.2.7 =
Bump version to 2.2.7 and add AI label options

= 2.2.6 =
Updated version to 2.2.6 and enhance cron Handling

= 2.2.4 =
Updated version number and enhanced shortcode and Gutenberg block protection in translation process.

= 2.2.3 =
Updated version to 2.2.3 and enhanced regex for Gutenberg block protection.

= 2.2.2 =
Updated version number and added functions to protect and restore Gutenberg block comments during translation.

= 2.2.1 =
Updated version number to 2.2.1 and refined prompt strings for translation functionality.

= 2.2.0 =
Updated version number to 2.2.0 and made several improvements to the Ollama API integration, including re-declaring source and target variables for better prompt handling and ensuring JSON payload is correctly formatted.

= 2.1.9 =
Bump version to 2.1.9 and updated ollama API url handling

= 2.1.8 =
Bump version to 2.1.8 and update filters

= 2.1.6 =
Updated version to 2.1.6 and added checkbox columns and bulk actions for table

= 2.1.5 =
Updated version to 2.1.5 and enhanced language management UI.

= 2.1.4 =
Bump version to 2.1.4 and enhance URL handling

= 2.1.3 =
Bump version to 2.1.3 fixed the rpogress bar in the queue monitor tab

= 2.1.2 =
Bump version to 2.1.2 added the new ollama option to talk directly with ollama

= 2.1.1 =
Bump version to 2.1.1 added num_predict with a formula to stop model allucinations for ollama

= 2.1.0 =
Bump version to 2.1.0 improved the panic button feature

= 2.0.9 =
Bump version to 2.0.9 improved the queue system

= 2.0.8 =
Bump version to 2.0.8 added what to translate in the queue table

= 2.0.6 =
Bump version to 2.0.6 fixed bugs and improved features

= 2.0.5 =
Bump version to 2.0.5 ready 100% for WordPress 7.x

= 2.0.4 =
Bump version to 2.0.4 and added the manual transation in the edit post metabox

= 2.0.2 =
Bump version to 2.0.2 and enhance meta box Handling

= 2.0.1 =
Update version to 2.0.1 and improve scheduling logic

= 2.0.0 =
Bump version to 2.0.0 improved functionalities and added new features for the translation queue

= 1.9.9 =
Refactor translation progress handling and update version

= 1.9.8 =
Update version to 1.9.8 fixed excerpt and title in home and extend cache duration

= 1.9.6 =
Bump version to 1.9.6 and update language Handling

= 1.9.5 =
Updated to 1.9.5 and added WordPress locale with translation improvements

= 1.9.4 =
Update version to 1.9.4 and replace wp_rand()

= 1.9.3 =
Update version to 1.9.3 and add job cancellation

= 1.9.2 =
Bump version to 1.9.2 and update job Handling

= 1.9.1 =
Bump version to 1.9.1 and improve job status Handling

= 1.9.0 =
Updated plugin version to 1.9.0 and added API timeout settings.

= 1.8.9 =
Bump version to 1.8.9 and update progress display, enhance languages tab with shortcode instructions

= 1.8.8 =
Bump version to 1.8.8 and update database version

= 1.8.6 =
Bump version to 1.8.6 and update static string Handling

= 1.8.5 =
Bump version to 1.8.5 and add strict manual mode

= 1.8.4 =
Bump version to 1.8.4 updated chunk size limit, improved queue tables and buttons

= 1.8.3 =
Bump version to 1.8.3 added chunk size option and improved table of queue monitor

= 1.8.2 =
Update version to 1.8.2 and adjust timeouts

= 1.8.1 =
Fixed the translation of menu items; fixed the translation chunks for performance (now 500)

= 1.8.0 =
Major Refactor: Custom DB engine, concurrency limits, and WP_List_Table

Features:
Migrated from volatile transients to a robust custom database table (freedomtranslate_cache) for reliable state and queue management.
Implemented strict concurrency limits for background translation workers to prevent server overload.
Replaced external DataTables CDN with native WP_List_Table, ensuring full GDPR compliance and native WordPress UI integration.
Added native database search functionality to the Translated Posts Registry.
Added "Start Now" (VIP pass) and "Cancel" actions for granular control over individual pending translations.
Upgraded the "Panic Button" to safely kill background workers and accurately clear orphaned database chunks.

Refactor:
Completely removed legacy cleanup scripts and heavy direct queries on the wp_options table.
Consolidated redundant the_content filters for automatic language selector injection.
Optimized UI state rendering to accurately reflect pending, processing, and completed statuses.

Fixes:
Resolved a critical infinite loop bug related to database version checking on admin_init (moved to plugins_loaded).

= 1.6.8 =
*Bump version to 1.6.8 and cleaned-up the code

= 1.6.6 =
*Bump version to 1.6.6 and improved translation with concurrency feature (round-robin)

= 1.6.5 =
*Bump version to 1.6.5 and improve translations

= 1.6.4 =
*Bump version to 1.6.4 block translation without divide html

= 1.6.3 =
*Bump version to 1.6.3 fixed for the checkbox translate on save

= 1.6.2 =
*Bump version to 1.6.2 improved the plugin

= 1.6.1 =
*Bump version to 1.6.1 added custom table for cache

= 1.6.0 =
*Bump version to 1.6.0 officially confirm all new features, added the cache purge of one post/page

= 1.5.9 =
*Bump version to 1.5.9 fixed the anti-bot shield

= 1.5.8 =
*Bump version to 1.5.8 added the possibility to block bots from trigger automatic translations of post/pages

= 1.5.6 =
*Bump version to 1.5.6 added the cron manageent and the pani button to reset all cron

= 1.5.5 =
*Bump version to 1.5.5 update admin ui interface, added the option to auto-translate when save new post or edit posts, improve functionalities

= 1.5.3 =
*Bump version to 1.5.3 and update translation logic

= 1.5.2 =
*Bump version to 1.5.2 and enhance HTML handling in translation function.

= 1.5.1 =
*Bump version to 1.5.1, add auto-inject option, and improve async translation handling.

= 1.5.0 =
*Added background translation with safe chunks - Fixed language cookie - General fixes

= 1.4.9 =
* Update to version 1.4.9 - Fixed the exclusion of translation in page with google translator

= 1.4.6 =
* Update to version 1.4.6 - Fixed saving of the api url field (no cache)
* Added chunck translation for performances

= 1.4.4 =
* Update to version 1.4.4 - Multiple translation services and improvements

= 1.4.3 =
* Addedd uninstall procedures (cache and options deleted on uninstall)

= 1.4.2 =
* Improved placeholder for pre-processing words to not translate

= 1.4.1 =
* Edit name

= 1.4.0 =
* Improved casing and excluded word handling
* Added admin option to change API URL
* Updated language list

= 1.3.0 =
* Added language selector shortcode
* Added option to exclude pages/posts
* Improved admin UI

= 1.2.0 =
* Switched to HTML-aware translation
* Improved translation accuracy

= 1.0.0 =
* Initial release

== Upgrade Notice ==

= 1.4.0 =
Recommended update for better performance and casing preservation.

== License ==

GPLv3 or later. See LICENSE.txt for full license.

== Disclaimer ==

This plugin is not affiliated with or endorsed by LibreTranslate or its developers.
"LibreTranslate" is a collaborative open source project. The name is used solely to describe the API that this plugin interacts with.

== Development ==

Contribute or report issues on GitHub:  
https://github.com/OskarCosimo/FreedomTranslate-WP