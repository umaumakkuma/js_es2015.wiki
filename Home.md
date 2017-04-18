# ES2015 / Babel / webpack について

## 概要

### ES2015とは
ES2015とは2015年に勧告されたJavaScript(ECMAScript)の新仕様。
※ECMAScriptとはEcma Internationalによって策定された、JavaScriptを基にして標準規格化されたスクリプト言語のこと。厳密な規格名として用いられることがる。

これまでES3,ES4とナンバリングされていたが、ES6の策定中に年次で新しい仕様を公開する方針となったため、ES6はES2015の名称に変更された。今後はES2016,2017と年号が付いた名称が続くことになる。

### Babelとは
ES2015の仕様が公開されても、各ブラウザが対応してくれないと意味がない。
そこで各ブラウザの差異を吸収するような機能を持つJavaScriptトランスパイラ(変換)が必要となる。
BabelはES2015で記述されたJSをES５に変換することができ、新しい仕様の記述をブラウザの実装状況を考えずに利用できるツールとなる。

### webpackとは
webpackとはJSファイルやCSS、画像などを管理し、生成するためのビルドツール。
Babelは単体でも利用することができるが、webpackと通じて使うことで、より便利な機能の利用やnpmで管理されているライブラリを簡単に利用することができる。

## ES2015の新機能

### import / export
一つのファイルに全てのコードを詰め込むのではなく機能ごとにファイルを切り出し、
別ファイルとして管理し、関連性を持たせたコードの集合体（モジュール）として利用するという手法が可能

* 名前空間を設定することでグローバル汚染（変数名の競合）を防ぐ
* 関連のあるコードをまとめることで変更や拡張がし易い
* モジュールを再利用することで、類似したコードの量産を防ぐ


src/warn.js
```javascript
// 3つの関数を定義し、全てexport
export default function(str){
console.log(str);
}
export var foo1 = function(str){
console.log(1,str);
}
export var foo2 = function(str){
console.log(2,str);
}
```

src/script.js
```javascript
// 別ファイルの読み込み 名前空間が作られるのでグローバルな変数にはならない
// そのため、使用する場合は必ず読み込ませる ./を付けると同じ階層からファイルを探して読み込んでいる
import warn,{foo1,foo2} from "./warn";
warn("foo");  // foo (warn.jsのdefault関数の実行)
foo1("foo1"); // 1 foo1
foo2("foo2"); // 2 foo2
```
[JS Bin（動作不可）](https://jsbin.com/paqarot/edit?html,js)

### アローファンクション
関数を定義する時の省略記法  
※以下は全てconsoleに出力するだけの関数

↓これまでの記法(関数定義式)
```javascript
var warn = function(str){
 console.log(str);
}
```
[JS Bin](https://jsbin.com/coreku/4/edit?html,js,console)

↓アローファンクション基本形
```javascript
// functionが => となり、引数との順序が逆になる
var warn = (str) => {
 console.log(str);
}
```
[JS Bin](https://jsbin.com/qufizig/edit?html,js,console)

↓引数のカッコを省略したパターン
```javascript
// 引数が一つのだけの場合にカッコを省略できる
var warn = str => {
  console.log(str);
}
```
[JS Bin](https://jsbin.com/demoyuc/3/edit?html,js,output)

↓return文のみで書く、一番の省略型
```javascript
// console.logはreturnと同等の扱いのため、この省略記法が可能
var warn = str => console.log(str);
```
[JS Bin](https://jsbin.com/rusehi/edit?html,js,console)

### アローファンクション（注意点）
thisの参照先が異なるので注意

↓これまでの仕様
```javascript
$("body")on('click', function(){
  // thisを変数に代入
  var self = this;
  setTimeout(function(){
    // thisが上書きされているのでselfを使う
    $(self).css("background","red");
  },1000);
});
```
[JS Bin](https://jsbin.com/yikumozuko/4/edit?html,js,console,output)

↓アローファンクションはthisを上書きしない
```javascript
$("body").on('function', function(){
  setTimeout(()=>{
    // アローファンクションはthisを上書きしないのでそのまま使える
    $(this).css("background","red");
  },1000);
});
```
[JS Bin](https://jsbin.com/kaxowav/4/edit?html,js,output)

### const / let
const / letはブロックスコープ  
ブロックスコープとは波カッコの中だけで使える変数  
波カッコを書くだけで使えるので、やりやすくなった。

```javascript
// let
{
  let foo = "bar";
  console.log(foo);
}
console.log(foo); // 出力されない

// const
const example = "hoge";
example = "fuga";
console.log(example); // 再代入ができないので hoge
```
[JS Bin](https://jsbin.com/kohaja/7/edit?html,js,console)

### 引数の初期値
関数の引数の初期値を設定ができるようになった

```javascript
const foo = (bar = 3) => {
 console.log(bar);
}
foo(4); // console 4
foo(); // console 3
```
[JS Bin](https://jsbin.com/hududa/1/edit?html,js,console)

### スプレッド演算子
可変長な引数を配列として取得できる。  
三点リーダではなく、ドット3つ

```javascript
const bar = (...arg) => {
  console.log(arg);
  console.log(Array.isArray(arg));
};
bar(1,2,3,4); // console [1, 2, 3, 4] / isArrayはtrue
```
[JS Bin](https://jsbin.com/jesixog/edit?html,js,console)

配列の追加も簡単

```javascript
const foo = [1,2,3];
const bar = [...foo,4,5,6]; // 1, 2, 3, 4, 5, 6
const bar2 = [4,5,...foo,6]; // 4, 5, 1, 2, 3, 6
```
[JS Bin](https://jsbin.com/ticulir/2/edit?html,js,console)

### オブジェクト設定
部分的な省略が可能に

```javascript
const foo = 0;
const bar = txt => console.log(txt);
// const baz = { foo:foo, bar:bar }; // 昔の書き方
const baz = { foo, bar }; // 自動的に値がnameになる
console.log(baz["foo"]); // 0
baz.bar("xxx"); // xxx
```
[JS Bin](https://jsbin.com/toluce/2/edit?html,js,console)

### メソッド定義時
functionが省略可能に

```javascript
const foo = {
//   bar function() { // 昔の書き方
//     console.log("xxx");
//   }
  bar() { // function省略が可能
    console.log("xxx");
  }
}
foo.bar(); // xxx
```
[JS Bin](https://jsbin.com/pobive/2/edit?html,js,console)

### プロパティ名
プロパティ名に変数が使用可能になった

```javascript
const foo = "foo";
const bar = {
  // このfooは変数なので、昔は使えなかったよね
 [foo + "01"]:"ok"
};
console.log(bar.foo01); // ok
```
[JS Bin](https://jsbin.com/sozemon/4/edit?html,js,console)

### テンプレート文字列
変数生成時に`(バッククォート)で囲むことにより、テンプレート文字列の作成ができ、  
改行や変数を利用することが可能に。PHPで言うヒアドキュメントと同等

```javascript
const foo = "foo";
const bar = `テンプレート文字列には
改行や変数${foo}を利用することができます`;
console.log(bar);
```
[JS Bin](https://jsbin.com/wapetuf/edit?html,js,console)

### 引数のケツカンマがOKに
連続した引数の最後ではカンマを付けないのが通例だったが、付けてもOKになった。

```javascript
function(
  aaa,
  bbb,
  ccc, // ここのカンマがOKになった
);
```
[JS Bin](https://jsbin.com/yeheyaz/2/edit?html,js,console)