# 結論(たぶん)

* .gitattributesでリポジトリ上の改行コードは統一されるが、autocrlfの設定を統一しないと自動生成コードの差分で問題が出る
* ローカルでの改行コードの統一が必要
  * すなわち**autocrlfの統一も必要**
* と思ったけど自動生成するときに元ファイルが存在したらそれに改行コードを合わせるという(面倒な)方法もできなくはないな

|リポジトリ|ローカル|.gitattributes|core.autocrlf|
|--|--|--|--|
|LF|LF|eol=lf|false/input|
|LF|CRLF|eol=lf(不要)|true|

## 問題になるケース

### autocrlf=false/input

* 自動出力系は明示的に改行コードをLFにする必要がある
  * WriteLineはダメ
  * T4？
* LFに対応していないもの
  * T4(.tt)？

### autocrlf=true

* リポジトリローカルで設定するとき、cloneの時点では反映できない
* 勝手に変換されたらマズイもの
  * WSL用のシェルスクリプト？
  * Docker on Windowsのファイル？
  * むしろこれらに.gitattributesを設定するべき？
    * binaryにしないといけないのかな。それも気持ち悪いな

## .gitattributesによる設定

* リポジトリの状態が設定とずれていると問題が出る
  * 差分が出る
  * reset(revert,破棄)で戻せない
  * ブランチ切り替えができない
  * `git add --renormalize .`で直せるっぽい
* 全員がautocrlf=trueであれば設定は不要
  * 紛れ込みを防ぐことはできる

## リポジトリをLF以外で統一

* autocrlfが使い物にならなくなる
