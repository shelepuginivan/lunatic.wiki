# Router

Class that specifies used middlewares.

## Methods

>See: [`RequestHandler`](https://github.com/shelepuginivan/lunatic/wiki/Types#requesthandler)

### `router.use(arg1: string | RequestHandler | Router, arg2?: RequestHandler | Router): Router`

#### Overloads

`router.use(handler: RequestHandler | Router): Router`

`router.use(path: string, handler: RequestHandler | Router): Router`

- `path`: `string` - request path
- `handler`: `RequestHandler | Router` - request handler function or a router

Adds middleware that matches any request method.

### `router.get(arg1: string | RequestHandler | Router, arg2?: RequestHandler | Router): Router`

#### Overloads

`router.get(handler: RequestHandler | Router): Router`

`router.get(path: string, handler: RequestHandler | Router): Router`

- `path`: `string` - request path
- `handler`: `RequestHandler | Router` - request handler function or a router

Adds middleware that matches GET request method.

### `router.post(arg1: string | RequestHandler | Router, arg2?: RequestHandler | Router): Router`

#### Overloads

`router.post(handler: RequestHandler | Router): Router`

`router.post(path: string, handler: RequestHandler | Router): Router`

- `path`: `string` - request path
- `handler`: `RequestHandler | Router` - request handler function or a router

Adds middleware that matches POST request method.

### `router.put(arg1: string | RequestHandler | Router, arg2?: RequestHandler | Router): Router`

#### Overloads

`router.put(handler: RequestHandler | Router): Router`

`router.put(path: string, handler: RequestHandler | Router): Router`

- `path`: `string` - request path
- `handler`: `RequestHandler | Router` - request handler function or a router

Adds middleware that matches PUT method.

### `router.delete(arg1: string | RequestHandler | Router, arg2?: RequestHandler | Router): Router`

#### Overloads

`router.delete(handler: RequestHandler | Router): Router`

`router.delete(path: string, handler: RequestHandler | Router): Router`

- `path`: `string` - request path
- `handler`: `RequestHandler | Router` - request handler function or a router

Adds middleware that matches DELETE method.

### `router.connect(arg1: string | RequestHandler | Router, arg2?: RequestHandler | Router): Router`

#### Overloads

`router.connect(handler: RequestHandler | Router): Router`

`router.connect(path: string, handler: RequestHandler | Router): Router`

- `path`: `string` - request path
- `handler`: `RequestHandler | Router` - request handler function or a router

Adds middleware that matches CONNECT method. Note that this method can have more complex implementation than other `Router` methods. For more details, see [`CONNECT`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods/CONNECT) HTTP method.

### `router.options(arg1: string | RequestHandler | Router, arg2?: RequestHandler | Router): Router`

#### Overloads

`router.options(handler: RequestHandler | Router): Router`

`router.options(path: string, handler: RequestHandler | Router): Router`

- `path`: `string` - request path
- `handler`: `RequestHandler | Router` - request handler function or a router

Adds middleware that matches OPTIONS method.

### `router.trace(arg1: string | RequestHandler | Router, arg2?: RequestHandler | Router): Router`

#### Overloads

`router.trace(handler: RequestHandler | Router): Router`

`router.trace(path: string, handler: RequestHandler | Router): Router`

- `path`: `string` - request path
- `handler`: `RequestHandler | Router` - request handler function or a router

Adds middleware that matches TRACE method.

### `router.patch(arg1: string | RequestHandler | Router, arg2?: RequestHandler | Router): Router`

#### Overloads

`router.patch(handler: RequestHandler | Router): Router`

`router.patch(path: string, handler: RequestHandler | Router): Router`

- `path`: `string` - request path
- `handler`: `RequestHandler | Router` - request handler function or a router

Adds middleware that matches PATCH method.
