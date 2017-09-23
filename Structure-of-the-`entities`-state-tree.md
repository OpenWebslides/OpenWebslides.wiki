# Here follows a description of the different branches of the state tree.

## Decks:
```js
    decks: {
      byId: {
        '1': {
          id: '1', // unique identifier for the deck. Equivalent to the deck's ID in the backend.
          slideIds: ['1-0', '1-1', '1-4', '1-4'], // List of slides in the deck. They should all be of the form deckId]-[slideNumber]
          slideSequence: 4, // Amount of slides in the deck????
          meta: {
            authorId: 32, // User ID for the owner of the deck
            title: 'Test deck',
            description: 'a really nice deck',
            collaboratorsIds: [1,5,6], // Id of people that have write access to the deck
            conversationsIds: [4,6,46], // Id's of the conversations on that deck
          },
        },
      },
    }
```

## Slides:
```js
    slides: {
      byId: {
        '1-0': {
          id: '1-0', // Slide id, see above for the format
          level: 1, // Section level for chapters in the print view.
          contentItemIds: ['53-1-0', '53-1-1', '53-1-2', '53-1-5'], // Content-item id's, see below for the format.
          contentItemSequence: 4, // amount of content-items in the slide???
          meta: {}, // ??
        },
      },
    },
```

## Content-items:

```js
    contentItems: {
      byId: {
        '1-0-1': {
          id: '1-1-0',// Id of the content-item. Generated (for now) with the format [deckId]-[slideNumber]-[contentItemNumber]
          contentItemType: TITLE, // Type of the content-item. See dedicated page for a list of content item types.
          viewType: LIVE,  // Wether it's for presentations (LIVE) or for the course mode (COURSE).
          // The remaining attributes depend on the contentItemType, so see the dedicated page for more details on that.
       }
    }
};
```

## Users
```js
users: {
      byId: {
        '2': {
          id: '2',
          firstName: 'Luca',
          lastName: 'Dorigo',
          collaborations: [5], // Id's of the decks of with the user is marked as 'collaborator' (edit privileges)
          decks: [1,3] // Id's of the user's own decks
        }
      }
    },
```

## Conversations:
```js
conversations: {
  byId: {
    '1': {
      id: '1', // Conversation Id, as stored in the backend
      commentCount: 2, // Amount of comments in the conversation
      createdTimeAgo: '5 days ago',
      text: 'Please tell me!',
      title: 'What is a microscope?',
      contentItemId: '5-0', // Id of the content-item on which the conversation was made, currently it's a slide id
      rating: 0,
      rated: false,
      secret: false,
      edited: false,
      flagged: false,
      deleted: false,
      conversationType: 'question', // One of 'question' or 'comment'
      byCurrentUser: true,
      user: { // Should store the user id instead...
        firstName: 'Luca',
        lastName: 'Dorigo'
      }
   }
}
```

## Conversation Comments:

```js
 conversationComments: {
      byId: {
        '2': {
          id: '2',
          conversationId: '1',
          contentItemId: '5-0',
          rating: 0,
          rated: false,
          secret: false,
          edited: false,
          flagged: false,
          deleted: false,
          text: 'It\'s a cool thing.',
          byCurrentUser: true,
          user: {
            firstName: 'Luca',
            lastName: 'Dorigo'
          },
          createdTimeAgo: '5 days ago'
        },
    }
}
```