# WordType 列挙型
しりとりバトルの単語における、タイプを表します。

## 定義
```csharp
public enum WordType;
``` 

## フィールド
|値|メンバー名|表すタイプ|
|--|--|--|
|0|`Empty`|無属性あるいは無効|
|1|`Normal`|ノーマル|
|2|`Animal`|動物|
|3|`Plant`|植物|
|4|`Place`|地名|
|5|`Emote`|感情|
|6|`Art`|芸術|
|7|`Food`|食べ物|
|8|`Violence`|暴力|
|9|`Health`|医療|
|10|`Body`|人体|
|11|`Mech`|機械|
|12|`Science`|科学|
|13|`Time`|時間|
|14|`Person`|人物|
|15|`Work`|工作|
|16|`Cloth`|服飾|
|17|`Society`|社会|
|18|`Play`|遊び|
|19|`Bug`|虫|
|20|`Math`|数学|
|21|`Insult`|暴言|
|22|`Religion`|宗教|
|23|`Sports`|スポーツ|
|24|`Weather`|天気|
|25|`Tale`|物語|

## 拡張メソッド
### StringToType(String)
引数の文字列を、それに対応する`WordType`型のインスタンスに変換します。
```csharp
public static WordType StringToType(this string symbol);
```
メソッドのエイリアスは`\s2t`です。
> [!NOTE]
> StringToTypeメソッドの引数は、`"ノーマル"`、`"暴言"`など、しりとりバトルにおいて有効なタイプ名を示す文字列である必要があります。
### TypeToString(WordType)
引数の`WordType`型インスタンスを、文字列形式に変換します。
```csharp
public static string TypeToString(this WordType type);
``` 
メソッドのエイリアスは`\t2s`です。
### AbilityToString(WordType)
引数の`WordType`型インスタンスを特性として解釈し、それに対応する文字列形式に変換します。
```csharp
public static string AbilityToString(this WordType type);
```
### CharToType(Char)
引数の文字を、`WordType`型のインスタンスに変換します。
```csharp
public static WordType CharToType(this char symbol);
``` 
メソッドのエイリアスは`\c2t`です。
### TypeToChar(WordType)
引数の`WordType`型インスタンスを、タイプ名コードに変換します。
```csharp
public static char TypeToChar(this WordType type);
```
メソッドのエイリアスは`\t2c`です。