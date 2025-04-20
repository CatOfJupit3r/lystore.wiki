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

export type UserEvents = keyof typeof USER_EVENTS;
```

With these events, we can roll out our own auth some day. But now, let's focus on creating our lystore store.

<h6 align="right">
user-store.ts
</h6>

```
import { EventRegistry, StrictStore } from 'lystore';
import { USER_EVENTS, UserEvents } from './enums';

export interface UserRegistry extends EventRegistry<UserEvents> {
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

const store = new StrictStore<UserRegistry, UserEvents>(Object.keys(USER_EVENTS) as UserEvents[]);

export default store;

```
