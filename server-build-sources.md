## Quick build

You can build both server and client binary with make:

```sh
$ make all
```

## Manual build

If you want to tweak some flags or versions used, you can follow the makefile steps below.

### Packaging golang environment

```sh
export GO_VER = 1.23.5
export BLOAT_FILES = AUTHORS CONTRIBUTORS PATENTS VERSION favicon.ico robots.txt SECURITY.md CONTRIBUTING.md LICENSE README.md ./doc ./test ./api ./misc
export GARBLE_VER = 1.23.5

cd artifacts && curl -L --output go$(GO_VER).linux-amd64.tar.gz https://dl.google.com/go/go$(GO_VER).linux-amd64.tar.gz
cd artifacts && tar xvf go$(GO_VER).linux-amd64.tar.gz
cd artifacts/go && rm -rf $(BLOAT_FILES)
rm -f artifacts/go/pkg/tool/linux_amd64/doc
rm -f artifacts/go/pkg/tool/linux_amd64/tour
rm -f artifacts/go/pkg/tool/linux_amd64/test2json
# Build garble
cd artifacts/go/bin && curl -L --output garble https://github.com/ttpreport/garble/releases/download/v$(GARBLE_VER)/garble_linux_amd64 && chmod +x garble
# Bundle
cd artifacts && zip -r go.zip ./go
# Clean up
cd artifacts && rm -rf go go$(GO_VER).linux-amd64.tar.gz
```

### Packaging agent template

```sh
cd artifacts/agent && go mod tidy
cd artifacts/agent && go mod vendor
cd artifacts/agent && zip -r ../agent.zip .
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