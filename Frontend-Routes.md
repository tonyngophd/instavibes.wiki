* `Root`
  * App
    * `NavBar` contains: Logo, Logo_Name, Home button, userProfile
    * `NewPostTab` contains: A modal allowing a user to post a photo or user story 

`/`
* `LoginForm contains: A log in page with Email * Password hard requirements

`/Signup`
* `Signup Form` contains: SignupForm


`/users`
* `UsersList Form` contains: UsersList. Returns a userlist leveraging ( MinimalUserList ) 

`/users/:userId`
* `User` contains: Sets user and returns User Id, username, email.

`/explore` 
* `ExplorePage` contains: a feed of continuously updated posts rendered in an _InfiniteScroll_


`/p/:id` 
* `SinglePostPage` contains: Renders the updated page post with the newly added post
