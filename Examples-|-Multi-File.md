When I first started thinking about Lystore, its API and how would I build it, I was really inspired by TanStack Router v1 approach of type augmentation. Despite everything, I still consider this approach for building your Lystore integration to be a valid one.

But forget about interludes, time to cook! 

<h6 align="right">
src directory
</h6>

```
- user-store/store.ts
- user-store/constants.ts
- user-store/register.ts
- user-store/index.ts
- business-logic.ts
```

Compared to declaring store in the single file, this approach allows you to separate tomatoes from the fruit basket and keep everything clean! 

Next up, we populate constants with allowed events

<h6 align="right">
/user-store/constants.ts
</h6>

```typescript
export const USER_EVENTS = {
    ACCOUNT_CREATED: 'ACCOUNT_CREATED',
    LOGIN: 'login',
    LOGOUT: 'logout',
} as const;

export type UserEvents = typeof USER_EVENTS[keyof typeof USER_EVENTS];
```

With these events, we can roll out our own auth some day. But now, let's focus on creating our Lystore store. (if you wonder why I don't use `keyof typeof USER_EVENTS` for UserEvents type, then wait a little bit!)

Now, let's create a scaffolding for our user store!

<h6 align="right">
/user-store/store.ts
</h6>

```typescript
import { type StrictRegistry, StrictStore } from 'lystore';
import { ALLOWED_EVENTS, UserEvents } from './constants.ts';

export interface UserRegistry extends StrictRegistry<UserEvents> {}

const store = new StrictStore<UserEvents, UserRegistry>(ALLOWED_EVENTS);

export default store;
```

Now, all we have left to do is register our events by creating ambient type declarations! 

<h6 align="right">
/user-store/register.ts
</h6>

```typescript
import { StrictRegistry } from 'lystore';
import { ALLOWED_EVENTS, UserEvents } from './constants.ts';
import './store';

declare module './store' {
    export interface UserRegistry extends StrictRegistry<UserEvents> {
        [ALLOWED_EVENTS.ACCOUNT_CREATED]: {
            userId: string;
            timestamp: number;
        };
        [ALLOWED_EVENTS.LOGIN]: {
            userId: string;
            timestamp: number;
            password: string;
        };
        [ALLOWED_EVENTS.LOGOUT]: {
            userId: string;
            reason: string;
        };
    }
}
```

Finally, let's re-export everything, so that we can keep out import paths neat:

<h6 align="right">
/user-store/index.ts
</h6>

```typescript
export { default as default } from './store';
export { ALLOWED_EVENTS } from './constants.ts';
```

... And that's it! Now, you have configured a strict store, which will allow you to trigger events with full type-safety! Strict Store accepts either array of keys or enum-like object. When provided with enum-like object, it will take **values and not the keys**. This is a intended choice and as you will see, in reality you will use the values and not the keys. And by registering event in separate file, this should not cause circular imports as this file is not being imported by anything.

With preparations out of our way, let's write some code!

<h6 align="right">
/business-logic.ts
</h6>

```typescript
import userStore, { ALLOWED_EVENTS } from './user-store';

userStore.on(ALLOWED_EVENTS.LOGIN, ({ userId, timestamp, ...rest }) => {
    console.log('Account created:', userId, timestamp, rest);
});

userStore
    .notify(ALLOWED_EVENTS.LOGIN, {
        userId: '123',
        timestamp: Date.now(),
        password: '123',
    })
    .then(() => console.log('Notification sent!'));
```

And you will see this in console (well, except for date!):
```bash
> User logged in:: 123 1745245676377 { password: '123' }
> Notification sent!
```

You can verify that your new store does not accept keys by providing it with an unknown one:

<h6 align="right">
/business-logic.ts
</h6>

```typescript
// ... the same code from previous example

store
    .notify('some-unknown-event', { // TS2345: Argument of type 'some-unknown-event' is not assignable to parameter of type keyof UserRegistry
        userId: '123', 
        timestamp: Date.now(),
    })
    .then(() => {
        console.log('This should not appear in console!');
    });
```

And even if this code runs, `StrictStore` will catch that key and throw this runtime error:

```bash
> StrictStoreKeyCheckFailError: [STRICT STORE] "notify" encountered unknown event: some-unknown-event
> // paths to error
> at Module._compile (node:internal/modules/cjs/loader:1546:14) {
>    event: 'some-unknown-event',
>    method: 'notify',
>    variant: 'StrictStoreKeyCheckFailError'
> }
```