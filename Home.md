```console
docker run --name build-dnsproxy -it -v `pwd -P`:/app --workdir /app golang:1.25.1

git config --global --add safe.directory /app

make build
make go-check

apt install dnsutils

./dnsproxy -u 192.168.0.1 # router

dig -t https defo.ie @127.0.0.1

GOOS=windows make build
```