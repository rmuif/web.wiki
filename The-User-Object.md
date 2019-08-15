React + Material-UI + Firebase provides an additional layer on top of [`firebase.User`](https://firebase.google.com/docs/reference/js/firebase.User) which contains the following fields:

- `firstName`
- `lastName`
- `username` (priority over [`firebase.User.displayName`](https://firebase.google.com/docs/reference/js/firebase.User#display-name))
- `lastChangedPassword` (present if the user has changed their password)
- `theme`
  - `primaryColor`
  - `secondaryColor`
  - `dark`

The user object is synchronized via [Firebase Cloud Firestore](https://firebase.google.com/docs/firestore) and is updated in real-time. This includes the appearance settings found in the `theme` map, which used to be session-based in v1.0. Changing the appearance settings on one device will propagate to all other devices signed in to the same account. Thanks to [Glenn Rempe](https://github.com/grempe) for [bringing attention](https://github.com/Phoqe/react-material-ui-firebase/issues/84) to this neat little feature.