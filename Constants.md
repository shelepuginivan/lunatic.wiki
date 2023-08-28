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