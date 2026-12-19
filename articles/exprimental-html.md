---
title: "Markuplint v5.11.0で追加したHTMLの実験的要素・属性"
emoji: "🧪"
type: "tech"
topics: ["markuplint", "html", "webstandards"]
published: true
---

[v5.11.0](https://github.com/markuplint/markuplint/releases/tag/v5.11.0) で、策定中の提案をあらためて調べ直し、実験的な要素・属性を大量に追加しました。これまで「未知」と報告されていたマークアップが、提案どおりなら未知とは報告されず、`no-experimental-features`（どのプリセットにも入っていません）で報告できます。属性の値（キーワード・トークン）が実験的かどうかも、個別に報告します。

:::message
内容は 2026-12-19 時点です。いずれも策定中で、名前や値が変わったり、取り下げられたりするかもしれません。
:::

v5.11.0 で追加したのは、要素 7（`menuitem` の定義の置き換えを別に 1）、属性 36、グローバル属性 4、属性値 8 です。属性は要素ごとに数えていて、`msg-` で始まる属性全般を表す `msg-*` は 1 件です。おまけとして、v5.0.0〜v5.10.0 で追加した分を最後に載せています。

# v5.11.0 で追加したもの

## 提案の出どころ

| 出どころ | 提案 |
| --- | --- |
| HTML Standard への Pull Request がある | メニュー要素、`poster`、`defaultindeterminate`、`windowfeatures`、`link[import]` |
| [Open UI](https://open-ui.org/) の explainer がもとになっているもの | `toolbar`、overscroll |
| [WICG](https://wicg.io/) の explainer がもとになっているもの | HTML-in-Canvas、`template` の include |
| WHATWG の提案リポジトリや issue がもとになっているもの | DOM Localization、`button[priority]` / `button[hint]`、`time` の整形属性 |
| [Immersive Web CG](https://www.w3.org/community/immersive-web/) の報告がもとになっているもの | `model` 要素 |

## A. 要素

| 要素 | 提案 | 段階 |
| --- | --- | --- |
| [`menubar`](https://whatpr.org/html/12011/interactive-elements.html#the-menubar-element) | [メニュー要素（whatwg/html#12011）](https://github.com/whatwg/html/pull/12011) | — |
| [`menulist`](https://whatpr.org/html/12011/interactive-elements.html#the-menulist-element) | 同上 | — |
| [`submenu`](https://whatpr.org/html/12011/interactive-elements.html#the-submenu-element) | 同上 | — |
| [`menuitem`](https://whatpr.org/html/12011/interactive-elements.html#the-menuitem-element)（再定義） | 同上。これまでは廃止された旧要素 | — |
| [`menuitemcheckbox`](https://whatpr.org/html/12011/interactive-elements.html#the-menuitemcheckbox-element) | 同上 | — |
| [`menuitemradio`](https://whatpr.org/html/12011/interactive-elements.html#the-menuitemradio-element) | 同上 | — |
| [`toolbar`](https://open-ui.org/components/toolbar.explainer/#new-toolbar-element) | [Open UI の explainer](https://open-ui.org/components/toolbar.explainer/)。HTML Standard への提案は [whatwg/html#12255](https://github.com/whatwg/html/issues/12255) | WHATWG Staging の stage 1 |
| [`poster`](https://whatpr.org/html/12585/media.html#the-poster-element) | [whatwg/html#12585](https://github.com/whatwg/html/pull/12585)（[issue #10378](https://github.com/whatwg/html/issues/10378)） | — |

## B. 属性

| 要素 | 属性 | 型・値 | 提案 | 段階 |
| --- | --- | --- | --- | --- |
| `menuitem` | [`command`](https://whatpr.org/html/12011/popover.html#attr-command) | 標準のコマンドと独自コマンド | [whatwg/html#12011](https://github.com/whatwg/html/pull/12011) | — |
| `menuitem` | [`commandfor`](https://whatpr.org/html/12011/popover.html#attr-commandfor) | ID 参照 | 同上 | — |
| `menuitem` | [`disabled`](https://whatpr.org/html/12011/interactive-elements.html#attr-menuitem-disabled) | 真偽 | 同上 | — |
| `menuitemcheckbox` | [`defaultchecked`](https://whatpr.org/html/12011/interactive-elements.html#attr-menuitem-defaultchecked) | 真偽 | 同上 | — |
| `menuitemcheckbox` | `disabled` | 真偽 | 同上 | — |
| `menuitemradio` | `defaultchecked` | 真偽 | 同上 | — |
| `menuitemradio` | `disabled` | 真偽 | 同上 | — |
| `toolbar` | `disabled` | 真偽 | [Open UI の explainer](https://open-ui.org/components/toolbar.explainer/#new-toolbar-element) | stage 1 |
| `input` | `defaultindeterminate` | 真偽 | [whatwg/html#13224](https://github.com/whatwg/html/pull/13224)、[Edge の explainer](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/DefaultIndeterminate/explainer.md) | — |
| `a` | `windowfeatures` | 任意 | [whatwg/html#13245](https://github.com/whatwg/html/pull/13245)、[issue #13153](https://github.com/whatwg/html/issues/13153) | 提案は未確定 |
| `area` | `windowfeatures` | 任意 | 同上 | 同上 |
| `form` | `windowfeatures` | 任意 | 同上 | 同上 |
| `button` | `priority` | `higher` / `normal` / `lower` | [whatwg/html#12615](https://github.com/whatwg/html/issues/12615) | stage 0 |
| `button` | `hint` | `destructive` | 同上 | stage 0 |
| `canvas` | `onpaint` | 関数本体 | [WICG/html-in-canvas](https://github.com/WICG/html-in-canvas#idl-changes) | — |
| `canvas` | `onelementgeometryupdate` | 関数本体 | 同上 | — |
| `link` | `import` | 任意（`rel=stylesheet` のとき） | [whatwg/html#12860](https://github.com/whatwg/html/pull/12860)、[issue #10673](https://github.com/whatwg/html/issues/10673) | stage 2 |
| `link` | `hreftemplate` | 空でない任意（`rel=messages` で `href` が無いとき） | [DOM Localization](https://github.com/whatwg/proposal-dom-localization#link-attributes) | — |
| `link` | `langavailable` | BCP 47 のスペース区切り（`rel=messages`） | 同上 | — |
| `link` | `langfallback` | BCP 47（`rel=messages`） | 同上 | — |
| `model` | [`surfacecolor`](https://immersive-web.github.io/model-element/#surfacecolor-attribute) | `<color>` | [Immersive Web CG の model element](https://immersive-web.github.io/model-element/) | — |
| `model` | `crossorigin` | 型なし | 同上 | — |
| `template` | `src` | 空でない URL | [fragment include の explainer](https://github.com/WICG/declarative-partial-updates/blob/main/fragment-include-explainer.md)、[whatwg/html#13195](https://github.com/whatwg/html/issues/13195) | — |
| `template` | `sanitizer` | `unsafe` | 同上 | — |
| `template` | `crossorigin` | `""` / `anonymous` / `use-credentials` | 同上 | — |
| `template` | `fetchpriority` | `link` と同じ型 | 同上 | — |
| `template` | `integrity` | `link` と同じ型 | 同上 | — |
| `template` | `referrerpolicy` | `link` と同じ型 | 同上 | — |
| `time` | `format` | `date` / `time` / `datetime` / `date time` | [whatwg/html#12591](https://github.com/whatwg/html/issues/12591) | stage 1 |
| `time` | `calendar` | 任意 | 同上 | stage 1 |
| `time` | `datefields` | `weekday` ほか 7 値 | 同上 | stage 1 |
| `time` | `datelength` | `long` / `medium` / `short` | 同上 | stage 1 |
| `time` | `hour12` | 任意 | 同上 | stage 1 |
| `time` | `timeprecision` | `hour` / `minute` / `second` | 同上 | stage 1 |
| `time` | `timezone` | 任意 | 同上 | stage 1 |
| `time` | `timezonestyle` | `long` / `short` / 空 | 同上 | stage 1 |

## C. グローバル属性

| 属性 | 型 | 提案 | 段階 |
| --- | --- | --- | --- |
| `msg` | 任意 | [DOM Localization](https://github.com/whatwg/proposal-dom-localization#outline-of-a-proposed-solution)（[whatwg/html#12584](https://github.com/whatwg/html/issues/12584)） | — |
| `msg-*`（`msg-` で始まる属性全般） | 任意 | 同上 | — |
| `overscrollcontainer` | 任意（値は検査しない） | [Open UI の overscroll-actions](https://open-ui.org/components/overscroll-actions.explainer/)、[whatwg/html#12273](https://github.com/whatwg/html/issues/12273) | — |
| `overscrollarea` | 任意（値は検査しない） | 同上 | — |

## D. 属性値

| 属性 | 追加した値 | 種類 | 提案 |
| --- | --- | --- | --- |
| `button[command]` | `toggle-overscroll` | キーワード | [Open UI の overscroll-actions](https://open-ui.org/components/overscroll-actions.explainer/) |
| `button[command]` | `show-overscroll` | キーワード | 同上 |
| `button[command]` | `hide-overscroll` | キーワード | 同上 |
| `link[rel]` | `messages` | リンク種別（トークン） | [DOM Localization](https://github.com/whatwg/proposal-dom-localization#outline-of-a-proposed-solution) |
| `script[type]` | `messages` | 値 | [DOM Localization](https://github.com/whatwg/proposal-dom-localization#examples-and-sample-code) |
| `canvas[content]` | `fallback` / `drawable` | 値（これまでは値の型がなかった） | [WICG/html-in-canvas](https://github.com/WICG/html-in-canvas#1-the-canvas-content-attribute) |
| `drawable`（グローバル） | 真偽型 | 型（これまでは型がなかった） | [WICG/html-in-canvas](https://github.com/WICG/html-in-canvas#2-the-drawable-attribute) |
| `model[poster]` | — | これまであった属性を、実験的な属性として扱うようにした | [Immersive Web CG の model element](https://immersive-web.github.io/model-element/) |

## E. 既存の要素に起きた変化

| 対象 | 変化 | 提案 |
| --- | --- | --- |
| `div`、`span`、`fieldset`、`legend` | メニュー要素の内側でだけ、内容モデルが変わる | [whatwg/html#12011](https://github.com/whatwg/html/pull/12011) |
| `legend`（`optgroup` の子） | 対話的コンテンツと `tabindex` を持つ子孫を持てなくなった（HTML Standard の記述どおり。これまで検査していなかった） | [HTML Standard](https://html.spec.whatwg.org/multipage/form-elements.html#the-legend-element) |
| `video` | `source`、`track` の後に、任意で `poster` を置ける | [whatwg/html#12585](https://github.com/whatwg/html/pull/12585) |

## 要素

### `menubar`

- [仕様（プレビュー）](https://whatpr.org/html/12011/interactive-elements.html#the-menubar-element)。
- 暗黙のロールは `menubar`（Open UI の explainer に合わせています）。ほかのロールを付けても報告しません。
- 内容モデル: `div`、`fieldset`、`menuitem`、`menuitemcheckbox`、`menuitemradio`、`submenu` の 0 個以上。

### `menulist`

- [仕様（プレビュー）](https://whatpr.org/html/12011/interactive-elements.html#the-menulist-element)
- 暗黙のロールは `menu`。ほかのロールを付けても報告しません。
- 内容モデル: `menubar` と同じものに加えて `hr` を許します。

### `submenu`

- [仕様（プレビュー）](https://whatpr.org/html/12011/interactive-elements.html#the-submenu-element)
- ロールは持ちません（`generic`）。メニュー項目と、その項目の `menulist` をまとめるだけの要素です。
- 内容モデル: メニュー項目 1 つ、続けて `menulist` 1 つ。前後と間にスクリプト支援要素（`script`、`template`）を置けます。

### `menuitem`（再定義）

- [仕様（プレビュー）](https://whatpr.org/html/12011/interactive-elements.html#the-menuitem-element)
- これまでの `menuitem` は、`<menu type=context>` の中で使われた、廃止済みの旧要素でした。提案は同じ名前を別の要素として定義し直しています。
- そのため、`no-obsolete-element` は `<menuitem>` を報告しなくなりました。旧要素の属性（`label`、`icon` など）は `no-unknown-attr` が報告します。旧形式の `<menu type=context><menuitem>` は、引き続き `permitted-contents` がエラーにします。
- 暗黙のロールは `menuitem`。
- 内容モデル: フレージングコンテンツと `div`。ただし、対話的コンテンツ、`tabindex` を持つ要素、`datalist`、`object`、およびそれらを含む要素は置けません。

### `menuitemcheckbox`

- [仕様（プレビュー）](https://whatpr.org/html/12011/interactive-elements.html#the-menuitemcheckbox-element)
- 暗黙のロールは `menuitemcheckbox`。内容モデルは `menuitem` と同じです。

### `menuitemradio`

- [仕様（プレビュー）](https://whatpr.org/html/12011/interactive-elements.html#the-menuitemradio-element)
- 暗黙のロールは `menuitemradio`。内容モデルは `menuitem` と同じです。

### `toolbar`

- [Open UI の explainer](https://open-ui.org/components/toolbar.explainer/#new-toolbar-element)（[名前の付け方](https://open-ui.org/components/toolbar.explainer/#naming)）。HTML Standard への提案は [whatwg/html#12255](https://github.com/whatwg/html/issues/12255) で、WHATWG Staging の stage 1 です。定義があるのは explainer だけです。
- 暗黙のロールは `toolbar`。ほかのロールを付けても報告しません。
- 内容モデル: `legend` を任意で 1 つ、続けてフローコンテンツ 1 つ以上。
- アクセシブルネームは最初の子の `legend` になります。なければ `title` です。

### `poster`

- [仕様（プレビュー）](https://whatpr.org/html/12585/media.html#the-poster-element)（[whatwg/html#12585](https://github.com/whatwg/html/pull/12585)、[issue #10378](https://github.com/whatwg/html/issues/10378)）
- `video` の子要素です。内容モデルは、スクリプト支援要素、`img` または `picture` のどちらか 1 つ、スクリプト支援要素。
- ロールは制限しません。属性はありません。

## 属性

### `menuitem` の属性

- `command`: 標準のコマンドと独自コマンド。`submenu` の直下の `menuitem` には使えません。[仕様](https://whatpr.org/html/12011/popover.html#attr-command)
- `commandfor`: ID 参照。`submenu` の直下の `menuitem` には使えません。[仕様](https://whatpr.org/html/12011/popover.html#attr-commandfor)
- `disabled`: 真偽。[仕様](https://whatpr.org/html/12011/interactive-elements.html#attr-menuitem-disabled)

### `menuitemcheckbox` / `menuitemradio` の属性

- `defaultchecked`: 真偽。最初のチェック状態です。[仕様](https://whatpr.org/html/12011/interactive-elements.html#attr-menuitem-defaultchecked)
- `disabled`: 真偽。

### `toolbar[disabled]`

- explainer 独自の属性です。フォームコントロールの `disabled` とは別物です。

### `input[defaultindeterminate]`

- 真偽。チェックボックスの最初の不確定状態を表します。[whatwg/html#13224](https://github.com/whatwg/html/pull/13224)、[Edge の explainer](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/DefaultIndeterminate/explainer.md)
- `type="checkbox"` に付けると、計算される `aria-checked` は `mixed` になります（これまでは `false`）。

### `windowfeatures`（`a`、`area`、`form`）

- 値は検査しません。[whatwg/html#13245](https://github.com/whatwg/html/pull/13245)、[issue #13153](https://github.com/whatwg/html/issues/13153)（split view。[mfreed7/split-tabs](https://github.com/mfreed7/split-tabs)）
- `a` と `area` は、`href` が無いと使えません（`no-disallowed-attr`）。`target` が既存のナビゲート可能な対象を指していると効きません（`no-ineffective-attr`）。

### `button[priority]` / `button[hint]`

- [whatwg/html#12615](https://github.com/whatwg/html/issues/12615)（strawman、stage 0）。名前や値が変わったり、提案ごと無くなったりするかもしれません。
- `priority`: `higher`、`normal`、`lower`。属性を書かないときの値は `normal` とみなします。提案が変わるかもしれないので、暫定の扱いです。
- `hint`: `destructive` のみ。
- 他の要素に付けると、引き続き未知の属性です。

### `canvas[onpaint]` / `canvas[onelementgeometryupdate]`

- 関数本体を書くイベントハンドラ属性です。[WICG/html-in-canvas](https://github.com/WICG/html-in-canvas#idl-changes)

### `link[import]`

- 任意の値（モジュール指定子）。`rel=stylesheet` のときだけ使えます。モジュールスタイルシートを読み込む `link` で、`href`、`imagesrcset` に並ぶ 3 つ目の指定方法です。この 3 つのどれか 1 つ以上が必要です。
- [whatwg/html#12860](https://github.com/whatwg/html/pull/12860)、[issue #10673](https://github.com/whatwg/html/issues/10673)。stage 2 で、構文は固まっていません。

### `link[hreftemplate]` / `link[langavailable]` / `link[langfallback]`

- いずれも `rel=messages` のときだけ使えます。[DOM Localization の link 属性](https://github.com/whatwg/proposal-dom-localization#link-attributes)
- `hreftemplate`: プレースホルダーを持つ URL Pattern。`href` が無いときに使います。
- `langavailable`: 利用できるロケール（BCP 47）をスペース区切りで並べます。重複はできません。
- `langfallback`: 最後のフォールバックのロケール（BCP 47。ルートロケールは `und` または空文字）。

### `model[surfacecolor]` / `model[crossorigin]`

- `surfacecolor`: `<color>`。[仕様](https://immersive-web.github.io/model-element/#surfacecolor-attribute)
- `crossorigin`: 値の型は決めていません。
- `model` は Community Group の報告で定義されている要素です。HTML Standard への提案は [whatwg/html#10901](https://github.com/whatwg/html/issues/10901) です。

### `template` の include 属性

- [fragment include の explainer](https://github.com/WICG/declarative-partial-updates/blob/main/fragment-include-explainer.md)、[whatwg/html#13195](https://github.com/whatwg/html/issues/13195)
- `src`: 空でない URL。`shadowrootmode` が `open` / `closed` のときは使えません。`for` が無いと効きません。
- `sanitizer`: `unsafe` のみ。`src` があるときだけ使えます。
- `crossorigin`: `""`、`anonymous`、`use-credentials`。属性を書かないときの値は `anonymous` とみなします。提案が変わるかもしれないので、暫定の扱いです。
- `fetchpriority`、`integrity`、`referrerpolicy`: `link` と同じ型。`src` があるときだけ使えます。

### `time` の整形属性

- [whatwg/html#12591](https://github.com/whatwg/html/issues/12591)（stage 1）。値の意味は、Unicode MessageFormat WG の [`datetime` 関数](https://github.com/unicode-org/message-format-wg/blob/main/spec/functions/datetime.md)に従います。名前と値は固まっていません。
- `format`: `date`、`time`、`datetime`、`date time`。ほかの 7 つの属性は、この属性があるときだけ効きます。`format` があると、`datetime` には [RFC 9557](https://www.rfc-editor.org/rfc/rfc9557) の形式の文字列を書くので、値の形式は検査しません。
- `calendar`、`hour12`、`timezone`: 任意の値。`format` が無いと効きません。
- `datefields`: `weekday`、`day-weekday`、`month-day`、`month-day-weekday`、`year-month`、`year-month-day`、`year-month-day-weekday`。書かないときは `year-month-day`。`format` が無いか `time` だと効きません。
- `datelength`: `long`、`medium`、`short`。書かないときは `long`。`format` が無いか `time` だと効きません。
- `timeprecision`: `hour`、`minute`、`second`。書かないときは `second`。`format` が無いか `date` だと効きません。
- `timezonestyle`: `long`、`short`、空。書かないときは空。`format` が無いと効きません。
- 列挙型の 4 つ（`datefields`、`datelength`、`timeprecision`、`timezonestyle`）の「書かないときの値」は、提案が変わるかもしれないので、暫定の扱いです。

## グローバル属性

### `msg` / `msg-*`

- 任意の値。メッセージ識別子の構文は、strawman のメッセージリソースの書式に任されていて、まだ決まっていません。[DOM Localization](https://github.com/whatwg/proposal-dom-localization#outline-of-a-proposed-solution)
- `msg-*` は `msg-` で始まる属性すべてにあたります。`ignoreFeatures` にも `msg-*` の形で書けます。

### `overscrollcontainer` / `overscrollarea`

- [Open UI の overscroll-actions](https://open-ui.org/components/overscroll-actions.explainer/)、[whatwg/html#12273](https://github.com/whatwg/html/issues/12273)
- explainer は、`overscrollarea` を `overscrollcontainer` の直接の子とし、`button` の overscroll コマンドで表示・非表示を切り替えます。値は検査しません。

## 属性値

### `button[command]` の `toggle-overscroll` / `show-overscroll` / `hide-overscroll`

- 標準のコマンドに加わる 3 つのキーワード。`no-experimental-features` が、キーワードごとに報告します。

### `link[rel]` の `messages`

- リンク種別。DOM Localization のメッセージリソースを指します。

### `script[type]` の `messages`

- メッセージリソースを `script` の中に直接書くときの `type` です。

### `canvas[content]` の `fallback` / `drawable`

- これまでも実験的な属性として扱っていましたが、値の型は決めていませんでした。今回、列挙型にして、書かないときと不正な値のときは `fallback` とみなします（提案が変わるかもしれないので暫定）。
- `content="drawable"` の `canvas` の中には、`input` などを置けます。[仕様](https://github.com/WICG/html-in-canvas#1-the-canvas-content-attribute)

### `drawable` の真偽型

- グローバル属性です。これまでも実験的な属性として扱っていましたが、値の型は決めていませんでした。今回、真偽型にしたので、`drawable="x"` のように値を書くと不正になります。[仕様](https://github.com/WICG/html-in-canvas#2-the-drawable-attribute)

### `model[poster]` を実験的な属性にした

- これまでもあった `poster` を、実験的な属性として扱うようにしました。

# おまけ: v5.0.0〜v5.10.0 で追加したもの

v4.18.5 から v5.10.0 までの `html-spec` のデータを比べて、追加された要素・属性を拾いました。SVG は含めていません。「位置づけ」の「標準」は HTML Standard など、仕様に載っているものです。

## 要素

| 版 | 要素 | 位置づけ | 出どころ |
| --- | --- | --- | --- |
| v5.9.0 | [`selectedcontent`](https://html.spec.whatwg.org/multipage/form-elements.html#the-selectedcontent-element) | 標準（customizable select） | [HTML Standard](https://html.spec.whatwg.org/multipage/form-elements.html#the-selectedcontent-element)、[ARIA in HTML](https://www.w3.org/TR/html-aria/#el-selectedcontent) |
| v5.10.0 | [`camera`](https://w3c.github.io/mediacapture-extensions/#the-camera-html-element) | 実験的 | [Media Capture and Streams Extensions](https://w3c.github.io/mediacapture-extensions/) |
| v5.10.0 | [`microphone`](https://w3c.github.io/mediacapture-extensions/#the-microphone-html-element) | 実験的 | 同上 |
| v5.10.0 | [`usermedia`](https://w3c.github.io/mediacapture-extensions/#the-usermedia-html-element) | 実験的 | 同上 |
| v5.10.0 | [`geolocation`](https://wicg.github.io/PEPC/geolocation-element.html#geolocation-element) | 実験的・非標準（WICG の報告のみ） | [WICG PEPC](https://wicg.github.io/PEPC/) |
| v5.10.0 | [`install`](https://wicg.github.io/install-element/#install-element) | 実験的・非標準（WICG の報告のみ） | [WICG install-element](https://wicg.github.io/install-element/) |
| v5.10.0 | [`model`](https://immersive-web.github.io/model-element/#the-model-element) | 実験的・非標準（Community Group の報告のみ） | [Immersive Web CG の model element](https://immersive-web.github.io/model-element/) |
| v5.10.0 | [`fencedframe`](https://wicg.github.io/fenced-frame/#the-fencedframe-element) | 非推奨・非標準（WICG の報告のみ） | [WICG fenced-frame](https://wicg.github.io/fenced-frame/) |

## 属性

| 版 | 要素 | 属性 | 型・値 | 位置づけ・出どころ |
| --- | --- | --- | --- | --- |
| v5.0.0 | `audio` | `loading` | — | 標準（[HTML Standard](https://html.spec.whatwg.org/multipage/media.html#the-audio-element)） |
| v5.0.0 | `video` | `loading` | — | 標準 |
| v5.0.0 | `template` | [`for`](https://html.spec.whatwg.org/multipage/scripting.html#attr-template-for) | 任意 | HTML Standard にある |
| v5.0.0 | `template` | [`shadowrootslotassignment`](https://html.spec.whatwg.org/multipage/scripting.html#attr-template-shadowrootslotassignment) | `named` / `manual` | HTML Standard にある |
| v5.0.0 | `template` | [`shadowrootcustomelementregistry`](https://html.spec.whatwg.org/multipage/scripting.html#attr-template-shadowrootcustomelementregistry) | 真偽 | 標準 |
| v5.7.0 | `a` | `attributionsourceid` | 型なし | 実験的（[Private Click Measurement](https://privacycg.github.io/private-click-measurement/#dom-htmlanchorelement-attributionsourceid)） |
| v5.7.0 | `a` | `hreftranslate` | 型なし | 実験的・非標準（Chromium 由来の[explainer](https://github.com/dtapuska/html-translate)、[W3C TAG のレビュー](https://github.com/w3ctag/design-reviews/issues/301)） |
| v5.7.0 | `area` | `attributionsrc` | 型なし | 非推奨・非標準（[Attribution Reporting API](https://developer.mozilla.org/docs/Web/API/Attribution_Reporting_API)。Chrome は[削除する方針](https://groups.google.com/a/chromium.org/g/blink-dev/c/4K2RRt6VYCQ)） |
| v5.7.0 | `canvas` | `content` | 型なし（v5.11.0 で列挙型を付けた） | 実験的・非標準（[WICG html-in-canvas](https://github.com/WICG/html-in-canvas#1-the-canvas-content-attribute)） |
| v5.7.0 | `img` | [`controls`](https://html.spec.whatwg.org/multipage/embedded-content.html#attr-img-controls) | 真偽（`alt` が空でないときだけ） | HTML Standard にある |
| v5.10.0 | `iframe` | [`connectionallowlist`](https://w3c.github.io/connection-allowlists/#connection-allowlist-attribute) | connection allowlist | 非標準（[W3C connection-allowlists](https://w3c.github.io/connection-allowlists/)） |
| v5.10.0 | `camera` | `ontrack` | イベントハンドラ | 実験的 |
| v5.10.0 | `microphone` | `ontrack` | イベントハンドラ | 実験的 |
| v5.10.0 | `usermedia` | `onstream` | イベントハンドラ | 実験的 |
| v5.10.0 | `geolocation` | `autolocate` | 真偽 | 実験的 |
| v5.10.0 | `geolocation` | `watch` | 真偽 | 実験的 |
| v5.10.0 | `geolocation` | `onlocation` | イベントハンドラ | 実験的 |
| v5.10.0 | `geolocation` | `onpromptaction` | イベントハンドラ | 実験的 |
| v5.10.0 | `geolocation` | `onpromptdismiss` | イベントハンドラ | 実験的 |
| v5.10.0 | `geolocation` | `onvalidationstatuschange` | イベントハンドラ | 実験的 |
| v5.10.0 | `install` | `manifest` | 空でない URL | 実験的 |
| v5.10.0 | `install` | `manifestid` | 空でない URL（`manifest` があるとき） | 実験的 |
| v5.10.0 | `install` | `oninstallresult` | イベントハンドラ | 実験的 |
| v5.10.0 | `install` | `onvalidationstatuschange` | イベントハンドラ | 実験的 |
| v5.10.0 | `model` | `src` | 空でない URL | 実験的 |
| v5.10.0 | `model` | `width` | 非負整数 | 実験的 |
| v5.10.0 | `model` | `height` | 非負整数 | 実験的 |
| v5.10.0 | `model` | `autoplay` | 真偽 | 実験的 |
| v5.10.0 | `model` | `loop` | 真偽 | 実験的 |
| v5.10.0 | `model` | `poster` | 空でない URL | — |
| v5.10.0 | `model` | `stagemode` | `none` / `orbit` | 実験的 |
| v5.10.0 | `model` | `crossorigin` | 型なし | — |
| v5.10.0 | `fencedframe` | `allow` | permissions policy | 非推奨 |
| v5.10.0 | `fencedframe` | `sandbox` | キーワードのトークン列 | — |
| v5.10.0 | `fencedframe` | `width` | 型なし | 非推奨 |
| v5.10.0 | `fencedframe` | `height` | 型なし | 非推奨 |

## グローバル属性

| 版 | 属性 | 型・値 | 位置づけ・出どころ |
| --- | --- | --- | --- |
| v5.0.0 | `focusgroup` | トークン列（`toolbar`、`tablist`、`radiogroup`、`listbox`、`menu`、`menubar`、`none`、`inline`、`block`、`wrap`、`nowrap`、`nomemory`） | 実験的・非標準（[Open UI の scoped-focusgroup](https://open-ui.org/components/scoped-focusgroup.explainer/)） |
| v5.0.0 | `focusgroupstart` | 真偽 | 実験的・非標準（同上） |
| v5.0.0 | `ontouchstart` | イベントハンドラ | 標準（[Touch Events](https://www.w3.org/TR/touch-events/)） |
| v5.0.0 | `ontouchend` | イベントハンドラ | 標準 |
| v5.0.0 | `ontouchmove` | イベントハンドラ | 標準 |
| v5.0.0 | `ontouchcancel` | イベントハンドラ | 標準 |
| v5.7.0 | `customelementregistry` | 真偽 | 標準（[HTML Standard](https://html.spec.whatwg.org/multipage/custom-elements.html#the-customelementregistry-attribute)） |
| v5.7.0 | `part` | スペース区切りのトークン列 | 標準（[CSS Shadow Parts](https://drafts.csswg.org/css-shadow-1/#part-attr)） |
| v5.7.0 | `exportparts` | `part` の対応付けのカンマ区切り | 標準（[CSS Shadow Parts](https://drafts.csswg.org/css-shadow-1/#exportparts-attr)） |
| v5.7.0 | `virtualkeyboardpolicy` | `""` / `auto` / `manual` | 実験的（[VirtualKeyboard API](https://www.w3.org/TR/virtual-keyboard/#dom-elementcontenteditable-virtualkeyboardpolicy)） |
| v5.7.0 | `anchor` | 型なし | 実験的・非標準（[MDN](https://developer.mozilla.org/docs/Web/HTML/Reference/Global_attributes/anchor)。HTML Standard への PR は [whatwg/html#9144](https://github.com/whatwg/html/pull/9144)） |
| v5.7.0 | `containertiming` | 型なし | 実験的（[Container Timing](https://w3c.github.io/container-timing/#dom-htmlelement-containertiming)） |
| v5.7.0 | `containertimingignore` | 型なし | 実験的（[Container Timing](https://w3c.github.io/container-timing/#dom-htmlelement-containertimingignore)） |
| v5.7.0 | `drawable` | 型なし（v5.11.0 で真偽型にした） | 実験的・非標準（[WICG html-in-canvas](https://github.com/WICG/html-in-canvas#2-the-drawable-attribute)） |
| v5.10.0 | `onfencedtreeclick` | イベントハンドラ | 非標準（[WICG fenced-frame](https://wicg.github.io/fenced-frame/#onfencedtreeclick-header)） |
