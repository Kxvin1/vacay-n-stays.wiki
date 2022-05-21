# List of features needed for the minimum viable product (MVP)

## 1. New account creation, log in, log out, and demo login
- Users can sign up, log in, and log out
- Users can use a demo log in to try the site
- Logged-in users are redirected to the Discover page
- Logged out users are redirected to the Splash page
  - Users that aren't logged in can only access the Splash page that contains the Login/Sign up features

## 2. Spots (Full CRUD)
- Create: Users can add Vacation Spots -- upon creation, each Vacation Spot will automatically generate nearby accommodations (hotels only? what's the radius?) 
- Read: Users can view Spots. Logged in Users will have a "Your Spots" page that shows all their Spots on a Map
- Update: Users can edit Vacation Spots they've made. This will be done on the user's "Your Spots" page
- Delete: Users can delete Vacation Spots they've made. This will be done on the user's "Your Spots" page

## 3. Bookings (Full CRUD)
- Create: Users can create a booking to a Vacation Spot
- Read: Users can see the bookings they have scheduled and also past bookings
- Update: Users can edit a booking (if it has not occurred yet)
- Delete: Users can delete a booking (if it has not occurred yet)

## 4. Reviews (Full CRUD)
- Users can:
  - Read (get/view) all comments on a Vacation Spot's page (including their own)
  - Create (add) a review on a Vacation Spot with clickable Stars that avg out 
  - Update (edit) a review they've left (including star ratings) on a Vacation Spot
  - Delete a review they have made on a Vacation Spot

## 5. Search 
  - Search for images by XYZ (location? tags? something else?)

## 6. Google Maps API

## 7. Profile (Create and Read Only) 
- Create: User profiles are automatically created when a user creates an account
- Read: Users will have their own profile page with their Vacation Spots listed

- Update: Users can Edit any Spots they've created (note: this is part of the Spots CRUD)
- Delete: Users can Delete any Spots they've created (note: this is part of the Spots CRUD)

# Bonus

### - AWS S3
  - AWS Upload for Vacation Spots Images
