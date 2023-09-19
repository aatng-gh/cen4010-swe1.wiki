### Table: `authors`

| Column Name  | Data Type        | Constraints                 | Description                                    |
|--------------|------------------|-----------------------------|------------------------------------------------|
| id           | UUID             | PRIMARY KEY                 | Unique identifier for the author               |
| firstName    | VARCHAR(255)     |                             | First name of the author                      |
| lastName     | VARCHAR(255)     |                             | Last name of the author                       |
| biography    | TEXT             |                             | Biography or background of the author         |
| publisher    | VARCHAR(255)     |                             | Publisher associated with the author          |


### Table: `books`

| Column Name     | Data Type        | Constraints                  | Description                                     |
|-----------------|------------------|------------------------------|-------------------------------------------------|
| id              | UUID             | PRIMARY KEY                  | Unique identifier for the book                  |
| isbn            | VARCHAR(255)     | UNIQUE                       | International Standard Book Number (ISBN)      |
| name            | VARCHAR(255)     |                              | Name or title of the book                      |
| description     | TEXT             |                              | Description or summary of the book             |
| price           | DOUBLE PRECISION |                              | Price of the book                              |
| authorId        | UUID             |                              | Unique identifier of the author                |
| genre           | VARCHAR(255)     |                              | Genre or category of the book                  |
| publisher       | VARCHAR(255)     |                              | Publisher of the book                          |
| yearPublished   | INT              |                              | Year when the book was published               |
| copiesSold      | INT              |                              | Number of copies sold                          |
