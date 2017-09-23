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