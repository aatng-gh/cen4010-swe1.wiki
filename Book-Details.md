Display compelling and informative details about books for users.

### **1. Add a New Book**

- **Purpose**: An administrator can add a book to the system with detailed information.
  
- **Endpoint**: `/api/books`

- **HTTP Method**: `POST`

- **Request Payload**:
  ```json
  {
    "isbn": "string",
    "name": "string",
    "description": "string",
    "price": "number",
    "author_id": "uuid",
    "genre": "string",
    "publisher": "string",
    "year_published": "number",
    "copies_sold": "number"
  }
  ```

- **Response**: 
  - **Code**: 201 Created
  - **Content**: None

- **Logic**: Add the provided book's info to the system.

---

### **2. Fetch Book Details Using Its ISBN**

- **Purpose**: Fetch a book's details based on its ISBN.

- **Endpoint**: `/api/books/{isbn}`

- **HTTP Method**: `GET`

- **Path Parameter**:
  - `isbn`: ISBN of the book to be retrieved.

- **Response**: 
  - **Code**: 200 OK
  - **Content**: 
    ```json
    {
      "isbn": "string",
      "name": "string",
      "description": "string",
      "price": "number",
      "author": {
        "id": "uuid",
        "first_name": "string",
        "last_name": "string",
        "biography": "string",
        "publisher": "string"
      },
      "genre": "string",
      "publisher": "string",
      "year_published": "number",
      "copies_sold": "number"
    }
    ```

- **Logic**: Given an ISBN, retrieve the respective book's information.

---

### **3. Register an Author**

- **Purpose**: An administrator can register an author with necessary details.

- **Endpoint**: `/api/authors`

- **HTTP Method**: `POST`

- **Request Payload**:
  ```json
  {
    "first_name": "string",
    "last_name": "string",
    "biography": "string",
    "publisher": "string"
  }
  ```

- **Response**: 
  - **Code**: 201 Created
  - **Content**: None

- **Logic**: Add the provided author's info to the system.

---

Here's the rewritten section using the `/api/books?author_id={author_id}` endpoint:

---

### **4. List Books Linked to a Specific Author**
- **Purpose**: 
  - Display books associated with a particular author.

- **Endpoint**: 
  - `GET /api/books?author_id={author_id}`

- **Query Parameter**: 
  - `author_id`: ID of the author whose books are to be fetched.

- **Response**: 
  - **Code**: 200 OK
  - **Content**: 
    ```json
    [
      {
        "isbn": "string",
        "name": "string",
        "description": "string",
        "price": "number",
        "author": {
          "id": "uuid",
          "first_name": "string",
          "last_name": "string",
          "biography": "string",
          "publisher": "string"
        },
        "genre": "string",
        "publisher": "string",
        "year_published": "number",
        "copies_sold": "number"
      },
      ...
    ]
    ```

- **Functionality**: 
  - Based on the provided author's ID, retrieve and display the list of books related to that author.

---
---