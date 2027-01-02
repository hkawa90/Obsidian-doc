- !変数
  この"!"をnon-null assertion operatorという。 2これはコンパイラに対して、この変数はundefinedやnullになることはないと指示する記述である。
  ```ts
  class Database { test!: Table<Test>; }
```

- #　変数名
  プライベートクラスフィールド(#)
  ```ts
  class Foo{
    private bar: string = "bar";
    #baz:string = "#baz";

    readPrivateFields(){
        console.log( this.bar );
        console.log( this.#baz );
    }
}

const foo = new Foo();
foo.readPrivateFields(); // ここは正常に動作する
console.log( foo.bar ); // Error : Property 'bar' is private and only accessible within class 'Foo'.
console.log( foo.#baz ); // Error : Property '#baz' is not accessible outside class 'Foo' because it has a private identifier.

```
	- プライベートクラスフィールドは、変換後のJavaScriptファイルでも維持されます。
	- プライベートメンバーにアクセスしようとすると、ランタイムエラーが発生します。
	- コンパイルエラーだけのprivate修飾子よりも、より厳密にアクセスを制限できます。
	- [TypeScript 4.3でプライベートクラスフィールド(#)が導入されました #JavaScript - Qiita](https://qiita.com/masato_makino/items/c29b10fa9aa9980edfbe)