# LunaticServer

- Extends [`Router`](https://github.com/shelepuginivan/lunatic/wiki/Router).

## Methods

### `constructor(httpServer?: http.Server)`

- `httpServer`: [`http.Server`](https://nodejs.org/api/http.html#class-httpserver) - underlying HTTP server

Creates new `LunaticServer` instance. You can specify underlying [`http.Server`](https://nodejs.org/api/http.html#class-httpserver), for example, to use https protocol or for integration with other frameworks, such as [Socket.io](https://socket.io/):

```typescript
import { LunaticServer } from '@shelepuginivan/lunatic';
import { createServer } from 'http';
import { Server } from 'socket.io';

const app = new LunaticServer();
const httpServer = createServer(app.callback);
const io = new Server(httpServer);
```

### `app.callback(req: http.IncomingMessage, res: http.ServerResponse): void`

- `req`: [`http.IncomingMessage`](https://nodejs.org/api/http.html#class-httpincomingmessage) - incoming request
- `res`: [`http.ServerResponse`](https://nodejs.org/api/http.html#class-httpserverresponse) - server response

Callback function that handles requests. This method can be passed in different methods and constructors, e.g. in [`http.Server`](https://nodejs.org/api/http.html#class-httpserver) constructor:

```typescript
import { LunaticServer } from '@shelepuginivan/lunatic';
import { Server } from 'http';

const app = new LunaticServer();
const httpServer = new Server(app.callback);
```

### `app.disable(feature: ApplicationFeature): LunaticServer`

- `feature`: [`ApplicationFeature`](https://github.com/shelepuginivan/lunatic/wiki/Types#applicationfeature) - feature to be disabled

Disables specified [app feature](https://github.com/shelepuginivan/lunatic/wiki/App-features).

### `app.enable(feature: ApplicationFeature): LunaticServer`

- `feature`: [`ApplicationFeature`](https://github.com/shelepuginivan/lunatic/wiki/Types#applicationfeature) - feature to be enabled

Enables specified [app feature](https://github.com/shelepuginivan/lunatic/wiki/App-features).

### `app.listen(port: number): http.Server`

- `port`: `number` - port that the server will listen on

Starts underlying [`http.Server`](https://nodejs.org/api/http.html#class-httpserver) on specified port. Essentially, this:

```typescript
app.listen(8000);
```

is a syntax-sugar for the following:

```typescript
import { LunaticServer } from '@shelepuginivan/lunatic';
import { createServer } from 'http';

const app = new LunaticServer();

const httpServer = createServer();
httpServer.on('request', app.callback);
httpServer.listen(8000);
```

This allows to start different servers on different port, for example:

```typescript
import { createServer as createHttpServer } from 'http';
import { createServer as createHttpsServer } from 'https';

const app = new LunaticServer();
const httpServer = createHttpServer(app.callback);
const httpsServer = createHttpsServer(app.callback);

httpServer.listen(80);
httpsServer.listen(443);
```

### `app.renderer(renderFunction: RenderFunction): LunaticServer`

- `renderFunction`: [`RenderFunction`](https://github.com/shelepuginivan/lunatic/wiki/Types#renderfunction) - function that is used to render HTML templates

Specifies [`RenderFunction`](https://github.com/shelepuginivan/lunatic/wiki/Types#renderfunction) that will be used in [`Response.render()`](https://github.com/shelepuginivan/lunatic/wiki/Response#resrendersource-string-options-recordstring-unknown-promisevoid) and [`Response.renderFile()`](https://github.com/shelepuginivan/lunatic/wiki/Response#resrenderfilepath-string-options-recordstring-unknown-promisevoid) for rendering HTML templates.

### `app.toggle(feature: ApplicationFeature): LunaticServer`

- `feature`: [`ApplicationFeature`](https://github.com/shelepuginivan/lunatic/wiki/Types#applicationfeature) - feature to be toggled

Toggles specified [app feature](https://github.com/shelepuginivan/lunatic/wiki/App-features).
