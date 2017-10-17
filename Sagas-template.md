New proposal for splitting sagas: there should be component-specific sagas, and entities-specific sagas that get only called from inside component-specific sagas.

# Component-specific sagas:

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

// Selectors:
import { getUserCollaborationsIds } from 'selectors/entities/users';

export function* superComponentRequestsFlow(action) {
  // We wrap all the calls to the entities-specific sagas in a try/catch, so that if one entity-specific saga fails we can display the error message in the component.
  try {
    // Here we call as many entity-specific sagas as needed
    yield call(fetchSuperEntityFlow, action.payload);
    yield call(fetchMegaEntityFlow, action.payload);
  }
  catch (error) {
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
  yield takeLatest(SUPER_COMPONENT_START_REQUESTS, superComponentRequestsFlow);
}

export default superComponentRequestsWatcher;
```