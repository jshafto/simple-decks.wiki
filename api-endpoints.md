# API Endpoints
| Path                        | Method   | Result                           |
|-----------------------------|----------|----------------------------------|
| `/api/session`              | `POST`   | login                            |
| `/api/session`              | `DELETE` | logout                           |
| `/api/users`                | `POST`   | create new account               |
| `/api/decks`                | `GET`    | a collection of decks (limit 20) |
| `/api/decks`                | `POST`   | creates a new deck               |
| `/api/decks/:id`            | `GET`    | returns deck with cards          |
| `/api/decks/:id`            | `DELETE` | deletes a deck (and cards)       |
| `/api/cards`                | `POST`   | creates a new card               |
| `/api/cards/:id`            | `PUT`    | updates an existing card         |
| `/api/cards/:id`            | `DELETE` | deletes a card                   |
| `/api/users/:id/decks`      | `GET`    | gets a users cards               |
| `/api/categories/           | `GET`    | get list of categories           |
| `/api/categories/:id/decks` | `GET`    | get all decks from category      |

...more to come