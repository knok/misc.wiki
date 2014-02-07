# -wオプションの問題

* Text::Kakasiのテストに失敗する
* 原因は-wオプション時に最初に空白(separator)が余計に表示される

```
2002-10-26  Hajime BABA  <baba.hajime@nifty.com>

       * src/{kakasi.c,kakasi.h,kanjiio.c}: Newly added -S option
       for mutable separator (with -w or -s option).
```

* http://cvs.namazu.org/Development/kakasi/ChangeLog?r1=1.67&r2=1.68
* http://cvs.namazu.org/Development/kakasi/src/kanjiio.c?r1=1.7&r2=1.8

* 挙動の鍵を握る変数 separator_out
  * 初期値は0
  * セパレータ文字を出力すると1が代入される
  * 出力文字が空白でない場合セパレータ文字を出力し、separator_outに1が代入される
  * 2の時の挙動について
    * terminate_doneの値によって変化
* ポイントはH2H
  * 比較
    * old: H2Hの中でseparator_outをいじる箇所がそもそもない
    * sep: H2Hのコードを短くしようとしてバグが入り込んだ模様



