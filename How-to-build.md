## Build frontend

```
cd view
npm install
npm run dev
```


## Run on development mode

```
go mod tidy
go run -tags dev . server
```

## Run on hot reload

```
go mod tidy
go get -u https://github.com/cosmtrek/air
air -c .air.toml
```