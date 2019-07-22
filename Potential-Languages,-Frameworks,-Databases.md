> This is a list of possible languages and frameworks for the backend and frontend.

## Things to Consider

* If this project succeeds, performance will be extremely important (especially for calculation jobs that propagate changes through the graph.) 
* The workload will be very read-heavy, so caching with Memcached/Redis/CDN is a top priority.
* This project will probably be staffed by volunteers (at least at the beginning), and we won't have much funding. We might be able to attract developers if we choose some interesting languages/frameworks. (I would also like to have some fun and learn some new technologies.)
  * On the other hand, more people would be able to contribute if we chose more languages like JavaScript, PHP, or Python.
* We really need to avoid any bugs in data processing logic. They could completely change the outcomes. So type safety and test coverage is very important.

# Options

> Most likely choices are in **bold**.


--------------------

## API

* **[GraphQL](https://graphql.org/)**
* [Swagger](https://swagger.io/) / [OpenAPI](https://swagger.io/docs/specification/about/)

## Backend (maybe just an API)

* **[Elixir](http://elixir-lang.org)**, [Phoenix](https://phoenixframework.org/)
  * [Elchemy](https://github.com/wende/elchemy): "Write Elixir code using statically-typed Elm-like syntax."
* [Crystal](https://crystal-lang.org/)
* [Go](https://golang.org/), [Revel](https://revel.github.io/)
* [Ruby](https://www.ruby-lang.org/en/), [Rails](https://rubyonrails.org/)
* [TypeScript](https://www.typescriptlang.org/), [Node.js](https://nodejs.org/en/)
  * [TypeScript Node Starter on GitHub](https://github.com/microsoft/TypeScript-Node-Starter)
* [OCaml](https://ocaml.org/), [Eliom](http://ocsigen.org/eliom/6.6/manual/intro)
  * [OCaml Forums - About Web Development](https://discuss.ocaml.org/t/about-web-development/154) 
  * [ocaml-community/awesome-ocaml](https://github.com/ocaml-community/awesome-ocaml)
* [Clojure](https://clojure.org/), [Luminus](http://www.luminusweb.net/)
  * [Companies using Clojure](https://leonid.shevtsov.me/post/companies-that-are-using-clojure/)
* [Haskell](https://www.haskell.org/), [Yesod/Persistent](https://www.yesodweb.com/book/persistent)
  * [An opinionated guide to Haskell in 2018](https://lexi-lambda.github.io/blog/2018/02/10/an-opinionated-guide-to-haskell-in-2018/)
  * [Mercury.co](https://mercury.co) is modern banking software [written in Haskell](https://www.reddit.com/r/haskell/comments/8g9jj8/mercury_is_hiring_an_engineer/).
* [Idris](https://www.idris-lang.org/)
  * [joaomilho/awesome-idris](https://github.com/joaomilho/awesome-idris)
* [Reason](https://reasonml.github.io/), [Opium](https://github.com/rgrinberg/opium) (or Node.js)
  * [Reddit: Reason web servers/framework and ORM suggestions?](https://www.reddit.com/r/reasonml/comments/7t6j6p/reason_web_serversframework_and_orm_suggestions/)
  * [ReasonML Forums: What’s your actual backend language and why?](https://reasonml.chat/t/whats-your-actual-backend-language-and-why/292/6)
    * => Mostly JS / Node.js

## Backend Computations / Background Jobs

> We will need to run a lot of computations to propagate weights throughout the graph and calculate final probabilities and outcomes.

* **[Rust](https://www.rust-lang.org/)**
* **[Elixir](http://elixir-lang.org) / [Elchemy](https://github.com/wende/elchemy)**
* [Idris](https://www.idris-lang.org/)
* [Go](https://golang.org/)
* [Clojure](https://clojure.org/)
* [OCaml](https://ocaml.org/)

## Frontend

* **[ReasonML](https://reasonml.github.io/)**
* [Elm](https://elm-lang.org/)
  * [YouTube: "Make the Back-End Team Jealous: Elm in Production" by Richard Feldman](https://www.youtube.com/watch?v=FV0DXNB94NE&feature=youtu.be)
* [ClojureScript](https://clojurescript.org/)
  * [re-frame](https://github.com/Day8/re-frame)
* [Cycle.js](https://cycle.js.org/)
* [Svelte](https://svelte.technology/)
  * [No TypeScript yet](https://github.com/sveltejs/svelte/issues/1639)
* [TypeScript](https://www.typescriptlang.org/), ES6
* [React](https://reactjs.org/), [Redux](https://redux.js.org/)
* [Vue](https://vuejs.org/), [Vuex](https://vuex.vuejs.org/)

## Databases

* **[Datatomic](https://www.datomic.com/)**
  * [Using Datomic as a Graph Database](https://hashrocket.com/blog/posts/using-datomic-as-a-graph-database)
* [Neo4J](https://neo4j.com/)
* **[Postgres](https://www.postgresql.org/)**
* **[Redis](https://redis.io/)**

## Infrastructure

* Cloud Provider
  * **AWS**
  * Azure 
  * Google Cloud
  * Digital Ocean
* **CloudFlare**
* **Netlify**
* GitHub Pages
* **[Convox](https://convox.com/)**
* **[Kubernetes](https://kubernetes.io/)** (EKS)

## Blog

* **[Ghost](https://ghost.org/)**
* [WordPress](https://wordpress.com/)
* [Hugo](https://gohugo.io/)
