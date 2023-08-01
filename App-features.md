# App features

App features are settings that slightly modify app behavior.

## Toggle app features

You can enable, disable and toggle different app features with [`LunaticServer`](https://github.com/shelepuginivan/lunatic/wiki/LunaticServer) methods [`app.enable()`](https://github.com/shelepuginivan/lunatic/wiki/LunaticServer#appenablefeature-applicationfeature-lunaticserver), [`app.disable()`](https://github.com/shelepuginivan/lunatic/wiki/LunaticServer#appdisablefeature-applicationfeature-lunaticserver) and [`app.toggle()`](https://github.com/shelepuginivan/lunatic/wiki/LunaticServer#apptogglefeature-applicationfeature-lunaticserver) respectively.

```typescript
import { LunaticServer } from '@shelepuginivan/lunatic';

const app = new LunaticServer();

app.disable('x-powered-by')    // disables X-Powered-By header which is set by default
```

## List of app features:

>If you are using TypeScript, you can import type [`ApplicationFeature`](https://github.com/shelepuginivan/lunatic/Types#applicationfeature):
>```typescript
>import { ApplicationFeature } from '@shelepuginivan/lunatic';
>```

Currently, these features are available:

- `auto-head-handler` - automatically respond to HEAD requests with same headers, but without body and status code `204 No Content`. *Enabled by default*
- `x-powered-by` - set response header `X-Powered-By: Lunatic`. *Enabled by default*
