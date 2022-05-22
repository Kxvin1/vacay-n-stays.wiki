# List of features needed for the minimum viable product (MVP)

## 1. New account creation, log in, log out, and demo login
- Users can sign up, log in, and log out
- Users can use a demo log in to try the site
- When logging out, users are redirected to the Discover Page that contains all of the Vacation Spots
- Logged out users have all functionality but cannot do any of the following: 
  - Create/Update/Delete Vacation Spots
  - Create/Read/Update/Delete Bookings
  - Create/Update/Delete Reviews
  - Visit their Profile Page (either button won't exist or give them a forbidden 403 error

## 2. Spots (Full CRUD)
- Create: Users can add Vacation Spots -- either a Home or a Hotel
- Read: Users can view Spots. Logged in Users will have a "Your Spots" page that shows all their created Spots on a Map
- Update: Users can edit Vacation Spots they've made. This will be done on the user's "Your Spots" page
- Delete: Users can delete Vacation Spots they've made. This will be done on the user's "Your Spots" page

## 3. Bookings (Full CRUD)
- Create: Users can create a booking to a Vacation Spot
- Read: Users can see the bookings they have scheduled and also past bookings
- Update: Users can edit a booking by changing the date. This will be done on the user's "Your Bookings" page (if it has not occurred yet). -- (Is Update CRUD optional for Bookings?)
- Delete: Users can delete a booking (if it has not occurred yet). This will be done on the user's "Your Bookings" page

## 4. Reviews (Full CRUD)
- Users can:
  - Read (get/view) all comments on a Vacation Spot's page (including their own)
  - Create (add) a review on a Vacation Spot on Specific Vacation Spot's Page with clickable Stars that avg out 
  - Update (edit) a review they've left (including star ratings) on a Specific Vacation Spot Page
  - Delete a review they have made on a Specific Vacation Spot Page

## 5. Google Maps API
  - When created each spot will generate a view of the Vacation Spot on Google maps

## 6. Search for Vacation Spots
  - Search for Spots by XYZ (state? city? something else?)

## 7. Profile (Create and Read Only) 
- Create: User profiles are automatically created when a user creates an account
- Read: Users will have their own profile page with their Vacation Spots listed where they can Read and Edit or Delete Spots they have created


# Bonus

### - AWS S3
  - AWS Upload for Vacation Spots Images

### - Profiles
  - Users can view other members' Profiles