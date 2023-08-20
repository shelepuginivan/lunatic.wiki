# Types

Lunatic framework types and interfaces that can be imported.

## Interfaces

### `CorsOptions`

[CORS](https://github.com/shelepuginivan/lunatic/wiki/Middlewares#cors) middleware options.

```typescript
export interface CorsOptions {
    allowedHeaders?: string | string[]
    corsErrorStatus?: number
    credentials?: boolean
    exposedHeaders?: string | string[]
    maxAge?: number
    methods?: HttpMethod | HttpMethod[]
    origin?: | boolean | string | string[] | RegExp | RegExp[] | ((origin: string) => boolean)
    preflightSuccessStatus?: number
}
```

### `ServeStaticOptions`

[`serveStatic`](https://github.com/shelepuginivan/lunatic/wiki/Middlewares#servestatic) middleware options.

```typescript
export interface ServeStaticOptions {
    dotfiles?: 'allow' | 'forbid' | 'ignore'
    etag?: boolean
    index?: string | false
    lastModified?: boolean
}
```

### `UploadedFile`

File uploaded via form.

```typescript
export interface UploadedFile {
    data: Buffer
    filename: string
    mimetype: string
}
```

>See [formParser](https://github.com/shelepuginivan/lunatic/wiki/Middlewares#formparser)

## Types

### `ApplicationFeature`

Application features that can be enabled, disabled and toggled.

```typescript
export type ApplicationFeature =
    | '500-on-error'
    | 'auto-head-handler'
    | 'x-powered-by'    
```

>See [App features](https://github.com/shelepuginivan/lunatic/wiki/App-features)

### `CookieOptions`

Object representation of [`Set-Cookie`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie#attributes) header attributes.

>See [`Request.setCookie`](https://github.com/shelepuginivan/lunatic/wiki/Response#ressetcookiename-string-value-number--string-options-cookieoptions-response).

```typescript
export type CookieOptions = {
    domain?: string
    expires?: string | number
    httpOnly?: boolean
    maxAge?: number
    path?: string
} & ({
    sameSite?: 'None'
    secure: true
} | {
    sameSite?: 'Lax' | 'Strict'
    secure?: boolean
});
```

### `HttpMethod`

HTTP request method.

```typescript
export type HttpMethod =
    | 'GET'
    | 'HEAD'
    | 'POST'
    | 'PUT'
    | 'DELETE'
    | 'CONNECT'
    | 'OPTIONS'
    | 'TRACE'
    | 'PATCH'
    | '*'
```

>See [Routing](https://github.com/shelepuginivan/lunatic/wiki/Routing)

### `NextHandler`

Next middleware. To call next middleware, call `next()` - function of this type, which is 3rd parameter of [`RequestHandler`](https://github.com/shelepuginivan/lunatic/wiki/Types#requesthandler).

```typescript
export type NextHandler = () => void;
```

>See [Routing](https://github.com/shelepuginivan/lunatic/wiki/Routing)

### `RenderFunction`

Render function, used to render HTML templates.

```typescript
export type RenderFunction = (source: string, options?: Record<string, any>) => string
```

>See: [Template engines](https://github.com/shelepuginivan/lunatic/wiki/Template-engines)

### `RequestHandler`

Request handler function.

```typescript
export type RequestHandler = (req: Request, res: Response, next: NextHandler) => unknown
```

>See:
>[Request](https://github.com/shelepuginivan/lunatic/wiki/Request),
>[NextHandler](https://github.com/shelepuginivan/lunatic/wiki/Types#nexthandler)

