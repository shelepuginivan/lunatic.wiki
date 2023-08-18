# Basic routing

In general, routing in Lunatic is as follows:

```typescript
app.METHOD(PATH?, HANDLER)
```

Where:

- METHOD - HTTP method of request (`GET`, `PUT` ...)
- PATH (optional) - request path (`/`, `/api` ...)
- HANDLER - either Router or RequestHandler

## Request handler

Request handler (of type `RequestHandler`) is a function that accepts 3 arguments:

- `req`: [`Request`](https://github.com/shelepuginivan/lunatic/wiki/Request) - incoming HTTP request
- `res`: [`Response`](https://github.com/shelepuginivan/lunatic/wiki/Response) - server HTTP response
- `next`: [`NextHandler`](https://github.com/shelepuginivan/lunatic/wiki/Types#nexthandler) - next RequestHandler, which can be called in the current one

## Examples

Here are simple routing examples. You can add them in your [Hello World app](https://github.com/shelepuginivan/lunatic/wiki/Hello-World!):

### POST

```typescript
app.post('/', (_req, res) => {
    res.status(200).json({ message: 'POST request' });
});
```

### PUT

```typescript
app.put('/', (_req, res) => {
    res.status(200).json({ message: 'PUT request' });
});
```

### DELETE

```typescript
app.delete('/', (_req, res) => {
    res.status(200).json({ message: 'DELETE request' });
});
```

>For more details about routing, see [Routing](https://github.com/shelepuginivan/lunatic/wiki/Routing).