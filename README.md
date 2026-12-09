# IgbInput – EditForm および DataAnnotationsValidator による入力検証を行う

Ignite UI for Blazor の `IgbInput` を `EditForm` の中に置き、`DataAnnotationsValidator` で入力検証を行うサンプルです。

`IgbInput` が描画する `igc-input` 要素は、Blazor とは別に自分で入力検証を行い、エラーのときは赤枠を表示します。そのため、Blazor の入力検証と組み合わせると、Blazor の入力検証ではエラーでないのに赤枠が表示されることがあります。また、`IgbInput` の `Invalid` パラメーターは、Blazor 側から指定しても `IgbInput` 自身によって打ち消されるので、Blazor の入力検証の結果を赤枠に反映するのには使えません。このサンプルでは、Blazor の入力検証の結果を `aria-invalid` 属性で `IgbInput` に付け、CSS でその属性が付いた `IgbInput` にだけ赤枠を表示します。

詳しい解説は、KB 記事「[IgbInput – EditForm および DataAnnotationsValidator による入力検証を行う](https://kb.jp.infragistics.com/?p=18979)」を参照してください。

[ライブデモ](https://igjp-kb-blazor.github.io/KB18979_IgbInput_DataAnnotationValidation/)で、動作を試せます。

## ポイント

- [App.razor](App.razor) の `EditForm` に `novalidate` 属性を付けて、ブラウザ標準のクライアント側検証によってフォームの送信が止められないようにしています。
- 各 `IgbInput` に `aria-invalid="@(!context.IsValid(() => model.Name))"` のように指定して、Blazor の入力検証でエラーになったときだけ `aria-invalid` 属性が付くようにしています。
- [App.razor.css](App.razor.css) では、まず `IgbInput` 自身の入力検証による赤枠を打ち消しています。`igc-input` 要素は入力検証エラーのとき CSS のカスタム状態 `ig-invalid` になるので、`igc-input:state(ig-invalid)` というセレクターで選択します。そのうえで、`aria-invalid` 属性が付いた `IgbInput` にだけ赤枠を表示しています。
- 入力欄の見出しとエラーメッセージに使う項目名は、モデルの `[Display]` 属性で指定しています。見出しは、.NET 11 で追加された `Label` コンポーネントで表示しています。

## 実行方法

.NET SDK (バージョン 11 以降) をインストールした環境で、次のコマンドを実行します。

```powershell
dotnet run
```
