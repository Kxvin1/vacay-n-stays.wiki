Schema of the PostgreSQL database

![image](https://user-images.githubusercontent.com/68219912/172450350-b03b8b2f-7814-45db-8953-a4bb86bc4bfa.png)

***

## Database Relationships

``` diff
+ Users Table
  - One to Many: User hasMany Spots (fk: userId)
  - One to Many: User hasMany Bookings (fk: userId)
  - One to Many: User hasMany Reviews (fk: userId)
  - One to Many: User hasMany Wishlist (fk: userId)

- Wishlist Table
  - Users_Spots Join Table
  - Many to Many: Wishlist belongsTo Users (fk: userId)
  - Many to Many: Wishlist belongsTo Spots (fk: spotId)

+ Spots Table
  - Many to One: Spots belongsTo User (fk: userId)
  - One to Many: Spot hasMany Images (fk: spotId)
  - One to Many: Spot hasMany Bookings (fk: spotId)
  - One to Many: Spot hasMany Reviews (fk: spotId)
  - One to Many: Spot hasMany Wishlist (fk: spotId)

+ Bookings Table
  - Many to One: Bookings belongsTo User (fk: userId)
  - Many to One: Bookings belongsTo Spots (fk: spotId)

+ Reviews Table
  - Many to One: Reviews belongsTo User (fk: userId)
  - Many to One: Reviews belongsTo Spots (fk: spotId)

+ Images Table
  - Many to One: Images belongsTo Spot (fk: spotId)

```

***

## `Users table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| first_name    | string(80)    |     not null |
| last_name    | string(80)    |     not null |
| address      | string(80)    |     nullable |
| lat          | decimal       |     nullable |
| lng          | decimal       |     nullable |
| email         | string(3, 30)    | unique, not null |
| hashedPassword| string.binary | unique, not null |

* username, `unique: true`
* email, `unique: true`

***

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

***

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

***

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

***

## `Images table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| spotId        | integer       | foreign key  |
| url           | string       | not null  |

* `spotId` references `Spots` table

***

## `Wishlists table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| userId        | integer       | foreign key  |
| spotId       | integer       | foreign key  |
* `userId` references `Users` table
* `spotId` references `Spots` table