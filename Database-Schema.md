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
| username      | string(3, 256)    | unique, not null |
| email         | string(3, 30)    | unique, not null |
| hashedPassword| string.binary | unique, not null |

* username, `unique: true`
* email, `unique: true`

## `Spots table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| userId        | integer       | foreign key |
| imageURL      | string        |   not null |
| tags          | array          | defaultValue = []    |
| favoritedCount| integer     |  not null, defaultValue = 0  |
* `userId` references `Users` table

## `Bookings table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| userId        | integer       | foreign key  |
| uploaderId    | integer       | foreign key  |
| commentText   | text          | not null  |
* `userId` references `Users` table
* `uploaderId` references `Users` table

## `Reviews table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| userId        | integer       | foreign key |
| fullName      | string        |   not null |
| location      | string        |   not null |
| avatar        | string        |   defaultValue = "default-avatar.jpg" |
| biography     | text          |   not null |
* `userId` references `Users` table

## `Images table`
| column names  | data type     | details|
| ------------- |:-------------:| -----:|
| id            | integer       | PK, not null |
| userId        | integer       | foreign key  |
| imageId       | integer       | foreign key  |
* `userId` references `Users` table
* `imageId` references `Images` table
![db_vacay_1](https://user-images.githubusercontent.com/97649189/169667650-227c5907-82a7-43d5-8f73-27560fdffa86.png)

