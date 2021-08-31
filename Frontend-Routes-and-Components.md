## Frontend Components
* Root
  * App
    * `TopNavBar`
    * [Main Component]

## If Logged In
* `/`(exact)
  * Redirects to `/feed`

* `/feed`
  * `PostForm`
  * `PostIndex`
    * `PostIndexItem`
  * [Feed Component]

## If Not Logged In
* `/`
  * `SignInPrompt`
  * `SingUpPrompt`

* `/signin`
  * `SigninForm`

* `/signup`
  * `SignupForm`

## Either
* `/users/:userId`
  * `Profile`

* `/posts/:postId`
  * `PostDetails`
  * `RepliesIndex`
    * `ReplyIndexItem`

* `/replies/replyId:`
  * `ParentPost`
  * `ReplyDetails`

* `/search`
  * `SearchBar`
