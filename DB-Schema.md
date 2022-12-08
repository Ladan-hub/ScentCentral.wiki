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


<img width="1191" alt="Screen Shot 2022-12-07 at 5 21 33 PM" src="https://user-images.githubusercontent.com/77522504/206332976-a91133af-b6a5-4b9f-b4ad-2c04c80a097b.png">



