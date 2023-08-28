# Constants

Framework constants

### `Status`

HTTP status enum. Can be used in place of "magic numbers" indicating response status:

```typescript
res.status(Status.Ok).end()
```

is the equivalent of:

```typescript
res.status(200).end()
```

To learn more about response status codes, see [MDN documentation about HTTP status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)