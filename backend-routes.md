## HTML
- GET / - `StaticPagesController#FrontendIndex`

## API Endpoints

### users
- GET /api/users - returns the user information for the User Search feature
- POST /api/users - sign up
- PATCH /api/users/:id - update user settings & preferences
- GET /api/users/:id - returns a user's profile
- GET /api/users/connections - returns a list of connections for a specific user, requires a parameter of userId
- GET /api/users/connecting - returns a list of users being connected by a specific user, requires a parameter of userId

### session
- GET /api/session - restore session
- POST /api/session - log in
- DELETE /api/session - log out

### remarks
- GET /api/remarks - returns a list of remarks (filtered by data/params)
- GET /api/remarks/:id - returns a specific remark
- POST /api/remarks - creates a remark
- PATCH /api/remarks/:id - edit a remark
- DELETE /api/remarks/:id - remove a remark by its author

### comments
- GET /api/comments - returns comments for a specific remark, requires a parameter of remarkId
- POST /api/comments - create a comment
- DELETE /api/comments/:id - remove a comment by its author

### likes
- POST /api/likes - like a remark or comment
- DELETE /api/likes/:id - remove a like

## BONUS ROUTES

### bills
- GET /api/bills - returns a list of bills (filtered by data/params)
- GET /api/bills/:id - returns details of a specific bill

### shared_bills
- POST /api/shared_bills - share a bill with a commentary
- PATCH /api/shared_bills/:id - edit shared bill commentary
- DELETE /api/shared_bills/:id - remove a shared bill by its author

### officials
- GET /api/officials - returns a list of officials (filtered by data/params)
- GET /api/officials/:id - returns details of a specific official

### polls
- GET /api/polls - get polls related to a bill, requires a billId
- POST /api/polls - create a poll for a bill
- PATCH /api/polls/:id - update poll's yes/no count
- DELETE /api/polls/:id - remove a poll

### poll_votes
- POST /api/poll_votes - vote on a poll
- DELETE /api/poll_votes/:id - retract a vote

### notifications
- GET /api/notifications - returns a list of notifications for the logged-in user
- DELETE /api/notifications/:id - remove a notification

### messages
- GET /api/messages - returns direct messages for the logged-in user, requires a recipient/userId
- POST /api/messages - send a direct message
- DELETE /api/messages/:id - remove a message

### search
- GET /api/search/users - search for users using text


