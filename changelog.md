#0.90.12
+ Updated puma to 8.0.4

#0.90.11
+ Chat and WebSocket Echo drop a browser that stops reading (10-second write timeout), so it no longer blocks chat for everyone on that server process or keeps a connection slot forever
+ A closed chat connection always frees its slot, even if telling the room it left fails

#0.90.10
+ The Dependabot version bump also works when the PR is behind main: it merges main in, then takes the next version

#0.90.9
+ Updated websocket-driver to 0.9.2

#0.90.8
+ Dependabot PRs get the VERSION bump and changelog entry automatically

#0.90.7
+ Browser tests keep waiting when an element goes stale (for example, a toast removed while the test checks it) instead of failing right away
+ The login browser tests wait up to 15 seconds for the result message (was 1 second), so slow remote browsers have time to submit the form

#0.90.6
+ Updated rack to 3.2.9 (security fixes)

#0.90.5
+ Made the Live Updates browser test wait longer between updates, so slow remote browsers still see the "Connected" state
+ The Cookie Consent browser test waits for the banner after "Forget my choice"
+ The Toasts browser test keeps the toast up for 5 seconds, so slow remote browsers can read it before it hides

#0.90.4
+ Updated websocket-driver to 0.9.1 and websocket-extensions to 0.3.0

#0.90.3
+ Updated websocket-extensions to 0.2.0

#0.90.2
+ Updated nokogiri to 1.19.5 (security fixes)

#0.90.1
+ Updated rack to 3.2.8 (security fixes)

#0.90.0
+ Added Chat (/chat): users in the same room see each other's messages over a WebSocket, to test with two browsers at once. Rooms with ?room=<name>

#0.89.1
+ Fixed the README markdown: no stray line under the title, `<select>` and `<dialog>` in descriptions show up, and commands are in code blocks

#0.89.0
+ Added a users API for test setup: POST /api/users, DELETE /api/users/:username and POST /api/sessions. Created users log in at /login and expire after an hour
+ /secure shows the logged-in user in #username

#0.88.0
+ Added WebSocket (/websocket): a page that sends messages to an echo server over a WebSocket
+ The top bar shows "powered by Sauce Labs" next to the title
+ The GitHub ribbon is hidden (still in the page), so it no longer covers the flash close link

#0.87.2
+ The title in the top bar links to the home page

#0.87.1
+ Buttons with the success class (e.g. on Toasts) no longer show a broken icon before their text

#0.87.0
+ Added Modern File Download (/download_modern): Blob, fetch and data URL downloads, and Content-Disposition quirks

#0.86.0
+ Added Visual Differences (/visual_diff): small changes turned on from the URL (shift, color, font, hide_logo, typo) for visual testing

#0.85.0
+ Added Accessibility Issues (/accessibility_issues): known axe violations, and a fixed version (?fixed=true)

#0.84.0
+ Added Responsive Layout (/responsive): a menu that becomes a hamburger button below 640px

#0.83.0
+ Added Locale & Time Zone (/locale): a greeting from Accept-Language or ?lang=, and dates and numbers in the browser's locale and time zone

#0.82.0
+ Added Browser Permissions (/permissions): notifications, clipboard and camera access, with each permission's state

#0.81.0
+ Added Cookie Consent (/cookie_consent): a banner that stays until you accept, reject or customize cookies

#0.80.0
+ Added Live Updates (/live_updates): updates pushed with Server-Sent Events (?count=, ?interval=)

#0.79.0
+ Added Slow & Failing API (/slow_api): an API with a chosen delay and 429/500/503 errors, and a page that retries

#0.78.0
+ Added Network & Console (/network_console): requests, console messages, a thrown error and a CSP violation to watch with Selenium BiDi

#0.77.0
+ Added SVG (/svg): click and read shapes and text in an inline SVG chart

#0.76.0
+ Added Pointer Events (/pointer_events): a sortable list, swipe and long press built on pointer events

#0.75.0
+ Added Virtualized List (/virtual_list): 10,000 items with only the visible rows in the DOM

#0.74.0
+ Added SPA Routing (/spa): History API navigation with working Back/Forward and deep links (/spa/about, /spa/contact)

#0.73.0
+ Added Stale Element (/stale_element): a list rebuilt on click or on a timer (?interval=)

