### Overview

[Om](https://github.com/swannodette/om) is [David Nolen](https://github.com/swannodette)'s thin ClojureScript wrapper around Facebook's [React](http://facebook.github.io/react/index.html). The combination allows for a clean functional approach to DOM-centric client programming, leveraging the strengths of Clojure and [[core.async|core.async]] for browser-based client development.

### Facebook React

To use Om, you really need to first understand React. The React [documentation](http://facebook.github.io/react/docs/) and [blog](http://facebook.github.io/react/blog/) are excellent, including the following articles which offer a good entry ramp.
* [React tutorial](http://facebook.github.io/react/docs/tutorial.html)
* [React philosophy](http://facebook.github.io/react/blog/2013/11/05/thinking-in-react.html)
* [Lifecycle spec](http://facebook.github.io/react/docs/component-specs.html)

### Om Documentation and Tutorials

Next, several tutorials will ease you into the Om syntax and approach to reactive programming:
* David Nolen's [intro](https://github.com/swannodette/om/wiki/Basic-Tutorial) to creating an Om-based project with [[Light Table|Light Table]]. Mimmo Cosenza has created a [guide](https://github.com/magomimmo/om-start-template) explaining how to use [[Emacs|Emacs]] and [[nRepl|nRepl]] instead.
* Nolen has also included decent [documentation](http://github.com/swannodette/om/wiki/Documentation) and [overview](http://github.com/swannodette/om/wiki/Conceptual-overview) in the [Om readme](https://github.com/swannodette/om/blob/master/README.md), but these are definitely easier to understand once you've read some of the supporting React documents.
* Easy-to-read beginner's [guide](http://www.lexicallyscoped.com/2013/12/25/slice-of-reactjs-and-cljs.html) showing some of what Om adds to the plate over React.

### Demos, sample code, and third-party apps

* [Goya](https://github.com/jackschaedler/goya) a pixel-art editor.

### Interesting bits that I've not yet looked at too carefully
* Leiningen [template](https://github.com/jalehman/om-starter) that makes it easier to run server and build client from a single cli command.
* The React tutorial, redone [here](https://github.com/jalehman/react-tutorial-om) and [here](https://github.com/jalehman/omtut-starter) in Om.