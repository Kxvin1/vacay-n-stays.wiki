# List of features needed for the minimum viable product (MVP)

## 1. New account creation, log in, log out, and demo login
- Users can sign up, log in, and log out
- Users can use a demo log in to try the site
- When logging out, users are redirected to the Discover Page that contains all of the Spots
- Logged out users have all functionality but cannot do any of the following: 
  - Create/Update/Delete Spots
  - Create/Read/Update/Delete Bookings
  - Create/Update/Delete Reviews
  - Visit their Profile Page (either button won't exist or give them a forbidden 403 error)

***


## 2. Spots (Full CRUD)
- Create: Users can add Spots
- Read: Users can view Spots. Logged in Users will have a "Your Spots" page that shows all their created Spots on a Map
- Update: Users can edit Spots they've made. This will be done on the user's "Your Spots" page
- Delete: Users can delete Spots they've made. This will be done on the user's "Your Spots" page

- Google Maps API
  - When created each spot will generate a view of the Spot on Google maps

### Bonus

- S3 upload for spot images (completed)
- Google Map of the Spot's location on their Spot Details Page (completed)
- Clickable markers on the Google Map that will display the Spot's price and on click open a small image component showing the Spot's details (completed)
- Clickable host Profile
- Wishlist
  - Users can heart/favorite a Spot which will add it to their Wishlist page

***

## 3. Bookings (CRD)
- Create: Users can create a booking to a Spot
- Read: Users can see the bookings they have scheduled and also past bookings
- Delete: Users can delete a booking (if it has not occurred yet). This will be done on the user's "Your Bookings" page

### Bonus

- Users can get directions to their Booking via clicking on a "Get Directions" button on their Bookings page (completed)
- The Directions page will show them a map of how far the spot is and how long it takes to drive there. (completed)

***

## 4. Reviews (Full CRUD)
- Users can:
  - Read (get/view) all comments on a specific Spot's page (including their own)
  - Create (add) a review on a Spot on Specific Spot's Page with clickable Stars that avg out 
  - Update (edit) a review they've left (including star ratings) on a Specific Spot Page
  - Delete a review they have made on a Specific Spot Page

### Bonus

- Review rating on splash/search page results
  - On the bottom right corner of an image on the splash/search page, the average rating for that Spot will show

***

## 5. Search for Spots
  - Search for Spots by City and State

  - Google Maps API
    - When created each spot will generate a view of the search results on Google maps

### Bonus
- Clickable markers on the Google Map that will display the Spot's price and on click open a small image component showing the Spot's details (completed)
- Search by Categories
  - Different categories for Spots (requires 'tags' column in spots table)

***

## 6. Profile (Create and Read Only) 
- Create: User profiles are automatically created when a user creates an account
- Read: Users will have their own profile page with their Spots listed where they can Read and Edit or Delete Spots they have created


***


## 7. Google Maps API
- When on 'Your Spots' page, the Map shows all of the Spots a user has created via a price Marker
- When on 'Search Results' page, the Map shows all of the Spots that met the search criteria via a price Marker
- The Map is interactive and can be fully controlled by the User, such as zooming in or out, and choosing between satellite or street view
- On 'Your Spots' and 'Search Results' the User can click on a "Recenter" button that will recenter the Map to it's original location
- By clicking on a button that corresponds to a Spot, the map will automatically zoom and pan to that Spot