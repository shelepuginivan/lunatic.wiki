# Response

Server response that is passed as the second argument to the middleware (`res`).

## Methods

### `res.clearCookie(name: string, options?: CookieOptions): Response`

Clears cookie. Some cookie attributes, specified with second argument `options`, such as `Path` and `Domain`, should be same as when cookie was set.

### `res.earlyHints(hints: Record<string, string | string[]>): Promise<void>`

Sends [`103 Early Hints`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/103) information response.

### `res.end(): Promise<void>`

Sends all response headers and body.

After this method, the response cannot send any other header or body, and considered completed. As with any other method that sends a response, calling another such method after the response has already been sent will result in an error.

### `res.json(body: object): Promise<void>`

Sends response headers and body of `application/json` content type.

After this method, the response cannot send any other header or body, and considered completed. As with any other method that sends a response, calling another such method after the response has already been sent will result in an error.

### `res.redirect(location: string): Promise<void>`

Redirects request to another URL by setting `Location` header.

After this method, the response cannot send any other header or body, and considered completed. As with any other method that sends a response, calling another such method after the response has already been sent will result in an error.

### `res.removeHeader(name: string): Response`

Removes response header.

### `res.removeHeaders(headers: string[]): Response`

Removes multiple headers by calling [`res.removeHeader()`](https://github.com/shelepuginivan/lunatic/wiki/Response#resremoveheadername-string-response) for every specified header.

### `res.render(source: string, options?: Record<string, unknown>): Promise<void>`

Renders an HTML template with [RenderFunction](https://github.com/shelepuginivan/lunatic/wiki/Types#renderfunction), which is specified by `LunaticServer.renderer()` method.

After this method, the response cannot send any other header or body, and considered completed. As with any other method that sends a response, calling another such method after the response has already been sent will result in an error.

>See [Template engines](https://github.com/shelepuginivan/lunatic/wiki/Template-engines#apprenderer).

### `res.renderFile(path: string, options?: Record<string, unknown>): Promise<void>`

Renders an HTML template file [RenderFunction](https://github.com/shelepuginivan/lunatic/wiki/Types#renderfunction), which is specified by `LunaticServer.renderer()` method.

>See [Template engines](https://github.com/shelepuginivan/lunatic/wiki/Template-engines#apprenderer).

### `res.send(content?: string | Buffer, mimetype?: string): Promise<void>`

Sends body `content` of specified content type `mimetype`. If `content` is undefined, sends status `204 No Content`. If `mimetype` is not specified, server will set default `Content-Type` value `application/octet-stream`.

After this method, the response cannot send any other header or body, and considered completed. As with any other method that sends a response, calling another such method after the response has already been sent will result in an error.

### `res.sendFile(path: string): Promise<void>`

Sends file as response body. `Content-Type` header is determined by file extension, if extension is unknown, server will set default `Content-Type` value `application/octet-stream`.

After this method, the response cannot send any other header or body, and considered completed. As with any other method that sends a response, calling another such method after the response has already been sent will result in an error.

### `res.setCookie(name: string, value: number | string, options?: CookieOptions): Response`

Sets a cookie by setting [`Set-Cookie`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie) response header. Second argument `options` of type [`CookieOptions`](https://github.com/shelepuginivan/lunatic/wiki/Types#cookieoptions) specifies `Set-Cookie` header [attributes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie#attributes).

### `res.setHeader(name: string, value: number | string | string[]): Response`

Sets response header.

### `res.setHeaders(headers: Record<string, number | string | string[]>): Response`

Sets multiple response headers by calling [`res.setHeader()`](https://github.com/shelepuginivan/lunatic/wiki/Response#ressetheadername-string-value-number--string--string-response) for every specified header.

### `res.status(status: number): Response`

Sets response status.

### `res.text(body: string): Promise<void>`

Sends response body of `text/plain` content type.

After this method, the response cannot send any other header or body, and considered completed. As with any other method that sends a response, calling another such method after the response has already been sent will result in an error.

### `res.withoutBody(): Response`

This method signals response to not send response body and respond with status `204 No Content`. Can be used to handle `HEAD` requests: it allows to set same headers as if the method were not called, but omit the response body.

## Properties

### `res.serverResponse`

Type: [`http.ServerResponse`](https://nodejs.org/api/http.html#class-httpserverresponse)

Underlying [http.ServerResponse](https://nodejs.org/api/http.html#class-httpserverresponse) object. Can be used to access lower-level API of http Node.js module.
