[Firebase](https://firebase.google.com), owned by Google, offers a rich database and hosting environment.

Side note: The [Firebase 3.0 porting guide](https://firebase.google.com/support/guides/firebase-web) contains a lot of useful info.

### Matchbox layer for Clojure/ClojureScript
* [Matchbox](https://github.com/crisptrutski/matchbox) - Canonical Firebase wrapper for Clojure and ClojureScript, but has not been updated for Firebase 3.0. Therefore seems to lack modern login/auth support.
* [Matchbox v3](https://github.com/thosmos/matchbox) - Fork for Firebase 3.0
* [Firebase-cljs](https://github.com/degree9/firebase-cljs) - Apparently the latest port to Firebase 3.0, and a [project](https://github.com/velveteer/crossed/blob/master/src/app/handlers.cljs) that uses it.

### Other directions
* Timothy Pratley's [VoterX](https://github.com/timothypratley/voterx/blob/master/src/cljs/voterx/firebase.cljs) code.
* Conor White-Sullivan's [re-frame subscriptions](https://gist.github.com/Conaws/b06179d73886d22eb07226f1f17c1a21)
* His Firebase+DataScript [integration](https://github.com/Conaws/clojunto/blob/master/src/cljs/clojunto/fire/router.cljs) and [auth](https://github.com/Conaws/clojunto/blob/master/src/cljs/clojunto/fire/auth.cljs) code.
