### Backend Routes

#### **HTML**
- `GET /` - StaticPagesController#FrontendIndex

#### **API Endpoints**

##### **Users**
- `GET /api/users` - *returns user information for the User Search feature*
- `POST /api/users` - *sign up*
- `PATCH /api/users/:id` - *update user settings & preferences*
- `GET /api/users/:id` - *returns a user's profile, including connections
- `POST /api/users/:id/connections` - *connect with a user*
- `DELETE /api/users/:id/connections` - *disconnect from a user*

##### **Session**
- `GET /api/session` - *restore session*
- `POST /api/session` - *log in*
- `DELETE /api/session` - *log out*

##### **Remarks**
- `GET /api/remarks` - *returns a list of remarks (filtered by data/params), including likes and reactions*
- `GET /api/remarks/:id` - *returns a specific remark, including likes*
- `POST /api/remarks` - *creates a remark*
- `PATCH /api/remarks/:id` - *edit a remark*
- `DELETE /api/remarks/:id` - *remove a remark by its author*

##### **Comments**
- `GET /api/remarks/:id/comments` - *returns comments for a specific remark, along with their likes*
- `POST /api/remarks/:id/comments` - *create a comment for a remark*
- `DELETE /api/comments/:id` - *remove a comment by its author*

##### **Likes**
- `POST /api/likes` - *like a remark or comment*
- `DELETE /api/likes/:id` - *remove a like*

###### **Search**
- `GET /api/search/users` - *search for users using text*

##### **Bonus Routes**

###### **Bills**
- `GET /api/bills` - *returns a list of bills (filtered by data/params)*
- `GET /api/bills/:id` - *returns details of a specific bill*

###### **Shared Bills**
- `POST /api/shared_bills` - *share a bill with a commentary*
- `PATCH /api/shared_bills/:id` - *edit shared bill commentary*
- `DELETE /api/shared_bills/:id` - *remove a shared bill by its author*

###### **Officials**
- `GET /api/officials` - *returns a list of officials (filtered by data/params)*
- `GET /api/officials/:id` - *returns details of a specific official*

###### **Polls**
- `POST /api/bills/:id/polls` - *create a poll for a bill*
- `PATCH /api/polls/:id` - *update poll's yes/no count*
- `DELETE /api/polls/:id` - *remove a poll*

###### **Poll Votes**
- `POST /api/polls/:id/votes` - *vote on a poll*
- `DELETE /api/votes/:id` - *retract a vote*

###### **Notifications**
- `GET /api/notifications` - *returns a list of notifications for the logged-in user*
- `DELETE /api/notifications/:id` - *remove a notification*

###### **Messages**
- `GET /api/users/:id/messages` - *returns direct messages between the logged-in user and another user*
- `POST /api/users/:id/messages` - *send a direct message to another user*
- `DELETE /api/messages/:id` - *remove a message*

