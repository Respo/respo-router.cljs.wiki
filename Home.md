`respo-router` is the router component designed for [Respo](http://respo.site). It's almost the same as [router-as-view](https://github.com/react-china/router-as-view) which is designed with React.js .

> This module is not well tested in production yet. Be cautious if you want to use it.

Here's an [example showing how to use it](https://github.com/Respo/minimal-router/blob/master/src/minimal_router/main.cljs).

The main idea behind `respo-router` is **routers follow the MVC pattern too**. So the Model part of router is stored in `store` and the view part is a component mounted in component tree.

There are two ways the url may change:

* `popstate` events
* store updates with the Model of the router changed

For `popstate` events, since `respo-router.util.listener/listen!` is called, url changes will be captured and be turned to a `:router/route` action. Then it's like normal store updates.

Store updates are followed by component tree rerenderings. When it's detected that `(not= old-router new-router)`, tab location will be updated.

Address manipulation is achieved with `(render-url! router dict mode)`, which will compare the `router` to a cached version and decide how to update.

The `router` here is an HashMap representation of current router parsed from the address like `/a/b?c=d`:

```clojure
(def router-demo
  {:name "a"            ; parsed from "/a"
   :data {"arg" "b"}    ; parsed from "/b" by a rule '("a" ["arg"])
   :query {"c" "d"}     ; parsed from "?c=d"
   :segments []
   :router nil})        ; maybe there are nested routers
```

The rules to parse the router can be:

```clojure
(def dict
  {"home" []
   "a" ["arg"]})
```

Find out more in the [demo](https://github.com/Respo/minimal-router/blob/master/src/minimal_router/main.cljs).

It's not mature yet so APIs may change for new features.