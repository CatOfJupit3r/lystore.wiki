I haven't built new project in a while and stumbled upon an interesting design pattern. However, after seeing a couple of implementations of them (in TypeScript), I saw a lot of potential for a library and decided "Why not?"

Lystore was built with a simple purpose of writing `new ListenerStore<MyEvents>();` and receiving fully type-safe listener store with event names mapped to payload.

