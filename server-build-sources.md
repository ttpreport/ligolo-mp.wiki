## Quick build

You can build both server and client binary with make:

```sh
$ make all
```

## Manual build

If you want to tweak some flags or versions used, you can follow the makefile steps below.

### Packaging golang environment

```sh
export GO_VER = 1.22.2
export BLOAT_FILES = AUTHORS CONTRIBUTORS PATENTS VERSION favicon.ico robots.txt SECURITY.md CONTRIBUTING.md LICENSE README.md ./doc ./test ./api ./misc
export GARBLE_VER = 1.22.2

cd assets/artifacts && curl -L --output go$(GO_VER).linux-amd64.tar.gz https://dl.google.com/go/go$(GO_VER).linux-amd64.tar.gz
cd assets/artifacts && tar xvf go$(GO_VER).linux-amd64.tar.gz
cd assets/artifacts/go && rm -rf $(BLOAT_FILES)
rm -f assets/artifacts/go/pkg/tool/linux_amd64/doc
rm -f assets/artifacts/go/pkg/tool/linux_amd64/tour
rm -f assets/artifacts/go/pkg/tool/linux_amd64/test2json
# Build garble
cd assets/artifacts/go/bin && curl -L --output garble https://github.com/moloch--/garble/releases/download/v$(GARBLE_VER)/garble_linux && chmod +x garble
# Bundle
cd assets/artifacts && zip -r go.zip ./go
# Clean up
cd assets/artifacts && rm -rf go go$(GO_VER).linux-amd64.tar.gz
```

### Packaging agent template

```sh
cd assets/agent && go mod tidy
cd assets/agent && go mod vendor
cd assets/agent && zip -r ../artifacts/agent.zip .
```

### Build server

```sh
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -mod=vendor -trimpath -o ligolo-server ./cmd/server/
```

### Build client

```sh
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -mod=vendor -trimpath -o ligolo-client_linux ./cmd/client/
```

## Next steps

Since you have the binaries now, to complete the installation, you might want to follow [manual server installation guide](https://github.com/ttpreport/ligolo-mp/wiki/server-manual-install) next.