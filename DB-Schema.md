![Database Schema](https://lucid.app/publicSegments/view/a569b906-df90-47d4-9648-b3584d94829f/image.jpeg)
* Projects
| PK | id          | SERIAL       |
|----|-------------|--------------|
|    | title       | VARCHAR(100) |
|    | description | TEXT         |
|    | completed   | BOOLEAN      |
| FK | userId      | INTEGER      |
* Users
| PK | id             | SERIAL       |
|----|----------------|--------------|
|    | username       | VARCHAR(50)  |
|    | firstName      | VARCHAR(50)  |
|    | lastName       | VARCHAR(50)  |
|    | email          | VARCHAR(75)  |
|    | profileImage   | VARCHAR(250) |
|    | hashedPassword | VARCHAR(150) |