## Users

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| email    | varchar     | not null, unique              |
| userName    | varchar     | not null, unique          |
| password    | varchar     | not null, unique          |


## Boutiques

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| country      | string    | not null              |
| city   | string    | not null              |
| address  | string    | not null                      |
| priceRange  | string    | not null                      |
| imageUrl  | string    | not null                      |
| userId       | integer  | not null, foreign key| 

* `userId` references `Users` table

## Reviews

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| content     | string    | not null              |
| stars    | integer    | not null              |
| userId       | integer   | not null, foreign key |             
| boutiqueId    | integer   | not null, foreign key |


* `userId` references `Users` table
* `boutiqueId ` references `Boutiques` table


## Perfumes

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| name     | string    | not null              |
| numberAvailable    | integer    | not null              |
| perfumeImgUrl      | string   | not null|             
| boutiqueId    | integer   | not null, foreign key |

* `boutiqueId ` references `Boutiques` table

## Bookings

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| boutiqueId     | integer    | not null, foreign key             |
| userId    | integer    | not null,   foreign key           |
| startDate      | date   | not null|             
| endDate   | date   | not null  |

* `boutiqueId ` references `Boutiques` table
* `userId` references `Users` table




<img width="1151" alt="Screen Shot 2022-12-12 at 12 51 25 PM" src="https://user-images.githubusercontent.com/77522504/207151915-5932b2e1-f2c9-4dfc-96fc-291f10ffe58d.png">


