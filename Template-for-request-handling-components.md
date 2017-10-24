# State shape

Every component that communicates with the backend should have at least these two properties in it's dedicated state branch:

```js
componentName : {
    requestsStatus : 'pending', // one of 'notStarted', 'pending', 'failed' or 'succeeded'
    errorMessage: 'Some error' // Optional, only used if requestsStatus is set to 'failed'
}
```

# Higher-order-component

There is a higher-order-component that takes care of displaying the right thing depending on the status of the requests.

Example:
```js
import RequestStatusHOC from 'lib/RequestsStatusHOC';

class OwnCollaborations extends React.Component {
  componentWillMount() {
    /* start sagas ... */
  }

render() {

    const { requestsStatus, errorMessage } = this.props.ownCollaborationsState;

    return (
        <RequestStatusHOC
          requestsStatus={requestsStatus}
          pending={() => <p> Loading collaborations</p>} // What to display if the requests are pending. This can be replaced by a dedicated component (see below for example).
          notStarted={() => <p> Loading collaborations</p>}
          failed={() => <ApiError message={errorMessage} />} // Same as above but using a dedicated component
        >
          // This is what gets displayed when the requests succeeded
          <UserCollaborations
            authState={this.props.authState}
            entities={this.props.entities}
            userId={this.props.authState.id}
          />
        </RequestStatusHOC>
    );
  }
}
```


To encourage using this method, here's what the render method for the exact same result looked like before:

```js
render() {
    const { requestsSucceeded, startedRequests, errorMessage } = this.props.ownCollaborationsState;

    const isFirstRender = !startedRequests && !requestsSucceeded && !errorMessage;
    let toDisplay;

    if (isFirstRender || startedRequests) {
      toDisplay = <p> Loading ... </p>;
    }
    else if (!this.props.ownCollaborationsState.startedRequests
              && this.props.ownCollaborationsState.errorMessage) {
      toDisplay = <p>{this.props.ownCollaborationsState.errorMessage}</p>;
    }
    else {
      toDisplay = (<UserCollaborations
        authState={this.props.authState}
        entities={this.props.entities}
        userId={this.props.authState.id}
      />);
    }
    
    return (
        {toDisplay}
    );
}
```