New proposal for splitting sagas: there should be component-specific sagas, and entities-specific sagas that get only called from inside component-specific sagas.

# Reminder: Component state structure

Each component that has some sort of interaction with the API should have a state that contains at least the following properties:

```js
state = {
    requestsStatus : 'pending', // one of 'notStarted', 'pending', 'failed' or 'succeeded'
    errorMessage: 'Some error' // Optional, only used if requestsStatus is set to 'failed'
}
```

# Component-specific sagas:

Component-specific sagas are used to handle all the requests for a given component. As such they aren't really re-usable, there should be roughly one such saga for each component that needs to communicate with the API.

Example for a component called SuperComponent:

```js
import { takeLatest, put, call, select } from 'redux-saga/effects';
import {
  SUPER_COMPONENT_REQUESTS_START,
  SUPER_COMPONENT_REQUESTS_FAILURE,
  SUPER_COMPONENT_REQUESTS_SUCCESS,
} from 'actions/app/super/super-component';

// entities-specific sagas:
import { fetchSuperEntityFlow } from 'sagas/entities/super/fetchSuperEntitySaga';
import { fetchMegaEntityFlow } from 'sagas/entities/mega/fetchMegaEntitySaga';

export function* superComponentRequestsFlow(action) {
  // We wrap all the calls to the entities-specific sagas in a try/catch, so that if one entity-specific saga fails we can display the error message in the component.
  try {
    // Here we call as many entity-specific sagas as needed
    yield call(fetchSuperEntityFlow, action.payload);
    yield call(fetchMegaEntityFlow, action.payload);
  }
  catch (error) {
    // If there's an error, put the 'failure' action, with the error message as payload.
    if (error.statusCode === 401) {
      yield put({
        type: SUPER_COMPONENT_REQUESTS_FAILURE,
        payload: {
          message: 'You are not signed in!',
        },
      });
    }
    else {
      yield put({
        type: SUPER_COMPONENT_REQUESTS_FAILURE,
        payload: {
          message: error.message,
        },
      });
    }
  }
  // If there's no error, put the 'success' action:
  yield put({ type: SUPER_COMPONENT_REQUESTS_SUCCESS });
}

// Component-specific sagas are started by listening to specific actions:
function* superComponentRequestsWatcher() {
  yield takeLatest(SUPER_COMPONENT_REQUESTS_START, superComponentRequestsFlow);
}

export default superComponentRequestsWatcher;
```

### Real example: `ownCollaborationsRequestsSaga.js`

```js
import { takeLatest, put, call, select } from 'redux-saga/effects';

import { SIGNOUT } from 'actions/signoutActions';
import {
  OWN_COLLABORATIONS_START_REQUESTS,
  OWN_COLLABORATIONS_REQUESTS_FAILURE,
  OWN_COLLABORATIONS_REQUESTS_SUCCESS,
} from 'actions/app/dashboard/own-collaborations';

// other sagas:
import { fetchUserFlow } from 'sagas/entities/users/fetchUserSaga';
import { fetchDeckMetadataFlow } from 'sagas/entities/decks/fetchDeckMetadataSaga';
import { fetchUserCollaborationsFlow } from 'sagas/entities/users/fetchUserCollaborationsSaga';

// Selectors:
import { getUserCollaborationsIds } from 'selectors/entities/users';

export function* requestOwnCollaborationsFlow(action) {
  try {
    yield call(fetchUserFlow, action.payload);
    yield call(fetchUserCollaborationsFlow, action.payload);

    const collaborationsIds = yield select(getUserCollaborationsIds, action.payload);

    for (let i = 0; i < collaborationsIds.length; i += 1) {
      // Note to future refactorer:
      // We need a traditional loop because of limitation on `yield`, don't try using .foreach
      const contributionId = collaborationsIds[i];
      yield call(fetchDeckMetadataFlow, contributionId);
    }
  }
  catch (error) {
    if (error.statusCode === 401) {
      yield put({ type: SIGNOUT });
      yield put({
        type: OWN_COLLABORATIONS_REQUESTS_FAILURE,
        payload: {
          message: 'You are not signed in!',
        },
      });
    }
    else {
      yield put({
        type: OWN_COLLABORATIONS_REQUESTS_FAILURE,
        payload: {
          message: error.message,
        },
      });
    }
  }

  yield put({ type: OWN_COLLABORATIONS_REQUESTS_SUCCESS });
}

function* ownCollaborationsRequestsWatcher() {
  yield takeLatest(OWN_COLLABORATIONS_START_REQUESTS, requestOwnCollaborationsFlow);
}

export default ownCollaborationsRequestsWatcher;
```


# Entities-specific sagas

These sagas are small and reusable. They correspond roughly to one API call.
The naming should follow the one of the API calls: fetch<Object>Saga, save<Object>Saga, ...
They are started by being called from component-specific sagas, not through a watcher.

```js
import { put, call } from 'redux-saga/effects';

import { SET_SUPER_ENTITY } from 'actions/entities/super';

import fetchSuperEntities from 'api/fetchSuperEntitiesApi';

// Function to convert the response json into a useable object
function superEntityJsonToObject(superEntity) {
  return { 
     superAttribute1 : superEntity.data.attributes[0],
     superAttribute2 : superEntity.included[0].data,
  }
}

export function* fetchSuperEntityFlow(param) {
  // Make an API call for the desired entities
  const responseSuperEntities = yield call(
      fetchSuperEntities,
      param,
    );
  if (!responseSuperEntities) {
    throw new Error('Received undefined user.');
  }

  // convert the received entities into useable objects
  const superEntities = responseSuperEntities.data.map(superEntityJsonToObject);
  // put the action that adds the entities to the state
  yield put(
    {
      type: SET_SUPER_ENTITY,
      payload: superEntities,
    },
  );
}
```

### real example `fetchUserCollaborationsSaga.js` :

```js
import { put, call } from 'redux-saga/effects';

import { setUserCollaborations } from 'actions/entities/users';

import fetchUserCollaborations from 'api/fetchUserCollaborationsApi';

function collaborationJsonToId(collaboration) {
  return parseInt(collaboration.id, 10);
}

export function* fetchUserCollaborationsFlow(userId) {
  const responseUserCollaborations = yield call(
      fetchUserCollaborations,
      userId,
    );
  if (!responseUserCollaborations) {
    throw new Error('Received undefined user.');
  }
  const collaborations = responseUserCollaborations.data.map(collaborationJsonToId);
  yield put(setUserCollaborations(userId, collaborations));
}
```