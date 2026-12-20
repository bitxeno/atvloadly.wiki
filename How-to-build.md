## Requirements

- **Go 1.27.x** (the CI builds and releases use the `1.27.x` toolchain; the desktop module's `go.mod` targets `1.27.1`)
- Node.js 24 and npm (for the frontend)
- `plumesign` on the PATH for local runs (the Docker image and the packaged desktop app ship their own copy)

Check your toolchain with:

```
go version
```

## Build frontend

```
cd web/static
npm install
npm run dev
```

For a production build, run `npm run build` instead of `npm run dev`; the Go build embeds the frontend from `web/static/dist`, so build it before compiling the server.

## Run on development mode

```
go mod tidy
go mod vendor
go run -tags dev . server
```

## Run on hot reload with Go 1.27.x

```
go mod tidy
go mod vendor
go install github.com/air-verse/air@latest
air -c .air.toml
```

## Build the server binary

All dependencies are pure Go, so cross-building needs no cgo:

```
CGO_ENABLED=0 go build -o atvloadly main.go
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o build/atvloadly-linux-amd64 main.go
CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -o build/atvloadly-linux-arm64 main.go
```
