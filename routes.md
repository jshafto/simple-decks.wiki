# Frontend pages
| Path              | Destination    | Contents                                                         |
|-------------------|----------------|------------------------------------------------------------------|
| `/`               | Homepage       | Users see their decks, guests see landing page with signup form  |
| `/signin`         | Sign in form   | redirects to `/` when signed in                                  |
| `/signup`         | Sign up form   | redirects to `/` when signed in                                  |
| `/browse`         | Public decks   | renders a collection of recent decks                             |
| `/categories/:id` | Public decks   | recent decks from a given category                               |
| `/decks/:id`      | Public decks   | view all cards in deck, with buttons to edit/create cards        |
| `/practice/:id`   | Practice       | study view: one card at a time, can reveal back of card          |
| `/quiz/:id`       | Quiz           | quiz view is like study view but with scoring                    |