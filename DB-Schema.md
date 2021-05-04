![Database Schema](https://lucid.app/publicSegments/view/a569b906-df90-47d4-9648-b3584d94829f/image.jpeg)

* Projects

| Keys | Column Name | Datatype     | Details          |
|------|-------------|--------------|------------------|
| PK   | id          | SERIAL       | unique, not null |
|      | title       | VARCHAR(100) | not null         |
|      | completed   | BOOLEAN      | not null         |
| FK   | userId      | INTEGER      | not null         |

* Users

| Keys | Column Name    | Datatype     | Details          |
|------|----------------|--------------|------------------|
| PK   | id             | SERIAL       | unique, not null |
|      | username       | VARCHAR(50)  | unique, not null |
|      | firstName      | VARCHAR(50)  | not null         |
|      | lastName       | VARCHAR(50)  | not null         |
|      | email          | VARCHAR(75)  | unique, not null |
|      | profileImage   | VARCHAR(250) | not null         |
|      | hashedPassword | VARCHAR(150) | not null         |

* Projects 

| Keys | Column Name    | Datatype     | Details          |
|------|----------------|--------------|------------------|
| PK   | id             | SERIAL       | unique, not null |
|      | username       | VARCHAR(50)  | unique, not null |
|      | firstName      | VARCHAR(50)  | not null         |
|      | lastName       | VARCHAR(50)  | not null         |
|      | email          | VARCHAR(75)  | unique, not null |
|      | profileImage   | VARCHAR(250) | not null         |
|      | hashedPassword | VARCHAR(150) | not null         |

* Tasks
| Keys | Column Name | Datatype     | Details          |
|------|-------------|--------------|------------------|
| PK   | id          | SERIAL       | unique, not null |
| FK   | projectId   | VARCHAR(100) |                  |
| FK   | userId      | INTEGER      | not null         |
|      | title       | VARCHAR(250) | not null         |
|      | description | TEXT         |                  |
|      | completed   | BOOLEAN      | not null         |
|      | createdAt   | TIMESTAMP    | not null         |
|      | updatedAt   | TIMESTAMP    | non null         |