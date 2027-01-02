
Github Actions workflowのようなJobを実行・制御する

```dot
digraph finite_state_machine {
	normal -> pane [label = "Ctrl-p"];
	pane -> normal [label = "Ctrl-p"];
	normal -> lock [label = "Ctrl-g"];
	lock -> normal [label = "Ctrl-g"];
	normal -> tab [label = "Ctrl-t"];
	tab -> normal [label = "Ctrl-t"];	
}
```

```

- 作成言語はJs, ランタイムはDeno
- jobないしstep毎に実行する
	- yaml
```ts
import { parse, stringify } from "jsr:@std/yaml";
const text = `
foo: bar
baz:
  - qux
  - quux
`;
const data = parse(text);
console.log(data.foo);
console.log(data.baz.length);
const obj = {
  hello: "world",
  numbers: [1, 2, 3],
};
const yaml = stringify(obj);
console.log(yaml);
// hello: word
// numbers:
//   - 1
//   - 2
//   - 3
```
- 指定時刻/期間にjob/stepを起動する
```ts
Deno.cron("Log a message", "* * * * *", () => {
  console.log("This will print once a minute.");
});
Deno.cron("Retry example", "* * * * *", {
  backoffSchedule: [1000, 5000, 10000],
}, () => {
  throw new Error("Deno.cron will retry this three times, to no avail!");
});
```
- 複数のworking directoryで実行する
- IFはHttp
```ts
import { Application, Router, RouterContext } from "https://deno.land/x/oak@v6.5.0/mod.ts";

const app = new Application();
const router = new Router();

app.addEventListener("listen", ({ hostname, port, secure }) => {
  console.log(
    `Listening on: ${secure ? "https://" : "http://"}${hostname ??
      "localhost"}:${port}`,
  );
});

app.addEventListener("error", (evt) => {
  console.log(evt.error);
});

router.get('/', (ctx: RouterContext) => {
  ctx.response.body = "Hello World!";
})

app.use(router.routes());
app.use(router.allowedMethods());

await app.listen({ port: 8080 });
```