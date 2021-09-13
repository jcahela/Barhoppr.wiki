# MVP Feature List
## 1. User Creation and login, logout, and guest/demo login
* Users can sign up, login, and logout.
* Users can use a demo login to try the site
* Users can't use any features without signing up/logging in
* Logged in users are directed to the checkin feed page
* Logged out users are directed to a landing page as it looks when first visiting the site
## 2. Hosting on Heroku
* The full stack website will be hosted on Heroku
## 3. Checkins
* Creating checkins:
* Users can press a "+" button on the bottom-left of any page on the website to bring up a checkin form that appears at the middle of their screen
* Users can choose a drink within the database that they'd like to checkin, with an optional comment of how they liked it, a required rating to enter (0-5), and serving style (draft, glass, bottle, can).
* Viewing checkins:
* Users can view their checkin activity in their profile page. The checkin list will show the checkin name, the drink that was checked in, their rating of that drink, any comments made about that drink.
* Users can view the checkin activity of other users (regardless of friendship status) in the Bar Talk route.
## 4. Drinks
* Users can view a list of drinks in the drinks page. Each drink will have a name, brief description, image, and rating associated with it (from user checkins).
* Users can click a "+" icon next to each drink in the list to add a checkin of that drink (same form will pop up from the normal "+" button floating on the bottom-left of every page).
## 5. Profile
* Users can view their profile at the Profile route.
* The Profile route will include the user's profile picture (placeholder for now), the users name, username, and a list of their recent activity (checkins made)
## Bonus:
* Add friends list for each user
* Add Global Bar Talk page that shows posts from every user regardless of friendship, and make the regular Bar Talk tab for your own posts and friends' posts.
* Add comments on checkins feeds, on the Bar Talk route.
* Add AWS to allow users to post pictures and add profile pics
* Add Google Maps API so users can post their location or venue where they got the drink