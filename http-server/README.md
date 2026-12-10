# web/http-server

Simple HTTP server with routing for Clay.

## Usage

```clay
import("web/http-server")

server = HttpServer new(8080)

server get("/", { |req|
    server html(200, "<h1>Hello Clay!</h1>")
})

server get("/api/greet", { |req|
    server json(200, "{\"message\": \"hello\"}")
})

server post("/api/data", { |req|
    server text(201, "Received: " + req body)
})

// :name segments are captured into req params
server get("/users/:id", { |req|
    server text(200, "user " + req params get("id"))
})

server start
```

Routes are matched by [web/router](../router/) in the order they were added:
literal segments must be equal, `:name` segments capture their text. The first
route that fits handles the request. A request no route fits, or one whose
handler returns `nil`, gets a 404.

## API

### HttpServer

| Method | Description |
|--------|-------------|
| `new(port)` | Create server on given port |
| `get(path, handler)` | Register GET route |
| `post(path, handler)` | Register POST route |
| `put(path, handler)` | Register PUT route |
| `delete(path, handler)` | Register DELETE route |
| `route(method, path, handler)` | Register a route for any HTTP method |
| `logging(on)` | Print each request's method and path |
| `handle(req)` | The response for one request (what `start` calls for each request; useful in tests) |
| `start()` | Start listening (blocking) |

### Response Helpers

| Method | Description |
|--------|-------------|
| `text(status, body)` | Plain text response |
| `html(status, body)` | HTML response |
| `json(status, body)` | JSON response |
| `redirect(url)` | 302 redirect response |
| `formData(req)` | Parse URL-encoded POST body into Dict |

### Request Object

The handler receives a request object with:

| Method | Description |
|--------|-------------|
| `method()` | HTTP method (GET, POST, etc.) |
| `path()` | Request path |
| `query()` | Query string (after `?`) |
| `body()` | Request body |
| `params()` | Dict of the route's `:name` values |

### Low-level API

The server brick builds on the built-in `Http` prototype:

```clay
// Direct usage without routing
Http serve(8080, { |req|
    Http response(200, "Hello!")
})
```
