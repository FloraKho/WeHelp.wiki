
<img width="1306" alt="Screen Shot 2022-07-20 at 10 40 39" src="https://user-images.githubusercontent.com/91162637/180047397-e632c947-3ea9-42cf-b57f-0cdfbc47a508.png">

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
| address         | varchar(255) | not null              |
| city            | varchar(255) | not null              |
| state           | varchar(255) | not null              |
| zipCode         | varchar(30)  | not null              |
| phone           | varchar(50)  | not null              |
| website         | varchar(255) | not null              |
| price_range($)  | varchar(50)  | not null              |
| business_hours  | string       | not null              |
| latitude        | decimal      | not null              |
| longitude       | decimal      | not null              |
| createdAt       | timeStamp    | not null              |
| updatedAt       | timeStamp    | not null              |

* `userId` references `Users` table


# Business_images
| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | primary key, not null |
| businessId  | integer      | foreign key, not null |
| img_url     | varchar(255) | not null              |
| createdAt   | timeStamp    | not null              |
| updatedAt   | timeStamp    | not null              |

* `businessId` references `Business` table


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

