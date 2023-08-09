## Frontend Routes

+ `/`
  + `SplashComponent` 
  
+ `/login`
  + `SessionForm`

+ `/signup`
  + `SessionForm`

+ `/demo`
  + `DemoLogin`

+ `/dashboard`
  + `DashboardComponent`
    + `RemarkIndex`
      + `RemarkIndexItem`
    + `SharedBillIndex`
      + `SharedBillItem`

+ `/users/:userId`
  + `ProfileComponent`
    + `UserRemarks`
      + `RemarkIndexItem`
    + `UserSharedBills`
      + `SharedBillItem`

+ `/remarks/new`
  + `RemarkForm`

+ `/remarks/:remarkId`
  + `RemarkShow`
    + `CommentIndex`
      + `CommentIndexItem`

+ `/remarks/:remarkId/edit`
  + `RemarkForm`

#### BONUS FEATURES ####

+ `/bills`
  + `BillIndex`
    + `BillIndexItem`

+ `/bills/:billId`
  + `BillShow`
    + `PollComponent`
    + `SharedBillIndex`
      + `SharedBillItem`

+ `/officials/:state`
  + `OfficialIndex`
    + `OfficialIndexItem`

+ `/search`
  + `SearchComponent`
    + `SearchResults`
      + `RemarkIndexItem` / `UserIndexItem` 

+ `/messages`
  + `MessageIndex`
    + `MessageItem`

+ `/notifications`
  + `NotificationIndex`
    + `NotificationItem`

+ `/settings`
  + `UserSettingsForm`

+ `/explore`
  + `ExploreComponent`
    + `FederalFeed`
      + `RemarkIndexItem`
    + `StateFeed`
      + `RemarkIndexItem`
