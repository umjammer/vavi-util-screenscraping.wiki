# Annotation -> inject -> POJO

  Followings might be generalized.

 * [javax.persistence](http://ja.wikipedia.org/wiki/Java_Persistence_API)
 * [CLI](https://github.com/umjammer/klab-commons-cli/)
 * [CSV](https://github.com/umjammer/klab-commons-csv/)
 * [Properties](https://github.com/umjammer/vavi-commons/tree/master/src/main/java/vavi/util/properties/annotation)

 * [Rest](https://github.com/umjammer/vavi-util-screenscraping/tree/master/src/main/java/vavi/net/rest)
 * [WebQuery](https://github.com/umjammer/vavi-util-screenscraping/tree/master/src/test/java/vavi/net/webquery)

 * [UPnP](https://github.com/umjammer/cyberlink4java2/)

 * Regex

```java
@Regex("(.+)://(.+)/(.+)")
class Foo {
  @Group(1)
  String scheme;
  @Group(2)
  String host;
  @Group(3)
  String path;
}

public static void main(String[] args) {
    Regex.Util.bind("https://foo.com/bar", new Foo());
        :
```