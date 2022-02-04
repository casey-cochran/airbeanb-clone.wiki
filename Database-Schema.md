## Users

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | int | not null, primary key |
| userName | string | not null, unique |
| email | string | not null, unique |
| hashedPass | string | not null |
| created_at | timestamp  | not null |
| updated_at | timestamp  | not null |

## Bookings

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | int | not null, primary key |
| spotId | int | not null, unique, foreign key |
| userId | int | not null, unique, foreign key |
| startDate | datetime | not null |
| endDate | datetime | not null |
| created_at | timestamp  | not null |
| updated_at | timestamp | not null |

* userId references **users** table
* spotId references **spots** table

## Spots

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | int | not null, primary key |
| userId | int | not null, unique, foreign key |
| address | string | not null, unique |
| city | string | not null |
| state | string | not null |
| zipCode | int | not null |
| country | string | not null |
| lat | decimal | nullable, unique |
| lng | decimal | nullable, unique |
| name | string | not null, unique |
| price | decimal | not null |
| created_at | timestamp  | not null |
| updated_at | timestamp | not null |

* userId references **users** table

## Reviews

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | int | not null, primary key |
| spotId | int | not null, unique, foreign key |
| userId | int | not null, unique, foreign key |
| review | text | not null |
| rating | int | not null | 
| created_at | timestamp  | not null |
| updated_at | timestamp | not null |

* userId references **users** table
* spotId references **spots** table

## Images

| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | int | not null, primary key |
| spotId | int | not null, unique, foreign key |
| url | string | not null, unique |
| created_at | timestamp  | not null |
| updated_at | timestamp  | not null |

* spotId references **spots** table