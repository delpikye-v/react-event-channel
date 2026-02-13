# 📡 react-event-channel-z

[![NPM](https://img.shields.io/npm/v/react-event-channel-z.svg)](https://www.npmjs.com/package/react-event-channel-z)\
![Downloads](https://img.shields.io/npm/dt/react-event-channel-z.svg)

[LIVE EXAMPLE](https://codesandbox.io/p/sandbox/6w6wtk)

---

**react-event-channel-z** is a lightweight, fully typed, React-aware event channel built on top of `eventbus-z`.

> Build scalable UI communication without prop drilling or global state
> overkill.

---

## 📖 Why react-event-channel-z?

- ✅ Fully typed EventMap
- ⚛️ Optional startTransition support (React 18+)
- 🛡 Safe subscriptions with useChannel
- 🧼 No any, no unsafe casts
- 📦 Lightweight and focused
- 🔗 Built on top of eventbus-z

---

## 📦 Installation

``` bash
npm install react-event-channel-z
```

---

## 🚀 Quick Start

### 1️⃣ Define your EventMap

``` ts
type AppEvents = {
  toast: [message: string, type?: "success" | "error"];
  modal: [open: boolean];
};
```

---

### 2️⃣ Create a Channel

``` ts
import { createChannel } from "react-event-channel-z";

export const appChannel = createChannel<AppEvents>();
```

---

### 3️⃣ Emit Events

``` ts
appChannel.emit("toast", "Saved successfully", "success");

appChannel.emit("modal", true, {
  transition: true // uses React.startTransition if available
});
```

---

### 4️⃣ Listen inside React Components

``` ts
import { useChannel } from "react-event-channel-z";

useChannel(appChannel, "toast", (message, type) => {
  console.log(message, type);
});
```

---

## ⚡ React 18 Transition Support

If `transition: true` is passed in `emit` options, the event will be
wrapped with:

``` ts
React.startTransition(() => { ... });
```

Fallback is automatically applied for React \<18.

---

## 🧠 Type Safety

-   Full inference from `EventMap`
-   Strongly typed `emit`
-   Strongly typed `useChannel`
-   No unsafe casts
-   No `any`

---

## 🎯 Use Cases

-   Toast systems
-   Modal controllers
-   Global notifications
-   Micro-frontend communication
-   Plugin architecture
-   Dashboard cross-widgets sync

---

## 📦 Bundle Philosophy

-   No global singletons
-   No Context nesting
-   No reducers
-   No external state managers
-   Just events --- fully typed

---

## 🔎 Comparison with eventbus-z

| Criteria                  | eventbus-z | react-event-channel-z |
|---------------------------|------------|-----------------------|
| Framework agnostic        | ✅         | ❌ (React only)        |
| React hook (`useChannel`) | ❌         | ✅                     |
| `startTransition` support | ❌         | ✅                     |
| StrictMode-safe           | ❌         | ✅                     |

---

## 🧩 What’s the difference?
#### 📦 eventbus-z

- Framework-agnostic
- Pure TypeScript event bus
- Zero React awareness
- Works in Node, Vue, Svelte, vanilla JS, etc.
- Best when you need a core pub/sub engine.

#### ⚛️ react-event-channel-z

- Built specifically for React 18+
- Wraps eventbus-z
- Adds:
  - useChannel hook
  - React startTransition integration
  - StrictMode-safe subscription lifecycle
  - React-friendly typing patterns

Best when you're building React applications and want event-based communication that behaves correctly with concurrent rendering.

> Think of react-event-channel-z as a React-native layer on top of eventbus-z.

---

## 📄 License

MIT
