# HTTP/1.1 Server and Forward Caching Proxy

An HTTP/1.1 server built from scratch in Java using raw sockets, with no frameworks. Built as a team project for Computer Networks (CS-30003).

## Core server features

- Buffering over the TCP byte stream, so requests split across reads are reassembled
- State-machine parsing of the request line, headers and body
- `GET` and `HEAD` static file serving with MIME type detection
- Protection against directory traversal
- Status codes: 200, 304, 400, 404, 405, 414, 431, 500, 505
- Persistent (keep-alive) connections
- Chunked transfer encoding

## Other components

| Component | Owner |
|---|---|
| Core server | Prakash |
| Thread pool concurrency model and benchmarks | Member 2 |
| NIO event loop and benchmarks | Member 3 |
| Forward proxy, LRU cache, conditional GET and benchmarks | Member 4 |

## Getting started

Requires a JDK. No build tool is needed.

```bash
javac -d out src/httpserver/*.java
java -cp out httpserver.Server
```

Then, in another terminal:

```bash
curl -i http://localhost:8081/
```

Files are served from the `www/` directory.

## Project structure

```
src/httpserver/   Java source
www/              Document root
```
