# Routes 

## HTML 
* GET / StaticPagesController#root  

## API Endpoints 

### Users 
* POST /api/users - sign up 
* GET /api/users/:id - means to retrieve a user's events 


### Session  
* POST /api/session - sign in 
* DELETE /api/session - sign out 

## Events 
* GET /api/events - returns events
* GET /api/events/:id - will return a specific event 
* POST /api/events - will create an event 
* PATCH /api/events/:id - will update an events information(only the events organizer will be able to access this route)
* POST /api/events/:id/attend - will update that events list of attending user_ids
* DELETE /api/events/:id/unattend - will delete thats user's id from event's list of attendees 

## Frontend Routes 
* /login - modal for logging in 
* /signin/login - if returning user 
* /signin/signup - new user signup 
* /internal-login - landing page  
* /users/userId - user profile page 
* /users/userId/edit - allows user to edit profile 
* /events - event index 
* /events/eventId - event show page
* /events/eventId/register - registration form for that event 
* /events/new - form to create an event 
* /events/eventId/edit - form to update event (accessible only by the event's organizer)

