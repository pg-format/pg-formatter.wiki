Basic Multilingual Plane: `0`〜`FFFF` 
* `0`〜`1F`: control characters
* `20`〜`D7FF`: characters
* `D800`〜`DBFF`: leading surrogate
* `DC00`〜`DFFF`: trailing surrogate
* `FEFF`: byte order mark

Specials
* `FFFD`: replacement character
* `FFFE`: noncharacter
* `FFFF`:　noncharacter

Supplementary planes: `10000`〜`10FFFF`

Ref.
* https://en.wikipedia.org/wiki/Specials_(Unicode_block)
* https://www.unicode.org/versions/Unicode15.1.0/
* https://vividcode.hatenablog.com/entry/unicode/surrogate-pair
* https://www.amazon.co.jp/exec/obidos/ASIN/477414164X/hnbka-22/
* https://cam-inc.co.jp/p/techblog/676704396486116393
* see also Scalar in JSON (RFC 7159)
* https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Regular_expressions/Character_escape
* https://jsprimer.net/basic/string-unicode/
* https://qiita.com/andota05/items/6e15a7bf3fd767ed2041
* https://qiita.com/YusukeHirao/items/2f0fb8d5bbb981101be0
* https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Lexical_grammar