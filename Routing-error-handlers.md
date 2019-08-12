# Error handlers

You can define your own handlers when a specific http error code occurs.

Error codes are the http status codes that are bigger than or equal to 400, like 404 not found and 500 internal server error.

Example code:

```go
package main

import "github.com/kataras/iris"

func main(){
    app := iris.New()
    app.OnErrorCode(iris.StatusNotFound, notFound)
    app.OnErrorCode(iris.StatusInternalServerError, internalServerError)
    // to register a handler for all "error"
    // status codes(kataras/iris/context.StatusCodeNotSuccessful)
    // defaults to < 200 || >= 400:
    // app.OnAnyErrorCode(handler)
    app.Get("/", index)
    app.Run(iris.Addr(":8080"))
}

func notFound(ctx iris.Context) {
    // when 404 then render the template
    // $views_dir/errors/404.html
    ctx.View("errors/404.html")
}

func internalServerError(ctx iris.Context) {
    ctx.WriteString("Oups something went wrong, try again")
}

func index(ctx iris.Context) {
    ctx.View("index.html")
}
```

> Learn more about [[View]].

## The Problem type

Iris has a builtin support for the [Problem Details for HTTP APIs](https://tools.ietf.org/html/rfc7807).

The `Context.Problem` sends a response like JSON but with indent of "  " and
content type of "application/problem+json".

```go
func newProductProblem(productName, detail string) iris.Problem {
    return iris.NewProblem().
        Type("/product-error").
        Title("Product validation problem").
        Detail(detail).
        Status(iris.StatusBadRequest).
        Key("productName", productName)
}

func fireProblem(ctx iris.Context) {
    ctx.Problem(newProductProblem("product name", "problem error details"))
}
```

Full example can be found at [_examples/routing/http-errors](https://github.com/kataras/iris/blob/master/_examples/routing/http-errors/main.go).
