Create a build:

```
docker run -ti --net=host -v /home/mickael/Documents/projects/go/:/go/ --name debian golang:1.12-stretch bash
apt update
apt-get update > /dev/null && apt-get install -y libglib2.0-dev curl make > /dev/null
```

Build the backend:
```
make build_init
find server/plugin/plg_* -type f -name '*.a' -exec mv {} /usr/local/lib/ \;
go get -t ./server/...
make build_backend
```