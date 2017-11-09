Installation
------------

 The only requirement is [Go 1.9](https://golang.org/dl)

```bash
$ go get -u github.com/kataras/iris/...
```

Iris takes advantage of the [vendor directory](https://docs.google.com/document/d/1Bz5-UB7g2uPBdOx-rw5t9MxJwkfpx90cqG9AFL0JAYo) feature. You get truly reproducible builds, as this method guards against upstream renames and deletes.

Getting Started
------------

```go
package main

import "github.com/kataras/iris"

func main() {
    app := iris.New()
    // Load all templates from the "./views" folder
    // where extension is ".html" and parse them
    // using the standard `html/template` package.
    app.RegisterView(iris.HTML("./views", ".html"))

    // Method:    GET
    // Resource:  http://localhost:8080
    app.Get("/", func(ctx iris.Context) {
        // Bind: {{.message}} with "Hello world!"
        ctx.ViewData("message", "Hello world!")
        // Render template file: ./views/hello.html
        ctx.View("hello.html")
    })

    // Method:    GET
    // Resource:  http://localhost:8080/user/42
    //
    // Need to use a custom regexp instead?
    // Easy;
    // Just mark the parameter's type to 'string'
    // which accepts anything and make use of
    // its `regexp` macro function, i.e:
    // app.Get("/user/{id:string regexp(^[0-9]+$)}")
    app.Get("/user/{id:long}", func(ctx iris.Context) {
        userID, _ := ctx.Params().GetInt64("id")
        ctx.Writef("User ID: %d", userID)
    })

    // Start the server using a network address.
    app.Run(iris.Addr(":8080"))
}
```

> Learn more about path parameter's types by clicking [here](https://github.com/kataras/iris/blob/master/_examples/routing/dynamic-path/main.go#L31)

```html
<!-- file: ./views/hello.html -->
<html>
<head>
    <title>Hello Page</title>
</head>
<body>
    <h1>{{.message}}</h1>
</body>
</html>
```

![overview screen](https://github.com/kataras/build-a-better-web-together/raw/master/overview_screen_1.png)

> Wanna re-start your app automatically when source code changes happens? Install the [rizla](https://github.com/kataras/rizla) tool and execute `rizla main.go` instead of `go run main.go`.

Table of Contents
------------

<a href ="https://iris-go.com/v8/recipe"> <img align="right" alt="Book cover" src="https://raw.githubusercontent.com/kataras/build-a-better-web-together/master/cover.jpg" width="300" /></a>

* [Why a new web framework](Why.md)
* [Features](Features.md)
* [Versioning](Versioning.md)
* [Overview](https://github.com/kataras/iris/tree/master/_examples/#overview)
    * [Hello world!](https://github.com/kataras/iris/blob/master/_examples/hello-world/main.go)
    * [Glimpse](https://github.com/kataras/iris/blob/master/_examples/overview/main.go)
    * [Tutorial: Online Visitors](https://github.com/kataras/iris/blob/master/_examples/tutorial/online-visitors)
    * [Tutorial: URL Shortener using BoltDB](https://medium.com/@kataras/a-url-shortener-service-using-go-iris-and-bolt-4182f0b00ae7)
    * [Tutorial: DropzoneJS + Go: How to build a file upload form](https://hackernoon.com/how-to-build-a-file-upload-form-using-dropzonejs-and-go-8fb9f258a991)
* [Structuring](https://github.com/kataras/iris/tree/master/_examples/#structuring)
    * [Bootstrapper](https://github.com/kataras/iris/blob/master/_examples/structuring/bootstrap/bootstrap)
    * [MVC with Repository and Service layer Overview](https://github.com/kataras/iris/tree/master/mvc/overview)
    * [Login (MVC with Single Responsibility package)](https://github.com/kataras/iris/tree/master/structuring/login-mvc-single-responsible-package)
    * [Login (MVC with Datamodels, Datasource, Repository and Service layer)](https://github.com/kataras/iris/tree/master/mvc/login)
* [HTTP Listening](https://github.com/kataras/iris/tree/master/_examples/#http-listening)
    * [Common, with address](https://github.com/kataras/iris/blob/master/_examples/http-listening/listen-addr/main.go)
    * [UNIX socket file](https://github.com/kataras/iris/blob/master/_examples/http-listening/listen-unix/main.go)
    * [TLS](https://github.com/kataras/iris/blob/master/_examples/http-listening/listen-tls/main.go)
    * [Letsencrypt (Automatic Certifications)](https://github.com/kataras/iris/blob/master/_examples/http-listening/listen-letsencrypt/main.go)
    * [Custom net.Listener](https://github.com/kataras/iris/blob/master/_examples/http-listening/custom-listener/main.go)
    * [SO_REUSEPORT for unix systems](https://github.com/kataras/iris/blob/master/_examples/http-listening/custom-listener/unix-reuseport/main.go)
    * [Omit server errors](https://github.com/kataras/iris/blob/master/_examples/http-listening/listen-addr/omit-server-errors/main.go)
    * [Custom HTTP Server](https://github.com/kataras/iris/blob/master/_examples/http-listening/custom-httpserver/easy-way/main.go)
    * [Custom HTTP Server (STD)](https://github.com/kataras/iris/blob/master/_examples/http-listening/custom-httpserver/std-way/main.go)
    * [Multi HTTP Servers](https://github.com/kataras/iris/blob/master/_examples/http-listening/custom-httpserver/multi/main.go)
    * [Graceful Shutdown](https://github.com/kataras/iris/blob/master/_examples/http-listening/graceful-shutdown/default-notifier/main.go)
* [Configuration](https://github.com/kataras/iris/tree/master/_examples/#configuration)
    * [Functional](https://github.com/kataras/iris/blob/master/_examples/configuration/functional/main.go)
    * [From Configuration Struct](https://github.com/kataras/iris/blob/master/_examples/configuration/from-configuration-structure/main.go)
    * [Import from YAML file](https://github.com/kataras/iris/blob/master/_examples/configuration/from-yaml-file/main.go)
    * [Import from TOML file](https://github.com/kataras/iris/blob/master/_examples/configuration/from-toml-file/main.go)
* [Routing](https://github.com/kataras/iris/tree/master/_examples/#routing-grouping-dynamic-path-parameters-macros-and-custom-context)
    * [Overview](https://github.com/kataras/iris/blob/master/_examples/routing/overview/main.go)
    * [Basic](https://github.com/kataras/iris/blob/master/_examples/routing/basic/main.go)
    * [Custom HTTP Errors](https://github.com/kataras/iris/blob/master/_examples/routing/http-errors/main.go)
    * [Dynamic Path](https://github.com/kataras/iris/blob/master/_examples/routing/dynamic-path/main.go)
    * [Root level wildcard path](https://github.com/kataras/iris/blob/master/_examples/routing/dynamic-path/root-wildcard/main.go)
    * [Reverse routing](https://github.com/kataras/iris/blob/master/_examples/routing/reverse/main.go)
    * [Custom wrapper](https://github.com/kataras/iris/blob/master/_examples/routing/custom-wrapper/main.go)
    * [Route State](https://github.com/kataras/iris/blob/master/_examples/routing/route-state/main.go)
* [MVC](https://github.com/kataras/iris/tree/master/_examples/#mvc)
    * [Hello world](https://github.com/kataras/iris/tree/master/_examples/mvc/hello-world)
    * [Session Controller](https://github.com/kataras/iris/tree/master/_examples/mvc/session-controller)
    * [Overview - Plus Repository and Service layers](https://github.com/kataras/tree/tree/master/_examples/mvc/overview)
    * [Login showcase - Plus Repository and Service layers](https://github.com/kataras/iris/tree/master/_examples/mvc/login)
* [Custom Context](https://github.com/kataras/iris/tree/master/_examples/routing/custom-context)
    * [Method Overriding](https://github.com/kataras/iris/blob/master/_examples/routing/custom-context/method-overriding/main.go)
    * [New Implementation](https://github.com/kataras/iris/blob/master/_examples/routing/custom-context/new-implementation/main.go)
* [Convert http.Handler](https://github.com/kataras/iris/tree/master/_examples/convert-handlers)
    * [From func(http.ResponseWriter, *http.Request, http.HandlerFunc)](convert-handlers/negroni-like/main.go)
    * [From http.Handler or http.HandlerFunc](convert-handlers/nethttp/main.go)
* [Subdomains](subdomains)
    * [Single](https://github.com/kataras/iris/blob/master/_examples/subdomains/single/main.go)
    * [Multi](https://github.com/kataras/iris/blob/master/_examples/subdomains/multi/main.go)
    * [Wildcard](https://github.com/kataras/iris/blob/master/_examples/subdomains/wildcard/main.go)
    * [WWW](https://github.com/kataras/iris/blob/master/_examples/subdomains/www/main.go)
* [View](https://github.com/kataras/iris/tree/master/_examples/#view)
    * [Overview](https://github.com/kataras/iris/blob/master/_examples/view/overview/main.go)
    * [Hi](https://github.com/kataras/iris/blob/master/_examples/view/template_html_0/main.go)
    * [A simple Layout](https://github.com/kataras/iris/blob/master/_examples/view/template_html_1/main.go)
    * [Layouts: `yield` and `render` tmpl funcs](https://github.com/kataras/iris/blob/master/_examples/view/template_html_2/main.go)
    * [The `urlpath` tmpl func](https://github.com/kataras/iris/blob/master/_examples/view/template_html_3/main.go)
    * [The `url` tmpl func](https://github.com/kataras/iris/blob/master/_examples/view/template_html_4/main.go)
    * [Inject Data Between Handlers](https://github.com/kataras/iris/blob/master/_examples/view/context-view-data/main.go)
    * [Embedding Templates Into App Executable File](https://github.com/kataras/iris/blob/master/_examples/view/embedding-templates-into-app/main.go)
* [Authentication](https://github.com/kataras/iris/tree/master/_examples/#authentication)
    * [Basic Authentication](https://github.com/kataras/iris/blob/master/_examples/authentication/basicauth/main.go)
    * [OAUth2](https://github.com/kataras/iris/blob/master/_examples/authentication/oauth2/main.go)
    * [JWT](https://github.com/kataras/iris/blob/master/_examples/experimental-handlers/jwt/simple/main.go)
* [File Server](https://github.com/kataras/iris/tree/master/_examples/#file-server)
    * [Favicon](https://github.com/kataras/iris/blob/master/_examples/file-server/favicon/main.go)
    * [Basic](https://github.com/kataras/iris/blob/master/_examples/file-server/basic/main.go)
    * [Embedding Files Into App Executable File](https://github.com/kataras/iris/blob/master/_examples/file-server/embedding-files-into-app/main.go)
    * [Send/Force-Download Files](https://github.com/kataras/iris/blob/master/_examples/file-server/send-files/main.go)
* [Single Page Applications](https://github.com/kataras/iris/tree/master/_examples/file-server/single-page-application)
    * [Single Page Application](https://github.com/kataras/iris/blob/master/_examples/file-server/single-page-application/basic/main.go)
    * [Embedded Single Page Application](https://github.com/kataras/iris/blob/master/_examples/file-server/single-page-application/embedded-single-page-application/main.go)
    * [Embedded Single Page Application with other routes](https://github.com/kataras/iris/blob/master/_examples/file-server/single-page-application/embedded-single-page-application-with-other-routes/main.go)
* [How to Read from *http.Request`](https://github.com/kataras/iris/tree/master/_examples/#how-to-read-from-contextrequest-httprequest)
    * [Bind JSON](https://github.com/kataras/iris/blob/master/_examples/http_request/read-json/main.go)
    * [Bind Form](https://github.com/kataras/iris/blob/master/_examples/http_request/read-form/main.go)
    * [Upload/Read Files](https://github.com/kataras/iris/blob/master/_examples/http_request/upload-files/main.go)
* [How to Write to http.ResponseWriter](https://github.com/kataras/iris/tree/master/_examples/#how-to-write-to-contextresponsewriter-httpresponsewriter)
	* [Write `valyala/quicktemplate` templates](https://github.com/kataras/iris/blob/master/_examples/http_responsewriter/quicktemplate/main.go)
    * [Text, Markdown, HTML, JSON, JSONP, XML, Binary](https://github.com/kataras/iris/blob/master/_examples/http_responsewriter/write-rest/main.go)
    * [Stream Writer](https://github.com/kataras/iris/blob/master/_examples/http_responsewriter/stream-writer/main.go)
    * [Transactions](https://github.com/kataras/iris/blob/master/_examples/http_responsewriter/transactions/main.go)
* [Miscellaneous](https://github.com/kataras/iris/blob/master/_examples/#miscellaneous)
    * [Request Logger](https://github.com/kataras/iris/blob/master/_examples/http_request/request-logger/main.go)
	* [Log Requests to a file](https://github.com/kataras/iris/blob/master/_examples/http_request/request-logger/request-logger-file/main.go)
    * [Localization and Internationalization](https://github.com/kataras/iris/blob/master/_examples/miscellaneous/i18n/main.go)
    * [Recovery](https://github.com/kataras/iris/blob/master/_examples/miscellaneous/recover/main.go)
    * [Profiling (pprof)](https://github.com/kataras/iris/blob/master/_examples/miscellaneous/pprof/main.go)
    * [Internal Application File Logger](https://github.com/kataras/iris/blob/master/_examples/miscellaneous/file-logger/main.go)
    * [Testing](https://github.com/kataras/iris/blob/master/_examples/testing/httptest/main_test.go)
    * [Caching](https://github.com/kataras/iris/blob/master/_examples/cache/simple/main.go)
    * [Yaag - API Automated Docs](https://github.com/kataras/iris/blob/master/_examples/apidoc/yaag/main.go)
* [Sessions](https://github.com/kataras/iris/blob/master/_examples/#sessions)
    * [Overview](https://github.com/kataras/iris/blob/master/_examples/sessions/overview/main.go)
    * [Standalone](https://github.com/kataras/iris/blob/master/_examples/sessions/standalone/main.go)
    * [Secure Cookie](https://github.com/kataras/iris/blob/master/_examples/sessions/securecookie/main.go)
    * [Flash Messages](https://github.com/kataras/iris/blob/master/_examples/sessions/flash-messages/main.go)
    * [Database](https://github.com/kataras/iris/blob/master/_examples/sessions/database/main.go)
* [Websockets](https://github.com/kataras/iris/tree/master/_examples/#websockets)
    * [Chat](https://github.com/kataras/iris/blob/master/_examples/websocket/chat/main.go)
    * [Native Messages](https://github.com/kataras/iris/blob/master/_examples/websocket/native-messages/main.go)
    * [Connection List](https://github.com/kataras/iris/blob/master/_examples/websocket/connectionlist/main.go)
    * [TLS Enabled](https://github.com/kataras/iris/blob/master/_examples/websocket/secure/main.go)
    * [Custom Raw Go Client](https://github.com/kataras/iris/blob/master/_examples/websocket/custom-go-client/main.go)
* [Experimental Handlers](https://github.com/kataras/iris/tree/master/_examples/experimental-handlers)
    * [Casbin wrapper](https://github.com/kataras/iris/blob/master/_examples/experimental-handlers/casbin/wrapper/main.go)
    * [Casbin middleware](https://github.com/kataras/iris/blob/master/_examples/experimental-handlers/casbin/middleware/main.go)
    * [Cloudwatch](https://github.com/kataras/iris/blob/master/_examples/experimental-handlers/cloudwatch/simple/main.go)
    * [CORS](https://github.com/kataras/iris/blob/master/_examples/experimental-handlers/cors/simple/main.go)
    * [JWT](https://github.com/kataras/iris/blob/master/_examples/experimental-handlers/jwt/main.go)
    * [Newrelic](https://github.com/kataras/iris/blob/master/_examples/experimental-handlers/newrelic/simple/main.go)
    * [Prometheus](https://github.com/kataras/iris/blob/master/_examples/experimental-handlers/prometheus/simple/main.go)
    * [Secure](https://github.com/kataras/iris/blob/master/_examples/experimental-handlers/secure/simple/main.go)
    * [Tollboothic](https://github.com/kataras/iris/blob/master/_examples/experimental-handlers/tollboothic/limit-handler/main.go)
