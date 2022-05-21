Schema of the PostgreSQL database

## Associations (ignore the data in here for now, it's from my Wallpapr DB. Edit it later as a group)

``` diff

+ Users Table
  - Many to Many: 
  - One to Many: 


+ Spots Table
  - Many to Many: 
  - Many to One:
  - One to Many: 

+ Bookings Table
  - Many to One: 
  - Many to One: 

+ Reviews Table
  - Many to One: 

+ Images Table
  - Many to Many: 
  - Many to Many: 

```

## `Users table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| first_name    | string(80)    |     not null |
| last_name    | string(80)    |     not null |
| email         | string(3, 30)    | unique, not null |
| hashedPassword| string.binary | unique, not null |

* username, `unique: true`
* email, `unique: true`

## `Spots table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| userId        | integer       | foreign key |
| name          | string        |   not null |
| description   | string        |   not null |
| address       | string        |   not null |
| city          | string        |   not null |
| state         | string        |   not null |
| country       | string        |   not null |
| lat           | decimal       |   not null |
| lng           | decimal       |   not null |
| price         | decimal       |   not null |

* `userId` references `Users` table

## `Bookings table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| userId        | integer       | foreign key  |
| spotId        | integer       | foreign key  |
| check_in      | datetime      | not null  |
| check_out     | datetime      | not null  |

* `userId` references `Users` table
* `spotId` references `Spots` table

## `Reviews table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| userId        | integer       | foreign key |
| spotId        | integer       | foreign key |
| comment       | string        |   not null |
| cleanliness   | integer       |   not null |
| location      | integer       |   not null |
| value         | integer       |   not null |
| date          | integer       |   not null |
* `userId` references `Users` table
* `spotId` references `Spots` table

## `Images table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| spotId        | integer       | foreign key  |
| url           | string       | not null  |

* `spotId` references `Spots` table
![db_vacay_1](https://user-images.githubusercontent.com/97649189/169667650-227c5907-82a7-43d5-8f73-27560fdffa86.png)
![Untitled (1)](https://user-images.githubusercontent.com/97649189/169668000-658d2418-8935-48e3-a4e3-b3985f37e664.png)

