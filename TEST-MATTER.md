# Test Matter

This guide describes the concepts you must know for this course's written
evaluation. It also indicates what you do not need to remember by heart. It is
not a summary of the course: use it to find out what to revise in the subjects,
guides and exercises.

The evaluation is written with pen and paper, without reference material. You
must be able to read and understand code, but you will not be asked to write
complete, correct code from memory.

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [Plan](#plan)
  - [Basics](#basics)
  - [JavaScript](#javascript)
  - [Creating a Web Service](#creating-a-web-service)
  - [Deploying Your Web Service](#deploying-your-web-service)
  - [Creating a REST API](#creating-a-rest-api)
  - [Documenting and Testing a REST API](#documenting-and-testing-a-rest-api)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Plan

### Basics

- [HTTP & REST introduction](https://mediacomem.github.io/comem-archioweb/2026-2027/subjects/rest/)

  You must know:
  - What a web service is.
  - What REST is, and what a RESTful API is.
  - What the client-server, statelessness and uniform interface constraints of
    REST mean.
  - The basic principles of REST applied to HTTP: resources, URLs, HTTP methods
    and representations.
  - The difference between a resource and its representation.
  - What a URL is, and its parts: scheme, host, port, path, query string and
    fragment.
  - That HTTP is a request-response protocol.
  - The parts of an HTTP request (method, path, query string, headers and body)
    and of an HTTP response (status code, reason phrase, headers and body), and
    how to identify them in a raw request or response.
  - What content negotiation is.
  - The purpose of the `GET`, `POST`, `PUT`, `PATCH` and `DELETE` methods.
  - The difference between `PUT` and `PATCH`, and why `PUT` should not support
    partial updates.
  - What a safe method and an idempotent method are, and which of the methods
    above are safe or idempotent.
  - The purpose of the `Accept`, `Content-Type`, `Location` and `Authorization`
    headers.
  - The status code classes (`2xx`, `3xx`, `4xx`, `5xx`) and the difference
    between client errors and server errors.
  - The difference between `401 Unauthorized` and `403 Forbidden`.
  - How the create, read, update and delete (CRUD) operations map to HTTP
    methods on a collection and on a single resource, and what kind of response
    they usually get when they succeed or fail.

  You do not need to know:
  - Big web services, remote procedure calls, SOAP or WSDL.
  - Other REST architectural constraints: cacheability, layered system and code
    on demand.
  - The history and versions of HTTP.
  - How to write a raw HTTP request or response from memory.
  - The `HEAD` and `OPTIONS` methods.
  - Other headers.
  - The numbers and reason phrases of individual status codes. When a question
    needs one, it is given.
  - Batch operations on collections.
  - How to use Postman or the `curl` command.
  - How to create a GitHub access token.

### JavaScript

You are expected to know what you learned about JavaScript in other courses. The
[JavaScript
subjects](https://mediacomem.github.io/comem-archioweb/2026-2027/subjects/js/),
the [JavaScript exercises](exercises/javascript.md) and the [asynchronous
JavaScript guide](guides/async-js.md) can help you revise. There will be few
questions on JavaScript itself, but you must be able to read and understand the
code of a Node.js and Express application. The most important concepts for this
course are:

- Functions as values: passing a function as an argument (a callback), and
  returning a function from a function.
- Arrow functions, destructuring, and the spread and rest syntax.
- Promises and `async`/`await`: that an `async` function always returns a
  promise, how to run asynchronous operations one after the other or in
  parallel, and how to handle errors in asynchronous code.
- ECMAScript modules: named and default exports, and how to import them.
- What JSON is, and how to convert JavaScript values to and from JSON.

### Creating a Web Service

- [Node.js introduction](https://mediacomem.github.io/comem-archioweb/2026-2027/subjects/node/)

  You must know:
  - What Node.js is: a JavaScript runtime that runs outside the browser, with an
    event-driven, non-blocking I/O model.
  - That the `process` object gives access to environment variables.
  - The difference between synchronous and asynchronous code, what non-blocking
    I/O is, and which operations are I/O (file system, database, HTTP
    requests).
  - That your code runs in a single thread, and that asynchronous callbacks only
    run once the synchronous code has finished.
  - What the call stack is, how to read a stack trace, and what a stack overflow
    is.
  - What the event loop does, and the role of platform APIs (e.g. `setTimeout`
    or the file system).
  - How to predict the order of execution of code that mixes synchronous code,
    `setTimeout`, promises, `await` and `Promise.all`.
  - How to recognize and fix mistakes in asynchronous code, for example a
    missing `await`, an error that is caught but not handled, or an `async`
    callback passed to `forEach`.

  You do not need to know:
  - The Node.js release schedule and LTS policy, how to install Node.js, or the
    REPL.
  - The list of core modules.
  - Command-line arguments (`process.argv`).
  - Other event-driven architectures (Event Machine, nginx, Twisted).
  - Event emitters.
  - The Node.js callback convention (error-first callbacks) and callback hell.
  - The options of the `node` command.
  - The exact APIs of the `fs`, `http` and `process` modules.

- [npm](https://mediacomem.github.io/comem-archioweb/2026-2027/subjects/npm/)

  You must know:
  - What a package manager is and why you would use one, and what the npm
    registry is.
  - What the `package.json` file is for: it describes a project, its
    dependencies and its scripts.
  - What the `node_modules` directory is, and how npm fills it from the
    dependencies listed in `package.json`.
  - The difference between production and development dependencies.
  - That an installed package is imported by its name, while your own files are
    imported by their relative path.
  - What `package-lock.json` is for, and why you commit it to Git but not
    `node_modules`.
  - That npm provides standard commands to install a project's dependencies,
    start it, run its tests, and run other scripts defined in its
    `package.json`.

  You do not need to know:
  - Other package managers.
  - The exact names and options of npm commands, or their output.
  - Global packages and `npx`.
  - Semantic versioning, version ranges, keeping dependencies up to date,
    `npm audit` and the `engines` field.
  - How to publish a package.

- [Express](https://mediacomem.github.io/comem-archioweb/2026-2027/subjects/express/)

  You must know:
  - What Express is: a minimalist web framework for Node.js, built mainly
    around routing and middleware.
  - What a middleware is, what it can do (run code, change the request and the
    response, end the request-response cycle, call the next middleware), and
    that middlewares form a chain that runs in order.
  - The difference between a middleware plugged in for every request, for a
    path prefix, or for an HTTP method and a path.
  - How a middleware can attach data to the request for the next middlewares,
    and that a route can have its own chain of middlewares.
  - That the request body is parsed by a middleware.
  - What an error-handling middleware is, and how an error skips the normal
    middlewares to reach it.
  - That a middleware can read every part of the request (route and query
    parameters, headers, body) and set the status code, headers and body of the
    response.
  - What route parameters are.
  - What a router is, why you would use one, and how mounting it on a path adds
    a prefix to its routes.

  You do not need to know:
  - Template engines, or serving static files.
  - How to get the starter application, or live reload (`--watch`, nodemon).
  - The exact names of the methods and properties of `app`, `req`, `res` and
    routers.
  - Advanced route paths and nested routers.
  - The differences between Express 4 and Express 5.
  - The `morgan` and `http-errors` packages.

- [MongoDB](https://mediacomem.github.io/comem-archioweb/2026-2027/subjects/mongodb/)

  You must know:
  - What MongoDB is: a document-oriented database whose documents are JSON-like
    and can contain other documents and arrays.
  - What a collection is, and what it means that collections have no schema,
    unlike SQL tables.
  - What the `_id` field is, and that by default it holds an `ObjectId`.
  - That related data can be either embedded in a document (e.g. a person's
    address) or stored in another document referenced by its `_id` (e.g. a
    film's director), and that each is better in some situations.
  - What you can do when querying documents: filter them (including on nested
    documents and arrays, and with comparison and logical operators), select
    their fields, sort them, skip or limit them, and count them.
  - That you can update, replace or delete the documents that match a filter.
  - What a unique index is.
  - That MongoDB stores geospatial data with dedicated types (GeoJSON).

  You do not need to know:
  - The exact syntax of queries, methods and operators.
  - How to install MongoDB, connect with `mongosh` or switch databases.
  - Upserts and atomic operations.
  - Other kinds of indexes, and query performance.
  - The structure of an `ObjectId`.
  - Replication, sharding and text search.
  - The GeoJSON format, geospatial indexes and geospatial queries.

- [Mongoose](https://mediacomem.github.io/comem-archioweb/2026-2027/subjects/mongoose/)

  You must know:
  - What an object-document mapper (ODM) is, and how Mongoose schemas, models
    and documents relate.
  - What a schema can define: types, default values, nested documents and
    arrays.
  - That fields missing from the schema are dropped.
  - That schemas have basic built-in validations, that you can write custom
    ones, and that saving an invalid document fails with a validation error.
  - That `unique` is not a validation: it creates a unique index, and a
    duplicate gives a database error instead of a validation error.
  - That Mongoose models can make the same kinds of queries as MongoDB, and that
    the query builder helps when the filters depend on the request.

  You do not need to know:
  - The names of methods, options and built-in validations.
  - How the collection name is derived from the model, or how to choose it.
  - The `__v` field.
  - Debug mode.

### Deploying Your Web Service

You are expected to know the deployment concepts you learned in last year's
Architecture & Deployment course. You must be able to explain how you deployed
your project: where your application and its database run, how your application
gets its configuration in production (e.g. the database URL), and how a new
version is deployed.

### Creating a REST API

- [REST in depth](https://mediacomem.github.io/comem-archioweb/2026-2027/subjects/rest-advanced/)

  You must know:
  - That an API is usually considered RESTful when it identifies resources with
    URLs and acts on them with the HTTP methods (level 2 or more of the
    Richardson maturity model).
  - How collections and their items are usually identified by URLs.
  - The difference between nested and flat URLs, and that each makes sense in
    different situations.
  - Why query parameters are better than the URL path to filter collections.
  - Why URLs should identify resources (nouns) rather than actions (verbs), and
    that an action can usually be modeled as a resource (e.g. a property, a
    sub-resource or a collection).
  - That a linked resource can be embedded, or referenced by its ID or by a
    hyperlink, and that each has advantages and drawbacks.
  - Why large collections must be paginated, and that the client must say which
    page it wants, while the server must give it enough information to get the
    other pages.

  You do not need to know:
  - The other levels of the Richardson maturity model.
  - Hypermedia and HATEOAS.
  - The `Link` header and link relations.
  - Hypermedia formats (HAL, JSON:API, etc.) and custom media types.
  - The `OPTIONS` method.
  - The real-world APIs given as examples.
  - The different pagination conventions, or cursor pagination.
  - Alternatives to REST.

- [Express best practices](https://mediacomem.github.io/comem-archioweb/2026-2027/subjects/express-best-practices/)

  You must know:
  - Why configuration should come from environment variables instead of being
    hardcoded: it differs between environments (e.g. development and
    production), and secrets must not be in the code.
  - That environment variables are always strings (or missing), and why an
    application should validate its configuration when it starts and fail,
    instead of falling back to an unsafe default.
  - What the `.env` file is for, and why it must not be committed.
  - Why an error caused by the client's data, such as invalid data or a
    duplicate value in a unique field, should give a client error with a clear
    message rather than a server error.

  You do not need to know:
  - How to set environment variables in a shell or on a cloud platform, or how
    to load a `.env` file.
  - How to organize a configuration file.
  - The `debug` package and other logging libraries.
  - How to recognize specific database errors in code, or which status codes to
    use for them.

- [Express with Mongoose](https://mediacomem.github.io/comem-archioweb/2026-2027/subjects/express-mongoose/)

  You must know:
  - That a Mongoose reference to another document can be populated, i.e.
    replaced by the referenced document, for example to embed a linked resource
    in a response.
  - What an aggregation pipeline is: documents go through stages that each
    transform them, and it can combine data from several collections (like a
    join in SQL).

  You do not need to know:
  - How to declare a reference in a schema, or how to populate it.
  - The stages and operators of the aggregation pipeline.
  - How filtering and pagination are implemented with Express and Mongoose.

- [Express authentication](https://mediacomem.github.io/comem-archioweb/2026-2027/subjects/express-auth/)

  You must know:
  - The difference between identification, authentication and authorization.
  - Why passwords must not be stored in plain text, and how storing only their
    hash is enough to check a password when a user logs in.
  - What a hash function is in principle, and the difference between hashing
    and encryption.
  - What a salt is, and why it protects against precomputed hashes (rainbow
    tables).
  - Why fast hash functions are bad for passwords, and what a password hashing
    function such as bcrypt adds: it is slow on purpose, its cost can be
    adjusted, and it stores the salt in the hash.
  - Why the fields a client may set must be chosen explicitly (e.g. so that
    nobody can register as an administrator, or set the owner of a resource).
  - That the password hash must never be sent in API responses.
  - What an authentication token is, how it differs from a server-side session,
    and why it suits a stateless API.
  - The three parts of a JSON Web Token (JWT), that its signature prevents
    anyone without the secret from creating or modifying a token, and that
    anyone can read its payload.
  - That a JWT usually indicates at least who the authenticated user is (the
    subject) and when the token expires, and that it can contain any other
    claim.
  - That a JWT stays valid until it expires, which is why it should always
    expire.
  - Why the secret used to sign JWTs must be kept secret, and therefore never
    committed.
  - Why the signing secret must be long and random.
  - Why a token must be kept secret like a password, and only sent over HTTPS.
  - The authentication flow: the client logs in with its credentials to get a
    token, then sends it as a bearer token in the `Authorization` header, and
    gets a `401` response when it is missing or invalid.
  - That authentication is usually done by a middleware placed before the
    routes that need it, which rejects requests without a valid token and passes
    the identity of the user to the next middlewares.
  - How authorization can be checked by ownership of a resource, or by roles
    stored in the user and included in the token, and why authentication comes
    before authorization.

  You do not need to know:
  - How hash functions work, or the properties of cryptographic hash functions.
  - The APIs and options of the `bcrypt` and `jsonwebtoken` packages.
  - The format of a bcrypt hash and the cost values.
  - How a JWT is encoded and signed (base64url, HMAC, `HS256`).
  - The names of registered claims.
  - The `WWW-Authenticate` header, or how to extract the token from the
    `Authorization` header.
  - How to hide a field from a Mongoose document's JSON.
  - NoSQL injection.
  - How to create the first administrator.
  - Where a browser client can keep its token (local storage, cookies), XSS,
    CSRF and same-site cookies.
  - Rate limiting, refresh tokens, OAuth 2.0 and OpenID Connect, Argon2 and the
    other topics of the "Going further" section.

### Documenting and Testing a REST API

- [API documentation](guides/api-documentation.md)

  You must know:
  - Why a REST API must be documented, and what its users must learn from its
    documentation before trying it: which requests they can make (path and
    query parameters, headers, body and their validation constraints) and which
    responses to expect (status codes, headers and body).
  - What OpenAPI is: a standard, language-independent description of an HTTP
    API in a JSON or YAML document, readable by both people and programs, from
    which tools can generate interactive documentation.

  You do not need to know:
  - The structure and fields of an OpenAPI document, or JSON Schema.
  - The difference between the OpenAPI specification and the Swagger tools.
  - How to serve the documentation from Express (`swagger-ui-express`,
    `js-yaml`, `swagger-jsdoc`).
  - The alternatives to OpenAPI.

- [Automated testing](https://mediacomem.github.io/comem-archioweb/2026-2027/subjects/automated-testing/)
  and the [guide to set up automated tests](guides/set-up-automated-tests.md)

  You must know:
  - What automated testing is: separate test software that runs tests
    automatically and compares actual outcomes with expected ones.
  - The disadvantages of manual testing, and why automated tests complement it
    rather than replace it.
  - Why a unit test must be written in the same language as the code it tests,
    while an API or browser test can be written in any language.
  - What unit, integration and system (end-to-end) tests check, and the
    advantages and disadvantages of each.
  - What an API test is: it makes HTTP requests to an API and checks the
    responses and side effects, and why it checks exactly what the API's
    clients will see.
  - What a unit is, and how a test is built from the inputs, outputs and side
    effects of the code it tests.
  - What an assertion is.
  - The Arrange, Act, Assert structure of a test.
  - What a side effect is, and why a test should check side effects, including
    unwanted ones (e.g. that a refused request did not change the database).
  - That tests can show the presence of bugs but never their absence, and that
    you must choose which cases to test, because the number of execution paths
    grows exponentially.
  - What a test double is and why you would use one, and why you should not
    replace the database when your queries are your API's logic.
  - How an API test runs: the test calls the Express application directly,
    without starting a server, and the application uses its real routes,
    middlewares and models. Why the application is defined separately from the
    code that starts the server.
  - Why tests use a separate database.
  - How to read and understand an API test: its `describe`/`it` structure, the
    hooks that run before or after each test or all tests (and their scope
    inside a `describe` block), the request it makes, and its assertions on the
    status code, headers and body of the response.
  - Why comparing a whole response body, or a whole saved document, is better
    than checking a few of its properties (e.g. an unexpected password hash
    makes the test fail), and how to check values you cannot know in advance,
    such as a generated ID.
  - Why a test should also check what was saved in the database, not only the
    response.
  - The two ways to make tests reproducible: always start from the same state
    (e.g. by wiping the database before each test), or use different data every
    time.
  - What a test fixture is, and why each test should set up its own.
  - How a test can authenticate, e.g. by generating a valid token for a user
    created as a fixture.
  - What makes a good test: reproducible, independent, focused and thorough
    (testing error cases, not only the "happy path"), and what a flaky test is.
  - Why test files that run in parallel and share a database can cause flaky
    tests, and how to avoid it.
  - What code coverage measures (lines and branches), what it tells you (where
    tests are missing) and what it does not (whether the code was checked), and
    why 100% coverage is rarely worth aiming for.
  - The benefits of automated tests: finding problems early, documenting the
    system, preventing regressions, and changing code without fear.
  - What test-driven development is (red, green, refactor), and why you would
    use it.
  - Why tests matter even more with code written by an AI assistant, and what to
    watch for (tests that are changed or weakened, tests that cannot fail).

  You do not need to know:
  - The test runners and tools for each language, and for browser, mobile and
    load testing.
  - The test pyramid and the testing trophy.
  - The exact functions, methods and options of `node:test`, `node:assert` and
    SuperTest.
  - The commands and options to run tests, measure coverage, set a minimum
    coverage, limit parallelism, filter tests or use watch mode.
  - How tests select their database, or the test environment file.
  - The kinds of test doubles (stubs, mocks and fakes), how to write one, and
    the `mock` API.
  - The other setup steps of the guide: disconnecting from the database,
    removing logs, refusing to clean up a database that is not meant for tests,
    the `expect` package and `--test-force-exit`.
  - HTML coverage reports (c8).
  - How to set up GitHub Actions, and its billing.
  - MongoDB Memory Server and transactional testing.
  - Performance tests.
  - Behavior-driven development, Given/When/Then, and Goodhart's law.
  - What continuous integration is.
