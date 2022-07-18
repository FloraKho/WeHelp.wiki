
<img width="779" alt="Screen Shot 2022-07-18 at 14 59 02" src="https://user-images.githubusercontent.com/91162637/179624608-18e01d53-e039-44c7-9aa7-609d526fae59.png">

[Link](https://drawsql.app/pepperdine/diagrams/wehelp#)

# Users
| column name    | data type    | details               |
|----------------|--------------|-----------------------|
| id             | integer      | primary key, not null |
| username       | varchar(30)  | unique, not null      |
| email          | varchar(255) | unique, not null      |
| hashedPassword | varchar(255) | not null              |
| profilePic     | varchar      |                       |
| createdAt      | timeStamp    | not null              |
| updatedAt      | timeStamp    | not null              |

# Businesses
| column name     | data type    | details               |
|-----------------|--------------|-----------------------|
| id              | integer      | primary key, not null |
| userId          | integer      | not null              |
| name            | varchar(50)  | not null              |
| description     | text         | not null              |
| category        | varchar(50)  | not null              |
| bussiness_img   | varchar(255) | not null              |
| address         | varchar(255) | not null              |
| city            | varchar(255) | not null              |
| state           | varchar(255) | not null              |
| zipCode         | varchar(30)  | not null              |
| phone           | varchar(50)  |                       |
| price_range($) | varchar(50)  | not null              |
| start_time      | date         | not null              |
| end_time        | date         | not null              |
| latitude        | decimal      | not null              |
| longitude       | decimal      | not null              |
| createdAt       | timeStamp    | not null              |
| updatedAt       | timeStamp    | not null              |

* `userId` references `Users` table


# Reviews
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | primary key, not null |
| userId      | integer   | foreign key, not null |
| businessId  | integer   | foreign key, not null |
| rating      | integer   | not null              |
| content     | text      | not null              |
| createdAt   | timeStamp | not null              |
| updatedAt   | timeStamp | not null              |

* `userId` references `Users` table
* `businessId` references `Business` table

