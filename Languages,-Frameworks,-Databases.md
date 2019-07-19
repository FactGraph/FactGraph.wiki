> This is a list of possible languages and frameworks for the backend and frontend.

## Things to Consider

* If this project succeeds, performance will be extremely important. 
* The workload will be very read-heavy, so caching with Memcached/Redis/CDN is a top priority.
* This project will probably be staffed by volunteers (at least at the beginning), and we won't have much funding. We might be able to attract developers if we choose some interesting languages/frameworks. (I would also like to have some fun and learn some new technologies.)
  * On the other hand, more people would be able to contribute if we chose more languages like JavaScript, PHP, or Python.
* Bugs in any data processing logic could be catastrophic, and completely change the outcomes. Type safety and test coverage is very important.

## Backend Web Server

* [Elixir](http://elixir-lang.org), [Phoenix](https://phoenixframework.org/)
* [Go](https://golang.org/), [Revel](https://revel.github.io/)
* [Ruby](https://www.ruby-lang.org/en/), [Rails](https://rubyonrails.org/)
* [Clojure](https://clojure.org/), [Luminus](http://www.luminusweb.net/)
  * [Companies using Clojure](https://leonid.shevtsov.me/post/companies-that-are-using-clojure/)
* [Haskell](https://www.haskell.org/), [Yesod/Persistent](https://www.yesodweb.com/book/persistent)
  * [Mercury.co](https://mercury.co) is modern banking software [written in Haskell](https://www.reddit.com/r/haskell/comments/8g9jj8/mercury_is_hiring_an_engineer/).

## Backend Computations / Background Jobs

* [Rust](https://www.rust-lang.org/)
* [Go](https://golang.org/), [Revel](https://revel.github.io/)
* [Elixir](http://elixir-lang.org), [Phoenix](https://phoenixframework.org/)
* [Clojure](https://clojure.org/), [Luminus](http://www.luminusweb.net/)

## Frontend

* [Reason](https://reasonml.github.io/)
* [ClojureScript](https://clojurescript.org/)
* [Elm](https://elm-lang.org/)
  * [YouTube: "Make the Back-End Team Jealous: Elm in Production" by Richard Feldman](https://www.youtube.com/watch?v=FV0DXNB94NE&feature=youtu.be)
* [Cycle.js](https://cycle.js.org/)
* [Svelte](https://svelte.technology/)
  * [No TypeScript yet](https://github.com/sveltejs/svelte/issues/1639)
* [TypeScript](https://www.typescriptlang.org/), ES6
* [React](https://reactjs.org/), [Redux](https://redux.js.org/)
* [Vue](https://vuejs.org/), [Vuex](https://vuex.vuejs.org/)

## Databases

* [Neo4J](https://neo4j.com/)
* [Postgres](https://www.postgresql.org/)
* [Redis](https://redis.io/)