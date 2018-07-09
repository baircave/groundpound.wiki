# React Component Hierarchy with Wireframes

## Landing Page Hierarchy

![Landing Page](https://i.imgur.com/x3H8iQr.png)
* `Root`
  * `App`
    * `CoverScroller`
    * `Search`
    * `Main`
      * ^ This component concerns almost all of the content on the page
    * `CurrentlyPlayingFooter`

## CoverScroller

### Sign In/Up Form
![Sign In/Up Form](https://i.imgur.com/8qnK89F.png)

The CoverScroller component contains components which reveal modals for signing up/logging in.
The modal which contains the sign up/log in form will contain the following:
* `SessionButtonsContainer` + `SessionButtons`
  * State: `session`

## Tracks

### Stream Page
![Stream Page](https://i.imgur.com/13INJ0N.png)

* `MainStream`
  * `TrackIndexContainer` + `TrackIndex`
    * Route: `/#/stream`
    * State: `tracks`, `users`
    * `Track`
      * State: `tracks[:id]`, `users[:id]`
* `Sidebar`
  * `StatsContainer` + `Stats`
    * State: `users`

### User Page
![User Page](https://i.imgur.com/KdlmBRi.png)

Route: `/#/users/:userId` (or a custom, user-made URL)
* `ProfileCover`
  * State: `users[:id]`
* `MainStream`
  * `TrackIndexContainer` + `TrackIndex`
    * State: `tracks`, `users`
    * `Track`
      * State: `tracks[:id]`, `users[:id]`
    * Track index on this page contains tracks created/reposted by this particular user
* `Sidebar`
  * `ProfileBio` 
    * State: `users[:id]`


### Track Page
![Track Page](https://i.imgur.com/D4Wnmnp.png)
* `TrackShowContainer`, `TrackShow`
  * Route: `/#/tracks/:trackId` (or a custom, user-made URL)
  * State: `tracks`
  * `CommentIndexContainer`, `CommentIndex`
    * State: `comments`, `users`
    * `Comment`


### Upload/Edit Track Page
![Upload Page](https://i.imgur.com/znSmDhM.png)
* `TrackFormContainer`, `TrackForm`, `TrackEditFormContainer`
  * Route: `/#/tracks/new`, `/#/tracks/:trackId/edit`
  * State: `tracks`
