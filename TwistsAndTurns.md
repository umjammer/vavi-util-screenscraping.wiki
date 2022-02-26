# 紆余曲折

何かを簡単にしたいと思った場合ボトムアップな設計は良くないかもしれないと思った。

まず何も考えずにスクレイピングするプログラムを書いて、リファクタリングをし続けた結果

https://github.com/umjammer/vavi-util-screenscraping/blob/master/src/test/java/vavix/util/screenscrape/Scraper.java

```java
public interface Scraper<I, O> {
    O scrape(I source);
}
```

一番最後にできたインターフェースがこれ。できた時は「おぉ、やはり考えを突き詰めれば本当にシンプルなものに突き当たるんだ」と一瞬思ったんだが、よく見りゃ"入力を加工して出力する"という"プログラム"の定義を Java言語で書き直してるだけやんか！アホか...orz

恥ずかしいけど自戒のためにリポジトリに残しておく。

トップダウン的に

 * `URL` を指定して
 * その中身は `XPath` で指定して
 * `POJO` のリストでほしい

で、それ以外は何もしたくないと決め打ちすればおのずと[仕様](https://github.com/umjammer/vavi-util-screenscraping)が出てきた。
