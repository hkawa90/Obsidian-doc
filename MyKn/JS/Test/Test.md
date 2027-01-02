DOMとVitest

```
const adjacentImage = document.querySelector("img.image1 + img.adjacent-image");
expect(adjacentImage).toBeDefined();
```

```
import "@testing-library/jest-dom";
import { render } from "@testing-library/vue";
import MyComponent from "./MyComponent.vue";

describe("MyComponent", () => {
  it("shows the correct title", () => {
    const { getByRole } = render(MyComponent);
    expect(getByRole("heading", { name: "Hello, World!" })).toBeVisible();
  });
});
```

[Testing Library | Testing Library](https://testing-library.com/)
[GitHub - jsdom/jsdom: A JavaScript implementation of various web standards, for use with Node.js](https://github.com/jsdom/jsdom)
[GitHub - capricorn86/happy-dom: A JavaScript implementation of a web browser without its graphical user interface](https://github.com/capricorn86/happy-dom)

_Jest_ はあらゆる JavaScript のコードベースの正しさを保証するために設計された JavaScript テスティングフレームワークです。