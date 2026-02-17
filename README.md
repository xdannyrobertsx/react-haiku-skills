# React Haiku Skill

Haiku is a simple & lightweight React library with the goal of saving you time by offering a large collection of hooks & utilities that will help you get the job done faster & more efficiently. This skill helps you reach for those hooks/utilities quickly when optimizing repetitive React code.

- 46 Hooks, 9 Utilities
- <7kb bundle (library)
- Requires React >=16.8.0

## Install

```sh
npm install react-haiku
```

```sh
pnpm install react-haiku
```

```sh
yarn add react-haiku
```

```sh
bun add react-haiku
```

## Quick taste

```tsx
import { useDebounce, If } from "react-haiku";

const Search = ({ value }: { value: string }) => {
  const debounced = useDebounce(value, 300);

  return (
    <If isTrue={debounced.length > 0}>
      <span>Searching for: {debounced}</span>
    </If>
  );
};
```

## What is included

- Hooks: debouncing, clipboard, network, scroll, media query, WebSocket, and more
- Utilities: conditional render helpers, error boundaries, class helpers, and list rendering

Browse the full catalog in the docs.

## Links

- Docs: https://www.reacthaiku.dev/docs/intro
- Website: https://www.reacthaiku.dev
- GitHub: https://github.com/DavidHDev/react-haiku
- npm: https://www.npmjs.com/package/react-haiku
