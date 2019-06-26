The user may not have an avatar set depending on which authentication provider they used to sign in with. This is the default case when using an e-mail address and password. If you want users to have an avatar by default, you can use [Firebase Cloud Functions](https://firebase.google.com/docs/functions) to set an avatar for users without one:

<p align="center">
  <img src="https://user-images.githubusercontent.com/7033377/60187404-d2da8f80-982d-11e9-9241-dd928da0226b.png">
</p>

This example uses [Adorable Avatars](http://avatars.adorable.io) which is an “avatar placeholder service for web developers and designers”.