## Frontend Routes

+ `/`
  + `SplashComponent` 
  
+ `/login`
  + `SessionForm`

+ `/signup`
  + `SessionForm`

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
