## `/`
## Home page

```
Home Page: Show all Vacation Spots

CRUD Functionality Here: 
  - Read: Spots
```

Layout example

![](https://i.imgur.com/elykmrq.jpeg)

## `/spots/:spotId`
## Single Vacation Spot Page

```
Create a Booking, Read and Create, Update, and Delete Vacation Spot Reviews

CRUD Functionality Here: 
  - Read: Specific Vacation Spot
  - Create/Read/Update/Delete: Review (if they are logged in and created it)
  - Create: Booking (if they are logged in)
```

## `/your-spots`
## The Logged In User's "Profile" Page

```
User can Edit and Delete their Vacation Spots. Shows a map of their Spots. Users cannot view other profiles, which is why this page has no ID in the URL (can be a bonus feature if we want).

CRUD Functionality Here: 
  - Create/Read/Update/Delete: The User's Created Vacation Spots
```

## `/bookings`
## The Logged In User's Bookings Page

```
User can Edit and Delete their Bookings. Shows their upcoming and past Bookings.

CRUD Functionality Here: 
  - Read/Update/Delete: The User's Bookings
```
If user has no upcoming bookings, display something like this

![](https://i.imgur.com/6yJJ84v.png)

## `/search`
## The User's Search Results Page

```
View Search Results. Will show a big map and all results that met the search criteria

CRUD Functionality Here: 
  - Read: Spots
```

## `/page-not-found`
## 404 Page

If a user navigates to a page that doesn't exist, display this:
![](https://i.imgur.com/IwER69b.png)
