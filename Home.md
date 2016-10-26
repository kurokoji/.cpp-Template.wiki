## 解説

`template` ディレクトリにある`template.cpp` の解説をします．([これ](https://github.com/kurokoji/.cpp-Template/blob/master/template/template.cpp))   
C++をやったことのない人は予め[これ](http://www.slideshare.net/natrium11321/c-15437810)を見て問題を解いてみましょう．  
またこのページは競プロだけでなくC++の勉強にも多少なると思います．(ぼくは初心者なので間違い等あれば指摘お願いします)

## 目次

<!-- TOC -->

- [解説](#解説)
- [目次](#目次)
- [`#include <bits/stdc++.h>`](#include-bitsstdch)
- [`using namespace std;`](#using-namespace-std)
- [`struct Fast{}`](#struct-fast)
    - [`std::scanf() std::printf()`](#stdscanf-stdprintf)
    - [`std::cin std::cout`](#stdcin-stdcout)
- [/* short */](#-short-)
- [/* REPmacro */](#-repmacro-)
- [/* debug */](#-debug-)
- [/* alias */](#-alias-)
- [/* const */](#-const-)
- [/* func */](#-func-)
    - [`inline`](#inline)
    - [`template <typename(class) T>`](#template-typenameclass-t)
- [`#define int long long`](#define-int-long-long)
- [`signed main(){}`](#signed-main)
- [参考文献](#参考文献)
- [参考にするといいよ文献](#参考文献)

<!-- /TOC -->

## `#include <bits/stdc++.h>`

(ここは沖縄高専生向け)
__※bcpadを使っている皆さんはbccというコンパイラを使ってるのでこいつは使えません．gccを導入しましょう．
手軽にgccを導入するならbcpadでgccを使えるようにするorisano先輩の[バッチファイル](https://github.com/orisano/orisano.github.io/blob/master/setup_gcpad.bat)を使うか，Linux環境を仮想的に使えるcygwinやBash_on_Ubuntu_on_Windowsを使いましょう．__

gccというコンパイラでは`bits/stdc++.h` というヘッダを`include` すると，標準ライブラリをこれ一つで`include` 出来るので，わざわざ`algorithm` だとか`vector` だとかを書かなくて良いので競プロでは非常に楽です．
また，基本的にオンラインジャッジ(AOJやAtcoder等)ではgccが使われているので，`bits/stdc++.h` を`include` 出来ます．

## `using namespace std;`

`namespace` というのは名前空間のことで，簡単に言えば関数や`class` よりも大きい括りです．
みなさんが普段，競技プログラミングで使う  

`cin`  
`cout`  
`vector<T>`  
`string`  

などの標準ライブラリはC++で全て`std` という名前空間に包括されています．
なので普通は，これらを使用するときは

`std::cin`  
`std::cout`  
`std::vector<T>`  
`std::string`  

のように __スコープ解決演算子 (`::`)__ を使わなければなりません．

競プロではそれをつけるのが割りと面倒くさいです．
そこで`using namespace std;` をすることで「俺は`std` 名前空間を使うからな～」と宣言しているわけです．

そうすることで`std::` をつける必要がなくなります．
ただし，これには問題があり開発等では自分で名前空間を作るときがあって，もしもその名前空間のなかに`std` と同じクラス名などがあると名前の衝突が起こり，大変なことになります．
``` cpp
// test.cpp
#include <iostream>
#include <algorithm>

namespace shinobu {
  // 小さいほうを返す関数
  int min(int a, int b) {
    cout << "shinobu" << endl;
    return a < b ? a : b;
  }
} // namespace Shinobu

using namespace std;
using namespace shinobu;

int main()
{
  int a, b;
  cin >> a >> b;
  cout << min(a, b) << endl;

  return 0;
}
```

実行結果
```
$ g++ test.cpp
$ ./a.exe
3 4
shinobu
3
```

このコードでは`shinobu::min()` と`std::min()` が衝突してしまいます．今回は一番最後に`using namespace` した`shinobu` のほうが適用されているみたいです．

このようなことが起きるので， __開発では__ `using namespace` を使わないことが推奨されています．
(今回の解説では取り敢えず`std::` をつけようと思います)

## `struct Fast{}`

この中身の
`std::cin.tie(0)` と `ios::sync_with_stdio(false)` が重要です．
実は`std::cin` や `std::cout` は遅いです．これが原因でTLE(時間超過)で通らないときがあるのでそれに対応する必要があります．
### `std::scanf() std::printf()`

大抵はこれでいいと思います．

### `std::cin std::cout`

世の中には`std::scanf()` や `std::printf()` は[フォーマット指定子](http://www.k-cube.co.jp/wakaba/server/format.html)使わないといけないし面倒だよぉ...  
`std::cin` 使いたいよぉ...ふぇぇ(>_<) という人もいます．

`std::string`などは`std::scanf()` で入力出来ないので，`std::cin` を使う必要があります．

`std::cin.tie(0)` と`ios::sync_with_stdio(false)` を実行すると高速に入出力が可能になります．詳しくは[ここ](http://tatanaideyo.hatenablog.com/entry/2014/10/24/214714)．  
また，ぼくのテンプレでは構造体のコンストラクタを呼び出して実行していますが，`main` の中で実行しても全く問題ありません．(ただ単に`main` にあると見づらいというだけ)
``` cpp
int main()
{
  cin.tie(0);
  ios::sync_with_stdio(false);
  ...
}
```

ただし，`cin.tie(0)` と `ios::sync_with_stdio(false)` を使うときは`std::scanf()` と `std::printf()` を使わないようにしましょう．(バグることがあるらしいが自分でもよく分かっていないので誰か教えてください)

## /* short */

`push_back` を`pb` として置き換えたり，`mp` を`make_pair` と置き換えたり，よく使うやつを短くしています．

`#define 置き換え後 置き換え前`

## /* REPmacro */

競技プログラミングのテンプレでよく見ると思います．

例えば`REP(i, n)` は`for (int i = 0; i < n; ++i)` を短くしたやつです．
メリットはすご～く短く書けることや

``` cpp
for (int i = 0; i < n; ++i) {
  for (int j = 0; j < n; ++i) /* <- !!!! */ {
  }
}
```

のような典型的なミスを未然に防ぐことが出来ます．

`#define REP(i, n) for (int i = 0; i < (n); ++i)`  
`#define REPS(i, n) for (int i = (a); i < (n); ++i)`


のように書きます．好みの問題ですが`rep(i, n)` みたいに小文字でやる人もいます．

``` cpp
REP(i, n) {
  REP(j, n) {
    ...
  }
}
```

## /* debug */

デバッグ用のマクロです．
`__LINE__`というのはコンパイラに定義されているマクロです．こいつは `__LINE__` が書かれている行番号になります．
デバッグをするとき，どの時点でのデバッグプリントだろう... と迷うことがあるので使うと良いと思います．

## /* alias */

aliasは「別名」という意味があります．その名の通り，型名に別名をつけることが出来ます．

C++11より前では`typedef` を使いましょう．
```cpp 
typedef 元の型名 新しい型名
````

C++11以降では`using` を使って型に別名をつけることが出来ます．
``` cpp 
using 新しい型名 = 元の型名
```

`#define` でも同じことが出来ますが，`#define` はコンパイラがコンパイルするときに「こいつはこいつに置き換えるぞ」とやるので，デバッガを使うときに検知してくれないなどの問題があります．

ちなみにすでに存在する型には置き換えることは出来ません．
しかし，後述する`#define int long long` のようにすると置き換えが可能です．(`int` を `long long`に置き換えている)

## /* const */

定数です．最初に代入した値から変えることができません．
`const int MOD = 1e9 + 7` などよく使うものを予め書いておくと良いです．(`1e9`は10^9の意)

```cpp 
const 型名 変数名 = ???
```

## /* func */

よく使う関数を書いています．
### `inline`

関数を呼ぶのにも時間が掛かります．しかし，その呼ぶ時間も短くしたいな，というときがあります．そこで使うのがインライン関数です．
使い方は関数の戻り値の型に`inline` を加えるだけです．
習慣上，型の前に書きますが先頭である必要はないです．

``` cpp
inline 戻り値の型 関数名(..., ...){}
```

### `template <typename(class) T>`

処理は同じだけど型が違う，といった場合に使えるのがテンプレート関数です．
自動的に型を判別して，その後の関数を処理してくれます．
使い方は関数の前に`template <typename(class) T>`をつけます．その後，関数には自動で判別した型を使うことができます(ここでは`T`)
ちなみに`T` の前にある`typename` と`class` はどちらを使っても構いません．

ぼくのテンプレにある  
``` cpp
template <typename T>
void print(std::vector<T>& v, std::string s = " ") {}
```

は`std::string`型の区切り文字で配列を一つずつ出力していくものです．  
わざわざ`for` 文を書かなくて済むので楽です．

``` cpp
template <typename T>
戻り値の型(Tも使える) 関数名(..., ...){}
```

## `#define int long long`

`int` 型でオーバーフローするじゃん... というときに便利なのがこれ．いちいち`long long` に手動で書き換える必要がなくなります．
先程の`typedef` や`using` ではすでに存在する型では置き換えが不可能ですが，`#define` は __文字列を置き換える__ というような動きをするのでこのように置き換えが可能になります．

ちなみに`long long`型というのは64bit整数型(`int`は32bit)でめっちゃデカイ数が扱えます．

ただ，これには罠があって  
![wanna day](http://i.imgur.com/5TpHKGa.jpg, "待て あわてるな これは#define int long longの罠だ")

`main` 関数の戻り値の型である`int` も置き換わってしまい，コンパイルエラーになってしまいます．

## `signed main(){}`

上記を解決するには`int` と同じ型である`signed` を使えば良いです．
`int` は符号付き整数型の`signed int` であり`int` を省略して`signed` と書けます．

## 参考文献

[using namespace std;の是非](http://www.geocities.jp/bleis_tift/cpp/badstd.html)  
[ロベールのC＋＋教室 - 第50章 異姓同名](http://www7b.biglobe.ne.jp/~robe/cpphtml/html02/cpp02050.html)  
[ロベールのC＋＋教室 - 第36章 特注の鋳型](http://www7b.biglobe.ne.jp/~robe/cpphtml/html02/cpp02036.html)  
[ロベールのC＋＋教室 - 第66章 インライン関数](http://www7b.biglobe.ne.jp/~robe/cpphtml/html01/cpp01066.html)  
[C++の標準ライブラリを一行で一括でインクルードする - Qiita](http://qiita.com/berlysia/items/6368ebe5d033e3ace43b)  
[華麗なるC++テクニック!(灘校パソコン研究部2012年部誌文化祭号より)](http://www.npca.jp/works/magazine/#2012)

## 参考にするといいよ文献

競プロ特有の書き方とかが書いてあるはずです(多分)  
[競技プログラミング for beginners! ～C++実装テク編～ - 西から昇って東に沈むアレ](http://yumai6.hatenablog.com/entry/2015/12/21/222930)  
[kyoupro_on_cpp.md · GitHub - Gist](https://gist.github.com/rigibun/7905920)