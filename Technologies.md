# Technologies

## General Stuff

### JSON

JSON is a text format that many languages understand.

[JSON syntax](https://www.json.org/json-en.html)

[JSON Editor Online](https://jsoneditoronline.org)

### Heroku

Heroku is a deployment service.

[Heroku documentation](https://devcenter.heroku.com/categories/reference)

Heroku provides "buildpacks" which are basically default build configurations.
We're using "emk/rust" (that's its name on the Buildpack Registry):

[emk/rust repository](https://github.com/emk/heroku-buildpack-rust)

[Example using Rocket](https://github.com/emk/rust-buildpack-example-rocket)

We are currently online at
[notcord-heroku.herokuapp.com](https://notcord-heroku.herokuapp.com/)

## Backend

### Rust

Rust is a systems programming language similar to C++.

[The Rust Programming Language](https://doc.rust-lang.org/book/)

[Rust standard library API](https://doc.rust-lang.org/std/index.html)

### Rustup

Rustup is a toolchain manager for Rust. It lets you install Rust and switch
between Rust toolchains.

[Rustup website](https://rustup.rs)

### Cargo

Cargo is a package manager and build system for Rust. It is essentially the
Rust equivalent of yarn. It includes many useful subcommands (see `cargo
list`).

[The Cargo Book](https://doc.rust-lang.org/cargo/)

### Rocket

Rocket is a Rust crate (library) for building web applications. Its primary
task is to take HTTP requests and send HTTP responses.

[Rocket guide](https://rocket.rs/v0.4/guide/)

[Rocket API](https://api.rocket.rs/v0.4/rocket/)

The stable version of Rocket is only available on nightly Rust.

### SQLite

SQLite is a C library which implements SQL (but doesn't completely conform to
the SQL standard).

[SQLite website](https://www.sqlite.org/index.html)

### Rusqlite

Rusqlite is a crate that provides bindings to SQLite. Rocket re-exports the
rusqlite crate via the `sqlite_pool` feature flag.

[Rusqlite API](https://docs.rs/rusqlite/0.14.0/rusqlite/index.html)

[Rocket database
support](https://api.rocket.rs/v0.4/rocket_contrib/databases/index.html#database-support)

### Serde

Serde is a crate for serialising and deserialising Rust types. For example, it
allows you to convert between a Rust struct and a JSON string.

### Bcrypt

Bcrypt is a crate implementing the bcrypt password-hashing algorithm.

[bcrypt docs](https://docs.rs/bcrypt/0.9.0/bcrypt/index.html)

## Frontend

### Yarn

Yarn is a package manager and build system for JavaScript.

[Yarn website](https://yarnpkg.com)

### React

React is a JavaScript library for building user interfaces.

[React website](https://reactjs.org)

### Jest

Jest is a JavaScript testing framework.

[Jest website](https://jestjs.io)
