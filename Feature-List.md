# List of features needed for the minimum viable product (MVP)

## 1. New account creation, log in, log out, and demo login
- Users can sign up, log in, and log out
- Users can use a demo log in to try the site
- When logging out, users are redirected to the Discover Page that contains all of the Spots
- Logged out users have all functionality but cannot do any of the following: 
  - Create/Update/Delete Spots
  - Create/Read/Update/Delete Bookings
  - Create/Update/Delete Reviews
  - Visit their Profile Page (either button won't exist or give them a forbidden 403 error

## 2. Spots (Full CRUD)
- Create: Users can add Spots
- Read: Users can view Spots. Logged in Users will have a "Your Spots" page that shows all their created Spots on a Map
- Update: Users can edit Spots they've made. This will be done on the user's "Your Spots" page
- Delete: Users can delete Spots they've made. This will be done on the user's "Your Spots" page

- Google Maps API
  - When created each spot will generate a view of the Spot on Google maps

## 3. Bookings (Full CRUD)
- Create: Users can create a booking to a Spot
- Read: Users can see the bookings they have scheduled and also past bookings
- Update: Users can edit a booking by changing the date. This will be done on the user's "Your Bookings" page (if it has not occurred yet). -- (Is Update CRUD optional for Bookings?)
- Delete: Users can delete a booking (if it has not occurred yet). This will be done on the user's "Your Bookings" page

- Google Maps API
  - When created each spot will generate a view of the Spots of all Bookings on Google maps

## 4. Reviews (Full CRUD)
- Users can:
  - Read (get/view) all comments on a specific Spot's page (including their own)
  - Create (add) a review on a Spot on Specific Spot's Page with clickable Stars that avg out 
  - Update (edit) a review they've left (including star ratings) on a Specific Spot Page
  - Delete a review they have made on a Specific Spot Page

## 5. Search for Spots
  - Search for Spots by City and State

  - Google Maps API
    - When created each spot will generate a view of the search results on Google maps

## 6. Profile (Create and Read Only) 
- Create: User profiles are automatically created when a user creates an account
- Read: Users will have their own profile page with their Spots listed where they can Read and Edit or Delete Spots they have created


# Bonus Features

### - AWS S3
  - AWS Upload for Spots Images when creating a Spot

### - Review rating on splash/search page results
  - On the bottom right corner of an image on the splash/search page, the average rating for that Spot will show

### - Host Profile on Specific Spot Page
  - Clickable host Profile for the owner of a Spot when viewing a specific Spot

### - Wishlist
  - Users can heart/favorite a Spot which will add it to their Wishlist page

### - Categories
  - Different categories for Spots (requires 'tags' column in spots table)
  - This will be added to Search feature

### - Profiles
  - Users can view other members' Profiles which will display all that Profile's created Spots