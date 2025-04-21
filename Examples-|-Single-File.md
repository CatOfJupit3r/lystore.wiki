This is a default and a straight forward way of creating Listener Stores.

<h6 align="right">
src directory
</h6>

```
- user-store.ts
- enums.ts
- business-logic.ts
```

We will keep our store in `user-store.ts` and I would recommend you do it like this too! 
For now, let's create our events!

<h6 align="right">
enums.ts
</h6>

```typescript
export const USER_EVENTS = {
    ACCOUNT_CREATED: 'ACCOUNT_CREATED',
    LOGIN: 'login',
    LOGOUT: 'logout',
} as const;

export type UserEvents = typeof USER_EVENTS[keyof typeof USER_EVENTS];
```

With these events, we can roll out our own auth some day. But now, let's focus on creating our lystore store. (if you wonder why I don't use `keyof typeof USER_EVENTS` for UserEvents type, then wait a little bit!)

<h6 align="right">
user-store.ts
</h6>

```typescript
import { StrictRegistry, StrictStore } from 'lystore';
import { USER_EVENTS, UserEvents } from './enums';

export interface UserRegistry extends StrictRegistry {
    [USER_EVENTS.ACCOUNT_CREATED]: {
        userId: string;
        timestamp: number;
    };
    [USER_EVENTS.LOGIN]: {
        userId: string;
        timestamp: number;
        password: string;
    };
    [USER_EVENTS.LOGOUT]: {
        userId: string;
        reason: string;
    };
}

const store = new StrictStore<UserRegistry, UserEvents>(USER_EVENTS);

export default store;
```

... And that's it! Now, you have configured a strict store, which will allow you to trigger events with full type-safety! Strict Store accepts either array of keys or enum-like object. When provided with enum-like object, it will take **values and not the keys**. This is a intended choice and as you will see, in reality you will use the values and not the keys.

But now, let's cook!

<h6 align="right">
business-logic.ts
</h6>

```typescript
import store from './user-store';
import { USER_EVENTS } from './enums';

store.on(USER_EVENTS.LOGIN, ({ userId, timestamp, ...rest }) => {
    console.log('User logged in::', userId, timestamp, rest);
});

store
    .notify(USER_EVENTS.LOGIN, {
        userId: '123',
        timestamp: Date.now(),
        password: '123',
    })
    .then(() => {
        console.log('User logged in: Finished notify');
    });
```

And you will see this in console (well, except for date!):
```bash
> User logged in:: 123 1745242403515 { password: '123' }
> User logged in: Finished notify
```

You can verify that your new store does not accept keys by providing it with an unknown one:

<h6 align="right">
business-logic.ts
</h6>

```typescript
// ... the same code from previous example

store
    .notify('some_strange_event', { // TS2345: Argument of type 'some_strange_event' is not assignable to parameter of type keyof UserRegistry
        userId: '123', 
        timestamp: Date.now(),
    })
    .then(() => {
        console.log('This should not appear in console!');
    });
```

And even if this code runs, `StrictStore` will catch that key and throw this runtime error:

```bash
> StrictStoreKeyCheckFailError: [STRICT STORE] "notify" encountered unknown event: some_strange_event
> // paths to error
> at Module._compile (node:internal/modules/cjs/loader:1546:14) {
>    event: 'some_strange_event',
>    method: 'notify',
>    variant: 'StrictStoreKeyCheckFailError'
> }
```