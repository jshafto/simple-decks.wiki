# State shape
```javascript
{
  entities: {
    decks: {
      byId: {
        221: {
          id: 221,
          name: "JavaScript Arrays",
          categoryId: 76,
          creatorId: 119,
          privacy: false,
          numCards: 6,
          category: "Programming Languages",
          creator: "funUsername",
          maxScore: 22,
          createdAt: "2020-09-28T20:46:12.454Z",
          updatedAt: "2020-09-28T20:46:12.454Z",
        },
      },
      activeDeck: {
        id: 223,
        name: "Ecology",
        categoryId: 77,
        creatorId: 118,
        privacy: false,
        numCards: 6,
        category: "Science",
        creator: "funUsername",
        maxScore: 22,
        createdAt: "2020-09-28T20:46:12.454Z",
        updatedAt: "2020-09-28T20:46:12.454Z",
      },
    },
    cards: {
      byId: {
        8: {
          id: 8,
          front: "Voluptatibus dolorem beatae et molestiae.",
          back: "Rerum qui voluptates unde. Explicabo accusantium exercitationem illum.",
          deckId: 223,
          createdAt: "2020-09-28T20:46:13.717Z",
          updatedAt: "2020-09-28T20:46:13.717Z",
        },
      },
      activeCard: 8,
    },
  },
  authentication: {
    createdAt: "2020-09-28T20:46:10.843Z",
    email: "demoaccount@example.com",
    id: 118,
    updatedAt: "2020-09-28T22:06:22.105Z",
  },
  ui: {
    modal: "newDeckModal",
    darkTheme: true,
  },
  errors: {
  }
}
```