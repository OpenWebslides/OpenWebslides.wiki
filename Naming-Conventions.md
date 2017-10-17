# Actions

Actions can be either destined to act on the entities part of the state (the 'data'), or on ui-components state.

General notes: 
* Never dispatch actions directly, _always_ use action creators


## For components:

   * `<componentName>_REQUESTS_START` (start the saga, set the component state to "pending")
   * `<componentName>_REQUESTS_FAILURE` (set an error message in the component state)
   * `<componentName>_REQUESTS_SUCCESS` (set the component state to "succeeded")

## For entities:

### Local operations
   * `ADD_<ObjectName>` (add locally)
   * `UPDATE_<ObjectName>` (update locally)
   * `DELETE_<ObjectName>` (delete locally)
   * `SET_<ObjectName(s)>` (set existing objects in local state after fetching them from the API)

### Remote operations
   * `FETCH_<ObjectName>` (fetch from api)
   * `CREATE_<ObjectName>` (create in api)
   * `SAVE_<ObjectName>` (update in api)
   * `DESTROY_<ObjectName>` (destroy in api)

# Reducers

General notes:
* Every `case` of the `switch` should call a function dedicated to that `case`. This way we keep the `switch` part clean and readable.

# Sagas: 

See [Saga Template](+Sagas+Template) for information on the general structure of sagas.
Regarding naming, they should follow the naming of the actions:

* Component-specific sagas:
  `<ComponentName>RequestsSaga.js`

* Entities-specific sagas:
  `<fetch|create|save|destroy><ObjectName>Saga.js`

# API calls:

Same as for sagas, they should follow the naming of the actions:

`<fetch|create|save|destroy><ObjectName>Api.js`