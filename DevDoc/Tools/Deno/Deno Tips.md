### Deno + Viteで`Too many open files (os error 24)`が出る
>As [@phoenisx](https://github.com/phoenisx) mentioned, switch from useFsWatch to usePolling is good workaround for svelte 👍

vite.config.js

```js
import { sveltekit } from "@sveltejs/kit/vite";
import { defineConfig } from "vite";

export default defineConfig({
  plugins: [sveltekit()],
  server: {
    watch: {
      useFsEvents: false,
      usePolling: true,
    },
  },
});
```