#0.72.0
+ Added Form Validation (/form_validation): HTML5 validation in the browser and per-field errors from the server

#0.71.0
+ Added Custom Dropdown (/custom_dropdown): an ARIA combobox and listbox built from divs

#0.70.0
+ Added Date & Time Pickers (/date_pickers): native date and time inputs and a JavaScript calendar widget (?month=YYYY-MM)

#0.69.0
+ Added Autocomplete (/autocomplete): debounced suggestions from the server (/autocomplete/suggestions, ?delay=) picked with the keyboard or mouse

#0.68.0
+ Added Toasts (/toasts): notifications that hide themselves after a time you set (?duration=)

#0.67.0
+ Added Native Dialog (/dialog): modal and non-modal <dialog> with Escape and form buttons

#0.66.0
+ Added Advanced Iframes (/iframes_advanced): a sandboxed frame that acts like cross-origin, a srcdoc frame and an iframe inside shadow DOM

#0.65.0
+ Added Advanced Shadow DOM (/shadowdom_advanced): nested and closed shadow roots, slots and a form-associated custom element

#0.64.0
+ Upgraded jQuery from 1.11.3 to 3.7.1 on every page. jQuery UI stays 1.11.4, so the JQuery UI menu markup is the same
+ /dynamic_controls uses the shared jQuery instead of loading jQuery 1.10.2 from Google
+ Removed /js/vendor/jquery-1.11.3.min.js

#0.63.1
+ Page chrome accessibility: landmarks (main, contentinfo, messages region), a skip link, a visible keyboard focus ring and a label on the flash close link
+ Examples that are meant to be bad stay as they are

#0.63.0
+ Home page: a filter box and a short description under each example. The list of links and the text of each item are the same
+ Home page uses the full width, with up to 4 columns; every item takes two lines and shows its full text on hover
+ README lists the description of each example

#0.62.4
+ Uploaded files are deleted after an hour, and only the newest 100 are kept. The sample files always stay

#0.62.3
+ The JQuery UI menu download route only serves files from its own folder, like the other download routes

#0.62.2
+ Footer links to Elemental Selenium over https

#0.62.1
+ File Upload keeps only letters, digits, dot, dash and underscore in file names; other characters become "_"
+ File Download and Secure File Download escape the file names they list

#0.62.0
+ New look based on saucelabs.com: colours, fonts (Atkinson Hyperlegible Next, Fraunces), top bar, buttons, forms, tables and a matching GitHub ribbon
+ Only CSS and the page chrome changed: every id, class, text and URL of the examples is the same

#0.61.0
+ Added Radio Buttons (/radio_buttons). Fixes #70
+ Added Read-only Inputs (/readonly). Fixes #44
+ Added Two-Factor Login with a one-time code in a password field (/two_factor). Fixes #82
+ Added Large Form with many field types and good, bad and missing ids (/large_form). Fixes #43
+ Added Canvas you click and type into (/canvas). Fixes #41
+ File Download always lists sample files: textfile.txt, sample.csv, sample.json and sample.pdf. Fixes #20
+ File Upload rejects programs (.exe, .dll, .sh, ...) and files over 2 MB. Fixes #53
+ File Upload without a file still returns 500, now with an explanation
+ File Upload escapes the file name it shows
+ README lists every page, including the ones reached from other examples
+ Releases: every merged pull request bumps VERSION and is tagged automatically after deploy

