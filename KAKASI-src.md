# -wオプションの問題

* Text::Kakasiのテストに失敗する
* 原因は-wオプション時に最初に空白(separator)が余計に表示される

```
2002-10-26  Hajime BABA  <baba.hajime@nifty.com>

       * src/{kakasi.c,kakasi.h,kanjiio.c}: Newly added -S option
       for mutable separator (with -w or -s option).
```
