## The Handler type

A Handler, as the name implies, handle requests.

A Handler responds to an HTTP request.
It writes reply headers and data to the
Context.ResponseWriter() and then return.
Returning signals that the request is finished;
it is not valid to use the Context after or
concurrently with the completion of the Handler call.

Depending on the HTTP client software, HTTP protocol version,
and any intermediaries between the client and the iris server,
it may not be possible to read from the
Context.Request().Body after writing to the context.ResponseWriter().
Cautious handlers should read the Context.Request().Body first, and then reply.

Except for reading the body, handlers should not modify the provided Context.

If Handler panics, the server (the caller of Handler) assumes that
the effect of the panic was isolated to the active request.
It recovers the panic, logs a stack trace to the server error log
and hangs up the connection.

```go
type Handler func(iris.Context)
```

Once the handler is registered, we can use the returned [`Route`](https://godoc.org/github.com/kataras/iris/core/router#Route) instance to give a name to the handler registration for easier debugging or match relative paths in views. For more information, checkout the [[Reverse lookups|Routing-reverse-lookups]] section.

## API

All HTTP methods are supported, developers can also register handlers on the same path with different methods.

The first parameter is the HTTP Method,
second parameter is the request path of the route,
third variadic parameter should contain one or more `iris.Handler` executed
by the registered order when a client requests for that specific resouce path from the server.

Example code:

```go
app := iris.New()

app.Handle("GET", "/contact", func(ctx iris.Context) {
    ctx.HTML("<h1> Hello from /contact </h1>")
})
```

In order to make things easier for the end-developer, iris provides method helpers for all HTTP Methods.
The first parameter is the request path of the route,
second variadic parameter should contains one or more iris.Handler executed
by the registered order when a user requests for that specific resouce path from the server.

Example code:

```go
app := iris.New()

// Method: "GET"
app.Get("/", handler)

// Method: "POST"
app.Post("/", handler)

// Method: "PUT"
app.Put("/", handler)

// Method: "DELETE"
app.Delete("/", handler)

// Method: "OPTIONS"
app.Options("/", handler)

// Method: "TRACE"
app.Trace("/", handler)

// Method: "CONNECT"
app.Connect("/", handler)

// Method: "HEAD"
app.Head("/", handler)

// Method: "PATCH"
app.Patch("/", handler)

// register the route for all HTTP Methods
app.Any("/", handler)

func handler(ctx iris.Context){
    ctx.Writef("Hello from method: %s and path: %s\n", ctx.Method(), ctx.Path())
}
```

## Grouping Routes

A set of routes that are being groupped by path prefix can (optionally) share the same middleware handlers and template layout.
A group can have a nested group too.

`.Party` is being used to group routes, developers can declare an unlimited number of (nested) groups.

Example code:

```go
app := iris.New()

users := app.Party("/users", myAuthMiddlewareHandler)

// http://localhost:8080/users/42/profile
users.Get("/{id:uint64}/profile", userProfileHandler)
// http://localhost:8080/users/messages/1
users.Get("/messages/{id:uint64}", userMessageHandler)
```

The same could be also written using the `PartyFunc` method which accepts the child router(the Party).

```go
app := iris.New()

app.PartyFunc("/users", func(users iris.Party) {
    users.Use(myAuthMiddlewareHandler)

    // http://localhost:8080/users/42/profile
    users.Get("/{id:uint64}/profile", userProfileHandler)
    // http://localhost:8080/users/messages/1
    users.Get("/messages/{id:uint64}", userMessageHandler)
})
```

Unlike other routers you'd seen, the Iris' one can handle various route paths without confliction between them.

Matches only GET "/".

```go
app.Get("/", indexHandler)
```

Matches all GET requests prefixed with `"/assets/**/*"`, it's a wildcard with `ctx.Params().Get("asset")` equals to any following path after the `/assets/`.

```go
app.Get("/assets/{asset:path}", assetsWildcardHandler)
```

Matches all GET requests prefixed with `"/profile/"`
and followed by a single path part.

```go
app.Get("/profile/{username:string}", userHandler)
```

Matches only GET `"/profile/me"` and 
it does not conflict with `/profile/{username:string}`
or any root wildcard `/{root:path}`.

```go
app.Get("/profile/me", userHandler)
```


Matches all GET requests prefixed with `/users/`
and followed by a number which should be equal or higher than 1.

```go
app.Get("/user/{userid:int min(1)}", getUserHandler)
```

Matches all DELETE requests prefixed with `/users/`
and following by a number which should be equal or higher than 1.

```go
app.Delete("/user/{userid:int min(1)}", deleteUserHandler)
```


Matches all GET requests except the ones that are already handled by other routes. For example in this case by the above routes; `/`, `/assets/{asset:path}`, `/profile/{username}`,  `"/profile/me"`, `/user/{userid:int ...}`. It does not conflict with the rest of the routes(!).

```go
app.Get("{root:path}", rootWildcardHandler)
```

You may wonder what the `{id:uint64}` or `:path` or `min(1)` are. They are (typed) dynamic path parameters and functions can be registered on them. Learn more by reading the [[Path Parameter Types|Routing-path-parameter-types]].
