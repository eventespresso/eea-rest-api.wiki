The Event Espresso REST API is intended to allow client-side JavaScript, and apps on different servers, to be able to interact with the WordPress Plugin Event Espresso.
It is built on WordPress, [Event Espresso 4](http://eventespresso.com) and the[WP API](http://wp-api.org/#rest-api_about); however once the WP API is merged into WordPress core, it is anticipated that this Event Espresso REST API will likewise be merged into Event Espresso 4 core.

Other WordPress plugins that intend to use Event Espresso 4 data server-side (in the PHP code) generally do not need to use the API, and can instead use Event Espresso 4's models, config, and other modules directly. Check out [developer.eventespresso.com](http://developer.eventespresso.com/ee-plugin/event-espresso-core/) for tutorials on how to use many of these systems.

Example applications could include:
- JavaScript and HTML snippets that could be pasted onto non-WordPress sites that could list events from Event Espresso
- mobile applications for signing attendees into events in Event Espresso
- WordPress plugin that controls Event Espresso data entirely client-side