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


<img width="920" alt="Screen Shot 2022-12-05 at 12 30 30 PM" src="https://user-images.githubusercontent.com/77522504/205737193-d112cc53-6303-420f-84d6-8de2c154b729.png">


