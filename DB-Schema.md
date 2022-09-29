## Users

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| firstName   | varchar     | not null              |
| lastName       | varchar    | not null     |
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
| userId       | integer   | not null, foreign key |             
| boutiqueId    | integer   | not null, foreign key |


* `userId` references `Users` table
* `boutiqueId ` references `Boutiques` table




<img width="824" alt="Screen Shot 2022-09-28 at 12 24 18 AM" src="https://user-images.githubusercontent.com/77522504/192633354-56b30b4b-9a09-401b-95c1-abd7db172869.png">
