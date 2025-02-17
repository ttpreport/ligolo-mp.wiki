## Quick build

You can build the client binary with make:

```sh
$ make client
```

This will build Linux-compatible and Windows-compatible client binaries.

## Manual build

If you want to tweak something, you can run compilation procedure directly:

```sh
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -mod=vendor -trimpath -o ligolo-client_linux ./cmd/client/
```