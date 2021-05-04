![Database Schema](https://lucid.app/publicSegments/view/a569b906-df90-47d4-9648-b3584d94829f/image.jpeg)
* Projects

| PK | id          | SERIAL       |
|    | title       | VARCHAR(100) |
|    | description | TEXT         |
|    | completed   | BOOLEAN      |
| FK | userId      | INTEGER      |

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