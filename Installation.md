Iris is a cross-platform software.

The only requirement is the [Go Programming Language](https://golang.org/dl/), version 1.15 and above.

```bash
$ go env -w GO111MODULE=on
```

## Install

```bash
$ go get github.com/kataras/iris/v12@v12.1.8 # use @master to get the latest one.
```

Or edit your project's `go.mod` file.

```bash
module your_project_name

go 1.15

require (
    github.com/kataras/iris/v12 v12.1.8
)
```

> `$ go build`

## Troubleshooting

If you get a network error during installation please make sure you set a valid [GOPROXY environment variable](https://github.com/golang/go/wiki/Modules#are-there-always-on-module-repositories-and-enterprise-proxies).

```sh
go env -w GOPROXY=https://goproxy.cn,https://gocenter.io,https://goproxy.io,direct
```

Perform a clean of your go modules cache if none of the above worked:

```sh
go clean --modcache
```
