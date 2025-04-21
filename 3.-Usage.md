## ListenerStore

Base class for creating Listener stores. This store is a very simple implementation with not much of checking. `ListenerStore` does not check if event exists (or should exist) on runtime nor does it log it. 

Listener Store accepts [`EventRegistry`](#EventRegistry) and uses it to determine event to payload relations. If properly defined, `.on` and `.notify` methods will have their second parameter (`listener(data)` and `payload`) type hinted auto-magically.

- `.on(event, listener): void` - subscribes function to a certain event. 
- `.notify(event, payload): Promise<void>` - triggers all listeners for event.
- `.off(event, listener): void` - turns off listener for certain event.
- `.clearListeners(event): void` - clears all listeners from event.
- `.clearAllListeners(): void` - clears ALL listeners from store.

### !WARNING!

`ListenerStore` is recursion-prone and was not built to handle recursive calls. 

***

## EventRegistry

Base type for creating event registries. When creating your own registries, please extends it like this:

```typescript
interface MyCustomRegistry extends EventRegistry {
    MY_COOL_EVENT: { wow: number };
}

const store = ListenerStore<EventRegistry>(); // works just fine!
```

For better examples, please see examples page.

***

## StrictStore

Stricter implementation of [`ListenerStore`](#ListenerStore). This class accepts array of readonly strings (which you **should** have, as a rule of thumb, at least in form of `const ENUM = {} as const;`) and a [rule set](#StrictStoreRuleSet).

`StrictStore` will automatically validates keys of `.on` and `.notify` calls, making sure you keep all of your events in check!

You can customize the behaviour of StrictStore using rule set, allowing you to fully customize the behaviour to your liking!

- `.onKeyErrorValidationError(event, method: 'on | 'notify'): boolean` - if your event fails to validate, this method will be called to determine what will happen next. Ideal, if you want to extend the `StrictStore` and customize handler in more elegant way. Return false if you want event to be skipped.
- `.checkEvent(event, method: 'on' | 'notify'): boolean` - called on `.on()` and `.notify()`. Return false to skip event triggering.

### Important remark about rules

Rules, that you provide to `StrictStore` are used as **extensions**. So, if you want to enable logging and keep error throwing, you can simply provide `([], { logging: true })` and `StrictStore` will have both logging and error throwing enabled.


***

## StrictStoreRuleSet

Rules to customize behaviour of [`StrictStore`](#StrictStore). Each rule is customized by method (`attachment` and `notification`) and validation type (for now, only `key` validation is supported).
- `throws` - used to determine if error is thrown on failed validation. if provided with function, will throw result of it instead.
- `logger` - used to disable/enable logging of errors. If provided with function, will call it instead.

### DEFAULT_VALIDATION_RULES

Default set of rules used by `StrictStore`.

***

## StrictStoreKeyCheckFailError

Unique error, which is thrown by [`StrictStore`](#StrictStore) when listener event failed validation and [rule set](#StrictStoreRuleSet) has error throwing enabled.