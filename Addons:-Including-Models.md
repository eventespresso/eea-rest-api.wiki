By default, EE4 models that are [registered via EE_Register_Model or EE_Register_Addon](http://developer.eventespresso.com/docs/registering-addons/) will be added to the API (see `EED_REST_API::__register_model_routes()`).
This means the model will automatically be added to the WP-API index, and to the meta links on each entity returned, and will be queryable. 

For example, if you have an addon that registers a new model called `EEM_Bouncer` (so you can define bouncers to get rid of shady characters), and `EEM_Bouncer` has and belongs to many `EEM_Event`, then the following API routes will automatically be added:

1. wp-json/ee4/v2/bouncers
1. wp-json/ee4/v2/bouncers/{id}
1. wp-json/ee4/v2/bouncers/{id}/events
1. wp-json/ee4/v2/events/{id}/bouncers

Also, when querying for events, you can include the events' bouncers with a query like this: `wp-json/ee4/v2/events?include=Bouncer`.

If you don't want a model to appear in the API, you can use the hooks `FHEE__EED_REST_API___register_model_routes` and `FHEE__EE_Models_Rest_Read_Controller__create_entity_from_wpdb_results__entity_before_innaccessible_field_removal` to remove them.