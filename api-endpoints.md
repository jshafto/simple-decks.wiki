# API Endpoints
| Path                             | Method   | Result                           |
|----------------------------------|----------|----------------------------------|
| `/api/session`                   | `POST`   | login                            |
| `/api/session`                   | `DELETE` | logout                           |
| `/api/users`                     | `POST`   | create new account               |
| `/api/users/me/decks`            | `GET`    | get current user's decks         |
| `/api/users/me/decks/:id/scores` | `GET`    | post a new score                 |
| `/api/decks`                     | `GET`    | a collection of public decks     |
| `/api/decks`                     | `POST`   | creates a new deck               |
| `/api/decks/:id`                 | `GET`    | returns deck with cards          |
| `/api/decks/:id`                 | `PUT`    | edit deck info                   |
| `/api/decks/:id`                 | `DELETE` | deletes a deck (and cards)       |
| `/api/decks/:id/cards`           | `POST`   | creates a new card               |
| `/api/cards/:id`                 | `GET`    | gets an existing card            |
| `/api/cards/:id`                 | `PUT`    | updates an existing card         |
| `/api/cards/:id`                 | `DELETE` | deletes a card                   |
| `/api/categories/`               | `GET`    | get list of categories           |
| `/api/categories/:id/decks`      | `GET`    | get all decks from category      |