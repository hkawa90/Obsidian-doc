[Vitest | Next Generation testing framework](https://vitest.dev/)


- [Vitest | Next Generation testing framework](https://vitest.dev/)
	- [Extending Matchers | Guide | Vitest](https://vitest.dev/guide/extending-matchers)

- [Using Testing Library jest-dom with Vitest - Markus Oberlehner](https://markus.oberlehner.net/blog/using-testing-library-jest-dom-with-vitest/)
- [Setting Up Vitest, Testing Library, And jest-dom In Your Vite Project - Vincent Taneri](https://vitaneri.com/posts/setting-up-vitest-testing-library-and-jest-dom-in-your-vite-project)


- [Viteを利用したテストツールVitestの利用を始める #TypeScript - Qiita](https://qiita.com/KokiSakano/items/f23e979004f72d70165e)
- [Vitestで簡単テスト導入 #TypeScript - Qiita](https://qiita.com/halch/items/5586524f6409a3ca78c6)
- [Vitestを使ってUnit Testingにチャレンジ(Vue, React, Svelte) | アールエフェクト](https://reffect.co.jp/html/vitest#globals)
- [Vitest × testing-library雑めも](https://zenn.dev/ogakuzuko/scraps/584b9fe0d23155)
- [フロントエンドのテスト基盤を Jest から Vitest に移行した話](https://zenn.dev/knowledgework/articles/jest-to-vitest)

```
pnpm add -D vitest @vitest/ui
pnpm add -D @testing-library/jest-dom @testing-library/react @testing-library/user-event jsdom
npm pkg set scripts.test="vitest --ui"
```

```js
/**
* @vitest-environment jsdom
*/
test('use jsdom in this test file', () => {
const element = document.createElement('div')
expect(element).not.toBeNull()
})
```

### user-event
- [Introduction | Testing Library](https://testing-library.com/docs/user-event/intro/)
```ts
import userEvent from '@testing-library/user-event'

// inlining
test('trigger some awesome feature when clicking the button', async () => {
  const user = userEvent.setup()
  // Import `render` and `screen` from the framework library of your choice.
  // See https://testing-library.com/docs/dom-testing-library/install#wrappers
  render(<MyComponent />)

  await user.click(screen.getByRole('button', {name: /click me!/i}))

  // ...assertions...
})
```
### test
```
test.only('test only', () => { // })
test.skip('test only', () => { // })
test.todo('test only', () => { // })
```

```js
export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    globals: true,  
setupFiles: './setupTests.ts',  
// 各テストファイルの前に実行されます。
css: true,
  },
});
```

```ts setupTest.ts
import { config } from '@some-testing-lib'

if (!globalThis.defined) {
  config.plugins = [myCoolPlugin]
  computeHeavyThing()
  globalThis.defined = true
}

// hooks are reset before each suite
afterEach(() => {
  cleanup()
})

globalThis.resetBeforeEachTest = true

import '@testing-library/jest-dom'
import ResizeObserver from 'resize-observer-polyfill'

global.ResizeObserver = ResizeObserver
Object.defineProperty(window, 'matchMedia', {
  writable: true,
  value: vi.fn().mockImplementation((query) => ({
    matches: false,
    media: query,
    onchange: null,
    addListener: vi.fn(),
    removeListener: vi.fn(),
    addEventListener: vi.fn(),
    removeEventListener: vi.fn(),
    dispatchEvent: vi.fn(),
  })),
})

```

- [Vitestのテストで使えるマッチャー一覧 #テスト - Qiita](https://qiita.com/mori_goq/items/f9dfe1875befe1e6283b)

### cacheDir

キャッシュファイルを保存するディレクトリ。このディレクトリ内のファイルは、事前にバンドルされた deps または vite によって生成されたその他のキャッシュファイルであり、パフォーマンスを向上させることができます。`--force` フラグを使用するか、手動でディレクトリを削除してキャッシュファイルを再生成することができます。値は、絶対ファイルシステムパスまたはプロジェクトルートに対する相対パスのいずれかになります。Package。json が検出されない場合、デフォルトは 。vite です。

```js
import { FC, forwardRef, ComponentPropsWithRef } from "react";
import { it, expect, vi } from "vitest";
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

const Button: FC<ComponentPropsWithRef<"button">> = forwardRef((props, ref) => (
  <button ref={ref} {...props}>
    {props.children}
  </button>
));

it("Button, display children and function called", async () => {
  const user = userEvent.setup();
  const mockFunction = vi.fn();
  render(<Button onClick={mockFunction}>a</Button>);
  const target = screen.getByRole("button");
  expect(target.innerText).toBe("a");
  await user.click(target);
  expect(mockFunction).toBeCalledTimes(1);
});

