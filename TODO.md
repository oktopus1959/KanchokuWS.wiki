## キー割り当て
- [ ] <span style="color: lightpink">CapsLockキーへの対応</span>
- [ ] 「ひらがな」などの特殊キーへの機能割り当て
- [ ] カーソル移動へのCtrlキーの割り当て

## テーブルファイル
- [ ] <span style="color: cyan">(次版) </span><span style="color: lightpink">-*>-n>{ } で、第1打健による文字分散を定義できるようにする</span>

## 打鍵ヘルプ
- [ ] <span style="color: cyan">(次版)</span>ローマ字あるいは平仮名から打鍵ヘルプを出せる
    - [x] <span style="color: gray">常用漢字表(漢字と音・訓)、漢字出現頻度表は用意済み</span>
    - [ ] たとえば、Shiftキーを押しながらローマ字を入力すると、その読みを持つ漢字の打鍵ヘルプが表示されるなど
    - [ ] 同じ第1打鍵位置で複数の文字がある場合は背景色を黄色かなにかにする
    - [ ] 第2打鍵位置の背景色をlightpink か何かにする

## 通常鍵盤
- [ ] <span style="color: cyan">(次版) </span>機能標識文字の色を変えられる (オリジナル漢直では青緑系の色になっている。lightseagreenか)

## 縦列鍵盤
- [ ] <span style="color: cyan">(次版) </span>優先順位の並べ替えをやる ⇒ デフォルト(左人、右人、左中、右中)も用意するが、設定で変えられるようにする

## 履歴検索
- [ ] <span style="color: lightpink">自動履歴検索候補の表示数の上限設定</span>

## 辞書
 - [ ] <span style="color: cyan">(次版) </span>「辞書内容を保存して再起動」時に、読み込み時のタイムスタンプと比較してファイルのそれが新しかったら警告する

### ミニ編集バッファ
- [ ]  <span style="color: cyan">(次版)</span>上部出力領域を編集バッファ(として振る舞っている)のように使えるようにする。

具体的には、
  - ← や → で縦線( | )を移動する
  - ^D や ^H や BackSpace や Delete で OutputStack の文字の削除をする
  - 縦線の位置を基準として履歴検索などを行う

- [ ] <span style="color: cyan">(次版)</span>「?文字列」をコピペすることで漢索窓と連携

### 文字送出
- [ ] <span style="color: cyan">(次版)</span>SendInputを使った文字列送出