#0.60.0
+ Added a Multiple Select Dropdown example (/multiple_dropdown) (PR #55)
+ Fixed /dynamic_controls showing more than one "Wait for it..." loading bar; the bar is still hidden (not removed) when loading ends (PR #88, fixes #46)
+ README no longer shows the version; see this changelog

#0.59.0
+ Upgraded to Ruby 4.0, Sinatra 4, Rack 3 and puma (Heroku stack heroku-26)
+ Fixed /tinymce (read-only on Tiny Cloud): self-hosted TinyMCE 6.8.6 with the TinyMCE 5 skin
+ Fixed /jqueryui/menu loading scripts over http
+ Released /subdirectories
+ Forgot Password sends email through configurable SMTP, rate-limited
+ Uploads can no longer overwrite the bundled files
+ Fork ribbon points to saucelabs/the-internet
+ Footer: Powered by Elemental Selenium and Sauce Labs
+ Added an HTTP contract suite and a Selenium 4 browser suite running on Sauce Labs
+ CI on GitHub Actions deploys main to Heroku and publishes ghcr.io/saucelabs/the-internet
+ Documented the release process; `rake release` tags main with VERSION

#0.58.0
+ Added /shadowdom example (PR #45)

#0.57.0
+ Added sitemap

#0.56.0
+ Changed /context_menu to fire a JS alert on a context click. Fixes #12
+ Added an input field to the key_presses example, and simplified its JS

#0.55.0
+ Made it so the example on /dropdown dynamically updates the "selected" attribute to the currently selected option

#0.54.0
+ Added an example for digest authentication

#0.53.0
+ Added an example to demonstrate a number input

#0.52.0
+ Added an example to demonstrate a display ad shortly after page load (/entry_ad)
+ Added an example to easily add and remove elements from the page (/add_remove_elements/)

#0.51.0
+ Added an async enable/disable element example to /dynamic_controls

#0.50.1
+ Updates to README.template and README.md

#0.50.0
+ Pulled in PR for Horizontal Slider (thanks [pittgoose](https://github.com/pittgoose)!)

#0.49.5
+ Removed missed dependency that was causing a production outage

#0.49.4
+ Removed unused Gems from Gemfile
+ Specify Ruby version number in Gemfile

#0.49.3
+ Added MIT license to project
+ Cleaned up unused configurations for NewRelic and TravisCI

#0.49.1
+ Added /exit_intent example which triggers a modal dialog when the mouse leaves the viewport window

#0.48.4
+ Fixed broken sorting functionality on /tables

#0.48.3
+ Added footer to all pages with "Power by" info

#0.48.2
+ Added a Rake task to cleanup uploads directory

#0.48.1
+ Fixed a typo on /infinite_scroll
+ Adjusted the duration for the floating menu to follow the user scroll from 400 ms to 1 ms

#0.48.0
+ Added an /infinite_scroll example
+ Added a /floating_menu example

#0.47.1
+ Made it so the last row of /dynamic_content when viewing it in static mode will have a unique image on each page refresh

#0.47.0
+ Updated file upload so you can drag/drop a file from outside of the browser. Updated jQuery in the process, and added jQuery-UI
+ Made it so all of the copy in /shifting_content/list is static, while preserving the dynamic order on page refresh

#0.46.0
+ Added parameter to /dynamic_content that can make some of the list items static
+ Updated parameter copy on /shifting_content/image that tells users how to load a simple image
+ Added a new /shifting_content example with dynamic list data that has a recurring value which persists and moves around

#0.45.1
+ Updated /checkboxes checkbox field text to be more accurate

#0.45.0
+ Updated /checkboxes so it auto updates the markup to denote which checkboxes are checked

#0.44.1
+ Fixed /tables sorting

#0.44.0
+ Updated Font Awesome version and its icon usage in /login

#0.43.1
+ Added /nested_frames back to the examples list

#0.43.0
+ Updated new window example so the page title is more descriptive on the new window that gets loaded

#0.42.0
+ Changed the typo example so the typo appears at the end of the sentence
+ Added a more detailed image for the shifting image example with URL parameter option to display the simpler one instead

#0.41.0
+ Split /shifting_content into a main page with two sub-examples (menu element and images, respectively)
+ Added a new example that demonstrates typos randomly appearing on each page load

#0.40.2
+ Added some semantic markup on the /dynamic_content page to make it easier for targeting individual rows in automated tests.

#0.40.1
+ Fixed a bug in the /shifting_content random example and down-sized it all down to one route that handles all use cases (e.g., normal, random, and specified pixel count). Also added helper text with links to the view

#0.40.0
+ Made is so the number of pixels can be specified in the URL for /shifting_content and /shifting_content/random

#0.39.0
+ Pulled in the pull request for a dynamic controls example

#0.38.4
+ Added a /shifting_content/random to load the shift randomly for simpler automated visual testing

#0.38.3
+ Updated /shifting_content so it alternates the shift on each page load rather than randomly

#0.38.2
+ Changed pixel shifting on /shifting_content from 20 to 25 pixels

#0.38.1
+ Removed pixel specification by URL from /shifting_content
+ Reworked the example in /shifting_content so it leverages a menu bar that has a rogue button from time to time

#0.38.0
+ Updated shifting content so it defaults to 10 pixels, but can be changed in the URL by adding a /number (e.g., /shifting_content/100)
+ Added an example for disappearing/reappearing elements on each page load

#0.37.1
+ Added missing gem to Gemfile
+ Updated buttons on /challenging\_dom so there are fewer and their text changes on each page load

#0.37.0
+ Small copy tweak to /dynamic_content
+ Added body text that shifts by 1 pixel to /shifting_content
+ Added /challenging_dom example

#0.36.1
+ Fixed a small rendering issue on /dynamic_content

#0.36.0
+ Added 2 examples to help aid with automated visual testing.

1. Loads dynamic text and images on each page refresh
2. Renders the page contents off by a few pixels

#0.35.1
+ Added secure file downloads to the examples list

#0.35.0
+ Added an example for broken images

#0.34.0
+ Added an example that demonstrates a slow loading resource

#0.33.3
+ More of the same -- found some more external resources that needed to be brought internally due to latency (CSS and JS files)

#0.33.2
+ Pulled the GitHub ribbon image to the repo to avoid latency issues when running on slow connections

#0.33.1
+ Added a unique ID to the context menu example for easier scoping
+ Also added a note to the context menu example stating that it currently only works in Firefox (and linked to the open issue for it)

#0.33.0
+ Fixed invalid markup per issue #11
+ Added an example for right-click menu additions (a.k.a. context menus)

#0.32.0
+ Added key presses example

#0.31.0
+ Updated upload example to not assume an image was being uploaded. So now it just lists the file that was uploaded.

#0.30.0
+ Reworked /frames so now it is a guide page with links to /nested_frames and /iframe

#0.29.0
+ Added [JQuery Growl](http://ksylvest.github.io/jquery-growl/) to public assets (CSS and JavaScript)

#0.28.2
+ Fixed bogus alt text in /hovers example

#0.28.1
+ Updated /hovers markup to be more semantic

#0.28.0
+ Added hovers example
+ Added /tinymce WYSIWYG Editor example to main list
+ Cleaned up old test harness remnants

#0.27.1
+ Added missing configuration changes needed for newrelic support

#0.27.0
+ Added newrelic coverage for the production app

#0.26.0
+ Added a checkbox example, with one checked and one unchecked

#0.25.3
+ Added more info to the forgot password example email, noting that login could be tested at /login -- and provided credentials

#0.25.2
+ Changed the from e-mail on the forgot password example

#0.25.1
+ Added a forgot password example
+ Skipped 0.25.0 due to a naming conflict

#0.24.2
+ Added missing example (dropdowns) to list of available examples

#0.24.1
+ Updated the readme

#0.24.0
Release date: February 25, 2014

+ Added a drag and drop example

#0.23.0
Release date: January 23, 2014

+ Changed the username and password values in the Login example

#0.22.15
Release date: January 21, 2014

+ Added a class to the table header of the large DOM example

#0.22.14
Release date: January 21, 2014

+ Added more class markup to the siblings in the large DOM example for easier traversing

#0.22.13
Release date: January 21, 2014

+ Added a header to the table in the large DOM example

#0.22.12
Release date: January 21, 2014

+ Added top level markup for each of the large DOM examples

#0.22.11
Release date: January 20, 2014

+ Added a table example and reworked the siblings example (in the large DOM example)

#0.22.10
Release date: January 20, 2014

+ Fixed indenting in the large DOM example so it happens at the correct level for each tier

#0.22.9
Release date: January 20, 2014

+ Fixed a typo in the markup in the large DOM example

#0.22.8
Release date: January 20, 2014

+ Updated more of the large DOM example's markup

#0.22.7
Release date: January 20, 2014

+ Made the IDs unique on the large DOM example

#0.22.6
Release date: January 20, 2014

+ Added markup for the no siblings case in the large DOM example

#0.22.5
Release date: January 20, 2014

+ Updated the siblings example of the large DOM example

#0.22.4
Release date: January 20, 2014

+ Lowered the default nested value to 50 for the large DOM example
+ Also made the large DOM example dynamic by accepting a number for nested levels in the URL ('e.g., /large/100')

#0.22.3
Release date: January 20, 2014

+ Fixed ribbon rendering issues

#0.22.3
Release date: January 20, 2014

+ Reduced the nested levels in the Large & Deep DOM example from 500 to 100 to make it more manageable for browser inspection.
+ Small bit of refactoring in the Large & Deep DOM example to pull out hard coded values into a variable
+ Added 'Fork Me On Github' to every page

#0.22.1
Release date: January 20, 2014

+ Reworked the Large & Deep DOM example to use simple divs instead of a table

#0.22.0
Release date: January 20, 2014

+ Added a Large & Deep DOM example
+ Added 'Fork Me On GitHub' ribbon to homepage

#0.21.2
Release date: December 11, 2013

+ Added helpful CSS selectors around coordinates and the map link

#0.21.1
Release date: December 11, 2013

+ Added a link to Google Maps for the latitude and longitutde on Geolocation

#0.21.0
Release date: December 11, 2013

+ Added Geolocation

#0.20.4
Release date: November 8, 2013

+ Pluralized table example (in name and URL path)

#0.20.1, 0.20.2, 0.20.3
Release date: November 8, 2013

+ Fixed JavaScript errors in IE for the Data Table example

#0.20.0
Release date: November 8, 2013

+ Added a second Data Table that has Class and ID attributes to group like data together

#0.19.0

Release date: November 8, 2013

+ Added an example of a Data Table that is sortable

#0.18.0

Release date: October 25, 2013

+ Broke apart the Dynamic Loading example into 2 examples and a base description page to help account for different automation use cases

#0.17.2

Release date: October 25,2013

+ Changed the method used to hide elements on load in the Dynamic Loading example (from JQuery to CSS) which fixes a small flit of the hidden text when initially rendering the page.


#0.17.1

Release date: October 25, 2013

+ Increased the time to display the loading bar on the Dynamic Loading example from 1 second to 5 seconds


#0.17.0

Release date: October 24, 2013

+ Added available examples with links to the Index page
+ Added a Rake generator to create markdown and HTML versions of examples and their URLs from a central CSV file (sorted alphabetically by title) and inject them where needed
+ Renamed javascript_alert to javascript_alerts since there are multiple examples in one
+ Added a missing view for the Multiple Windows example
+ Added a Dynamic Loading example


#0.16.0

Release date: October 11, 2013

+ Pulled in JavaScript Alerts pull request


#0.15.1

+ Added missing gem to Gemfile (compass)
+ Added Ruby version to Gemfile (1.9.3)


#0.15.0

Release date: September 26, 2013

+ Added form authentication
+ Updated styles
+ Added basic test framework with ckit


#0.14.0

Release date: September 16, 2013

+ Pulled in pull requests from jimevans (Thank you!) for JavaScript onload event errors and redirection.


#0.13.0

Release date: September 14, 2013

+ Added heroku app links to the readme


#0.12.0

Release date: September 14, 2013

+ Added HTTP Status Codes (/status_codes) that is dynamic (/status_codes/200, /status_codes/404, etc.)


#0.11.0

Release date: September 8, 2013

+ Copy tweak on initial A/B test example
+ Added 2 new views for A/B opt-in examples


#0.10.0

Release date: September 3, 2013

+ Secure File Downloads with Basic Auth


#0.9.1

Release date: August 14, 2013

+ Added trailing slash to support to the basic auth URL


#0.9.0

Release date: August 14, 2013

+ Added a basic auth example


#0.8.3 & 0.8.4

Release date: August 13, 2013

+ Changed the heading text of the abtest view to more clearly demonstrate when no A/B test has been set or if an opt-out has occurred


#0.8.2

Release date: August 13, 2013

+ Small text change to the view


#0.8.1

Release date: August 13, 2013

+ Moved the Optimizely Javascript to the proper location (the head tag of the layout)
+ Added helper test to the abtest view


#0.8.0

Release date: August 13, 2013

+ Added an A/B Testing View that works with Optimizely


#0.7.2

Release date July 29, 2013

+ Added an updated NewRelic config yaml file


#0.7.1

Release date July 29, 2013

+ Added NewRelic Monitoring
+ Added a missing refesh link to the notification message view


#0.7.0

Release date July 29, 2013

+ Added notification flash messages
