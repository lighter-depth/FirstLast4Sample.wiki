# SBFirstLast4 手動クエリ

## 基本的な構文
次のコマンドは、有効なクエリの一例です。
```csharp
@TW.Where(w => w.\c($C) && w.Start == 'あ').Select(w => \$("{0} Length: {1}", w.Name, w.Name.Length))
```
出力:
```
{ あむろなみえ Length: 6, あか Length: 2, あんてぃーく Length: 6, あれんじ Length: 4, あーつ Length: 3, あいのて Length: 4, あーてぃすと Length: 6, あーと Length: 3, あると Length: 3, あば Length: 2, あんり Length: 3, あーがいる Length: 5, あんさんぶる Length: 6, あいいろ Length: 4 }
```
--------------------
有効なコマンドは、必ず以下の二要素を含まなければなりません。
- 辞書セレクタ
- メソッド チェーン

**辞書セレクタ**を用いてクエリの対象となる辞書を指定し、**メソッド チェーン**を用いて具体的な操作を指定します。  
```csharp
// コマンドの例
@NN.Where(n => n.FirstChar == 'あ').Select(n => n.LastChar)

// 辞書セレクタ部
@NN

// メソッド チェーン部
.Where(n => n.FirstChar == 'あ').Select(n => n.LastChar)
```
<br>

## 辞書セレクタ
**辞書セレクタ**は、クエリのソースとなるオブジェクトを示す特殊なリテラルです。  
以下の文法により表現されます。
```antlr
dictionary_selector
 : selector_symbol dictionary_code
 ;
selector_symbol
 : '@'
 ;
dictionary_code
 : 'NN' | 'NW' | 'TN' | 'TW' | 'PN' | 'PW' | '8X' | '6X' | 'D4' | '4X' | 'SO' 
 ;
```
**辞書コード**は、ソースの識別に用いられる一意なコードであり、二文字のアルファベットにより示されます。  
辞書コードの完全な一覧は以下の通りです。
|  辞書コード名  |  型  |     備考     |
| -- | ------------- | ------- |
| NN | `List<string>`        | 無属性単語を扱う標準の辞書です。|
| NW | `Word[]`              | 無属性単語を扱う`Word`型辞書です。|
| TN | `string[]`            | 有属性単語の`Name`プロパティを扱う`string`型辞書です。|
| TW | `List<Word>`          | 有属性単語を扱う標準の辞書です。|
| PN | `string[]`            | すべての単語の`Name`プロパティを含む統合辞書です。|
| PW | `Word[]`              | すべての単語を扱う標準の統合辞書です。|
| 8X | `string[]`            | ８倍弱点の存在する単語の`Name`プロパティを扱う`string`型辞書です。|
| 6X | `string[]`            | ６倍弱点の存在する単語の`Name`プロパティを扱う`string`型辞書です。|
| D4 | `string[]`            | ４注単語の存在する単語の`Name`プロパティを扱う`string`型辞書です。|
| 4X | `string[]`            | ４倍弱点の存在する単語の`Name`プロパティを扱う`string`型辞書です。|
| SO | `IEnumerable<object>` | オブジェクト辞書のシングルトンです。|
<br>

> [!WARNING]
> `string`型の要素を持つ辞書は、タイプに関する情報(`Word.Type1`, `Word.Type2` およびすべての関連プロパティ)を完全に消失します。  
> **タイプを伴った操作を行う場合には、必ず`List<Word>`型あるいは`Word[]`型の辞書を用いてください。**
<br>

辞書セレクタの指定を行わないコマンドや、無効な辞書セレクタを含むコマンドは、自動的に`SO`辞書上のクエリへと変換されます。
<br>

## メソッド チェーン
**メソッド チェーン**は、ソースに対する具体的なクエリ操作を表す、特殊な構文です。   
以下の文法により表現されます。
```antlr
method_chain
 : dictionary_selector method_call+
 ;
method_call
 : '.' method_name '(' args? ')'
 ;
args
 : expr (',' expr)*
 ;
```
<br>

メソッド チェーンの構文中で使用可能なメソッドを**クエリ演算子**と呼びます。  
クエリ演算子の一覧は次の通りです。  
<br>
<details>
 <summary>使用可能なメソッド一覧（折り畳み）</summary>
 <div>
  
- [All&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Boolean>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.all?view=net-7.0#system-linq-enumerable-all-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-boolean))))
- [Any&lt;TSource&gt;(IEnumerable&lt;TSource&gt;)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.any?view=net-7.0#system-linq-enumerable-any-1(system-collections-generic-ienumerable((-0))))
- [Any&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Boolean>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.any?view=net-7.0#system-linq-enumerable-any-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-boolean))))
- [Average&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Decimal>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.average?view=net-7.0#system-linq-enumerable-average-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-decimal))))
- [Average&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Double>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.average?view=net-7.0#system-linq-enumerable-average-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-double))))
- [Average&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Int32>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.average?view=net-7.0#system-linq-enumerable-average-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-int32))))
- [Average&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Int64>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.average?view=net-7.0#system-linq-enumerable-average-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-int64))))
- [Average&lt;TSource&st;(IEnumerable&lt;TSource&gt;, Func<TSource,Single>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.average?view=net-7.0#system-linq-enumerable-average-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-single))))
- [Concat&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, IEnumerable&lt;TSource&gt;)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.concat?view=net-7.0#system-linq-enumerable-concat-1(system-collections-generic-ienumerable((-0))-system-collections-generic-ienumerable((-0))))
- [Contains&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, TSource)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.contains?view=net-7.0#system-linq-enumerable-contains-1(system-collections-generic-ienumerable((-0))-0))
- [Count&lt;TSource&gt;(IEnumerable&lt;TSource&gt;)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.count?view=net-7.0#system-linq-enumerable-count-1(system-collections-generic-ienumerable((-0))))
- [Count&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Boolean>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.count?view=net-7.0#system-linq-enumerable-count-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-boolean))))
- [DefaultIfEmpty&lt;TSource&gt;(IEnumerable&lt;TSource&gt;)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.defaultifempty?view=net-7.0#system-linq-enumerable-defaultifempty-1(system-collections-generic-ienumerable((-0))))
- [DefaultIfEmpty&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, TSource)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.defaultifempty?view=net-7.0#system-linq-enumerable-defaultifempty-1(system-collections-generic-ienumerable((-0))-0))
- [Distinct&lt;TSource&gt;(IEnumerable&lt;TSource&gt;)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.distinct?view=net-7.0#system-linq-enumerable-distinct-1(system-collections-generic-ienumerable((-0))))
- [Except&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, IEnumerable<TSource>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.except?view=net-7.0#system-linq-enumerable-except-1(system-collections-generic-ienumerable((-0))-system-collections-generic-ienumerable((-0))))
- [First&lt;TSource&gt;(IEnumerable&lt;TSource&gt;)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.first?view=net-7.0#system-linq-enumerable-first-1(system-collections-generic-ienumerable((-0))))
- [First&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Boolean>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.first?view=net-7.0#system-linq-enumerable-first-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-boolean))))
- [FirstOrDefault&lt;TSource&gt;(IEnumerable&lt;TSource&gt;)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.firstordefault?view=net-7.0#system-linq-enumerable-firstordefault-1(system-collections-generic-ienumerable((-0))))
- [FirstOrDefault&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Boolean>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.firstordefault?view=net-7.0#system-linq-enumerable-firstordefault-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-boolean))))
- [GroupBy<TSource,TKey,TElement>(IEnumerable&lt;TSource&gt;, Func<TSource,TKey>, Func<TSource,TElement>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.groupby?view=net-7.0#system-linq-enumerable-groupby-3(system-collections-generic-ienumerable((-0))-system-func((-0-1))-system-func((-0-2))))
- [GroupBy<TSource,TKey>(IEnumerable&lt;TSource&gt;, Func<TSource,TKey>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.groupby?view=net-7.0#system-linq-enumerable-groupby-2(system-collections-generic-ienumerable((-0))-system-func((-0-1))))
- [Intersect&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, IEnumerable&lt;TSource&gt;)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.intersect?view=net-7.0#system-linq-enumerable-intersect-1(system-collections-generic-ienumerable((-0))-system-collections-generic-ienumerable((-0))))
- [Last&lt;TSource&gt;(IEnumerable&lt;TSource&gt;)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.last?view=net-7.0#system-linq-enumerable-last-1(system-collections-generic-ienumerable((-0))))
- [Last&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Boolean>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.last?view=net-7.0#system-linq-enumerable-last-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-boolean))))
- [LastOrDefault&lt;TSource&gt;(IEnumerable&lt;TSource&gt;)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.lastordefault?view=net-7.0#system-linq-enumerable-lastordefault-1(system-collections-generic-ienumerable((-0))))
- [LastOrDefault&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Boolean>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.lastordefault?view=net-7.0#system-linq-enumerable-lastordefault-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-boolean))))
- [LongCount&lt;TSource&gt;(IEnumerable&lt;TSource&gt;)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.longcount?view=net-7.0#system-linq-enumerable-longcount-1(system-collections-generic-ienumerable((-0))))
- [LongCount&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Boolean>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.longcount?view=net-7.0#system-linq-enumerable-longcount-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-boolean))))
- [Max<TSource,TResult>(IEnumerable&lt;TSource&gt;, Func<TSource,TResult>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.max?view=net-7.0#system-linq-enumerable-max-2(system-collections-generic-ienumerable((-0))-system-func((-0-1))))
- [Max&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Decimal>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.max?view=net-7.0#system-linq-enumerable-max-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-decimal))))
- [Max&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Double>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.max?view=net-7.0#system-linq-enumerable-max-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-double))))
- [Max&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Int32>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.max?view=net-7.0#system-linq-enumerable-max-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-int32))))
- [Max&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Int64>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.max?view=net-7.0#system-linq-enumerable-max-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-int64))))
- [Max&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Single>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.max?view=net-7.0#system-linq-enumerable-max-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-single))))
- [Min<TSource,TResult>(IEnumerable&lt;TSource&gt;, Func<TSource,TResult>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.min?view=net-7.0#system-linq-enumerable-min-2(system-collections-generic-ienumerable((-0))-system-func((-0-1))))
- [Min&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Decimal>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.min?view=net-7.0#system-linq-enumerable-min-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-decimal))))
- [Min&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Double>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.min?view=net-7.0#system-linq-enumerable-min-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-double))))
- [Min&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Int32>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.min?view=net-7.0#system-linq-enumerable-min-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-int32))))
- [Min&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Int64>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.min?view=net-7.0#system-linq-enumerable-min-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-int64))))
- [Min&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Single>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.min?view=net-7.0#system-linq-enumerable-min-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-single))))
- [OrderBy<TSource,TKey>(IEnumerable&lt;TSource&gt;, Func<TSource,TKey>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.orderby?view=net-7.0#system-linq-enumerable-orderby-2(system-collections-generic-ienumerable((-0))-system-func((-0-1))))
- [OrderByDescending<TSource,TKey>(IEnumerable&lt;TSource&gt;, Func<TSource,TKey>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.orderbydescending?view=net-7.0#system-linq-enumerable-orderbydescending-2(system-collections-generic-ienumerable((-0))-system-func((-0-1))))
- [Select<TSource,TResult>(IEnumerable&lt;TSource&gt;, Func<TSource,TResult>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.select?view=net-7.0#system-linq-enumerable-select-2(system-collections-generic-ienumerable((-0))-system-func((-0-1))))
- [SelectMany<TSource,TResult>(IEnumerable&lt;TSource&gt;, Func<TSource,IEnumerable&lt;TResult&gt;>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.selectmany?view=net-7.0#system-linq-enumerable-selectmany-2(system-collections-generic-ienumerable((-0))-system-func((-0-system-collections-generic-ienumerable((-1))))))
- [Single&lt;TSource&gt;(IEnumerable&lt;TSource&gt;)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.single?view=net-7.0#system-linq-enumerable-single-1(system-collections-generic-ienumerable((-0))))
- [Single&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Boolean>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.single?view=net-7.0#system-linq-enumerable-single-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-boolean))))
- [SingleOrDefault&lt;TSource&gt;(IEnumerable&lt;TSource&gt;)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.singleordefault?view=net-7.0#system-linq-enumerable-singleordefault-1(system-collections-generic-ienumerable((-0))))
- [SingleOrDefault&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Boolean>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.singleordefault?view=net-7.0#system-linq-enumerable-singleordefault-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-boolean))))
- [Skip&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Int32)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.skip?view=net-7.0#system-linq-enumerable-skip-1(system-collections-generic-ienumerable((-0))-system-int32))
- [SkipWhile&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Boolean>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.skipwhile?view=net-7.0#system-linq-enumerable-skipwhile-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-boolean))))
- [Sum&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Decimal>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.sum?view=net-7.0#system-linq-enumerable-sum-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-decimal))))
- [Sum&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Double>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.sum?view=net-7.0#system-linq-enumerable-sum-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-double))))
- [Sum&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Int32>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.sum?view=net-7.0#system-linq-enumerable-sum-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-int32))))
- [Sum&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Int64>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.sum?view=net-7.0#system-linq-enumerable-sum-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-int64))))
- [Sum&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Single>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.sum?view=net-7.0#system-linq-enumerable-sum-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-single))))
- [Take&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Int32)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.take?view=net-7.0#system-linq-enumerable-take-1(system-collections-generic-ienumerable((-0))-system-int32))
- [TakeWhile&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Boolean>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.takewhile?view=net-7.0#system-linq-enumerable-takewhile-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-boolean))))
- [ThenBy<TSource,TKey>(IOrderedEnumerable&lt;TSource&gt;, Func<TSource,TKey>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.thenby?view=net-7.0#system-linq-enumerable-thenby-2(system-linq-iorderedenumerable((-0))-system-func((-0-1))))
- [ThenByDescending<TSource,TKey>(IOrderedEnumerable&lt;TSource&gt;, Func<TSource,TKey>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.thenbydescending?view=net-7.0#system-linq-enumerable-thenbydescending-2(system-linq-iorderedenumerable((-0))-system-func((-0-1))))
- [ToArray&lt;TSource&gt;(IEnumerable&lt;TSource&gt;)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.toarray?view=net-7.0#system-linq-enumerable-toarray-1(system-collections-generic-ienumerable((-0))))
- [ToList&lt;TSource&gt;(IEnumerable&lt;TSource&gt;)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.tolist?view=net-7.0#system-linq-enumerable-tolist-1(system-collections-generic-ienumerable((-0))))
- [Union&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, IEnumerable&lt;TSource&gt;)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.union?view=net-7.0#system-linq-enumerable-union-1(system-collections-generic-ienumerable((-0))-system-collections-generic-ienumerable((-0))))
- [Where&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, Func<TSource,Boolean>)](https://learn.microsoft.com/ja-jp/dotnet/api/system.linq.enumerable.where?view=net-7.0#system-linq-enumerable-where-1(system-collections-generic-ienumerable((-0))-system-func((-0-system-boolean))))
 
</div>
</details>
<br>
<br>

### クエリ内部
クエリ内部では、簡易的な文法を用いた、引数の指定を行うことが可能です。  
使用可能な文法は以下の通りです。
- リテラル
- `it` キーワード
- メンバーアクセス（`x.member`, `x.method(args)`）
- インデクサー（`x[index]`）
- クラス メンバーアクセス（`T.member`, `T.method(args)`）
- ポストコール (`..`)
- ポストコール オブジェクト
- 算術否定演算子（`-`）
- 算術二項演算子（`+`, `-`, `*`, `/`, `%`）
- 論理演算子（`!`, `&&`, `||`）
- 比較演算子（`==`, `!=`, `>`, `<`, `>=`, `<=`）
- ビットAND演算子（`&`）
- ビットOR演算子（`|`）
- キャスト演算子（`T(x)`）
- `in`演算子
- 三項演算子（`?:`）
- ヌル合体演算子（`??`）
- `typeof`演算子
- `procof`演算子
- ラムダ演算子（`=>`）
- 変数参照（`&x`, `^x`）
- インクリメント、デクリメント

#### 集合クエリ内部
以下のクエリ演算子内部では、通常のクエリ内部の機能に加えて、クエリ演算子の使用も可能です。

- Concat&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, IEnumerable&lt;TSource&gt;)
- Except&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, IEnumerable&lt;TSource&gt;)
- Intersect&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, IEnumerable&lt;TSource&gt;)
- Union&lt;TSource&gt;(IEnumerable&lt;TSource&gt;, IEnumerable&lt;TSource&gt;)

### クエリ外部
メソッド チェーンの外部(トップ レベル)では、クエリ内部に加えて以下の機能を利用することができます。

- クエリ演算子
- 辞書セレクタ
- プリプロセッサ ディレクティブ
- 広域変数の操作
- プロシージャの削除
- データ型の宣言

ただし、以下の機能は利用できない場合があります。
- ラムダ演算子
- `in`演算子

## 実行環境と文脈
手動クエリにおいて、入力の振る舞いは**実行環境**と**文脈**の二要素により決定されます。

### 実行環境
**実行環境**とは、入力が実際に行われる媒体を表し、**スクリプト実行**および**モジュール**の二種類が存在します。  
ブラウザ、初期化子および静的初期化子中の入力はスクリプト 実行環境として扱われます。一方、モジュールおよびインライン モジュール中の入力はモジュール 実行環境として扱われます。  
実行環境による差異は次の通りです。
||ス&#x200d;ク&#x200d;リ&#x200d;プ&#x200d;ト&#x200d;実&#x200d;行|モ&#x200d;ジ&#x200d;ュ&#x200d;ー&#x200d;ル|
|--|--|--|
|クエリ実行|〇|×|
|条件コンパイル|×|〇|
|シンボルの存在|〇|×|
|一時マクロ|×|〇|
|ユーザー定義シンボル|〇|×|
|表示|〇|×|
|クリア|〇|×|
|モジュール操作|〇|×|
|プラグマ|〇|×|
|変数定義|〇|×|
|`record`文|〇|×|
|`delete`文|〇|×|
|依存モジュール|×|〇|
|インライン モジュール|〇|×|
|匿名プロシージャ|〇|×|
|初期化子|×|〇|
|静的初期化子|×|〇|
|既定の文脈|`.script`|`.module`|

### 文脈と文脈指定子
**文脈**を用いることで、実行環境に対し、具体的な入力の処理方法を指示することができます。  
文脈はスタック上で管理され、**文脈指定子**を用いることで現在の文脈を変更することができます。
```c
// スクリプト 文脈
.script

"Hello"
&x = 2

// プロシージャ 文脈
.proc
if(&x == null)
  return;
print(&x);

// 文脈の復帰
.end
```
文脈指定子および対応する文脈の一覧は次の通りです。

<html>
<table>
  <thead>
    <tr>
      <th>文脈指定子</th>
      <th>ス&#x200d;ク&#x200d;リ&#x200d;プ&#x200d;ト&#x200d;実&#x200d;行</th>
      <th>モ&#x200d;ジ&#x200d;ュ&#x200d;ー&#x200d;ル</th>
      <th>備考</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>.script</code></td>
      <td>スクリプト実行</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>.module</code></td>
      <td>インライン モジュール</td>
      <td>モジュール</td>
      <td></td>
    </tr>
    <tr>
      <td><code>.proc</code></td>
      <td>匿名プロシージャ</td>
      <td></td>
      <td>引数を指定しない場合</td>
    </tr>
    <tr>
      <td><code>.proc</code></td>
      <td colspan=2>プロシージャ</td>
      <td>引数を指定する場合</td>
    </tr>
    <tr>
      <td><code>.init</code></td>
      <td></td>
      <td>初期化子</td>
      <td></td>
    </tr>
    <tr>
      <td><code>.static</code></td>
      <td></td>
      <td>静的初期化子</td>
      <td></td>
    </tr>
    <tr>
      <td><code>.end</code></td>
      <td colspan=2>文脈の復帰</td>
      <td>スタック上の文脈を消費して、直前の文脈に復帰</td>
    </tr>
    <tr>
      <td><code>.end</code></td>
      <td colspan=2>実行環境の復帰</td>
      <td>イ&#x200d;ン&#x200d;ラ&#x200d;イ&#x200d;ン&#x200d;&nbsp;&#x200d;モ&#x200d;ジ&#x200d;ュ&#x200d;ー&#x200d;ルおよび初期化子中のみ</td>
    <tr>
      <td><code>.default</code></td>
      <td colspan=2>既定の文脈</td>
      <td>文脈スタックのクリア、実行環境に応じた既定の文脈へ切り替え</td>
    </tr>
    <tr>
      <td>※</td>
      <td colspan=2>実行中のプロシージャ</td>
      <td>明示的な指定は不可</td>
    </tr>
  </tbody>
</table>
</html>

#### 文脈の復帰
`.end`文脈指定子を用いることで、**文脈の復帰**を行うことができます。

```c
.script
&x = 1
.proc Foo!()
print(&x);

// 文脈の復帰 (.proc => .script)
.end
```
文脈の復帰を行なった場合、その直前の文脈に関する情報を完全に失います。

#### 実行環境の復帰
トップレベルで`.end`文脈指定子を用いることで、**実行環境の復帰**を行うことができます。
```c
.script

.module FOO
#define FOO "Foo"
.static
.proc Bar!()
print(FOO);

// 文脈の復帰 (.proc => .static)
.end

// 実行環境の復帰 (.static => .module)
.end

// 実行環境の復帰 (.module => .script)
.end
```
文脈の復帰を行なった場合と同様に、実行環境の復帰を行なった場合、その直前の実行環境に関する情報を完全に失います。

#### `.default`文脈指定子
`.default`文脈指定子を使用すると、現在の実行環境下の**文脈スタックを初期化**し、**既定の文脈**へ復帰することができます。
```c
module FOO;

.proc Foo!()
print("Foo");

// 文脈の初期化 (.proc => .module)
.default
```
実行環境を跨いだ文脈の初期化を行うことはできません。  
次の例では、`.default`文脈指定子を用いて`.init`文脈から`.module`文脈への復帰を試みていますが、実際には無効となり、文脈は変化しません。
```c
module Foo;
.init
.proc

// 文脈の初期化 (.proc => .init)
.default

// 無効 (.init => .init)
.default
```

## コメント
コマンド中、プリプロセッサ ディレクティブ中、モジュール定義中、およびプロシージャ定義中において、`//`から始まる文字列は**コメント**とみなされ、翻訳結果から除外されます。

```csharp
@D4W.Except(@4XW) // コメントの例

// コメントの範囲は行末まで @NN.Select(it.Deduce())

"文字列中の//記号は無効です"
```

## 改行の無視
行末のバックスラッシュ(`\`)は、**改行の無視**を指示します。
```c
@TW\
.Where(\c($D))\
.Where(\c($M))\
.Select(Name)

// 次のクエリと同値
// @TW.Where(\c($D)).Where(\c($M)).Select(Name)
```
行末のバックスラッシュを有効なシンボルとして含むマクロ、Ephemeral マクロ、およびシンボルを定義することはできません。

## プリプロセッサ ディレクティブ
あるコマンドにおいて、任意個の空白を除外した最初のトークンが`#`である場合、そのコマンドは**プリプロセッサ ディレクティブ**として扱われます。

### 条件付き翻訳
`#ifdef`, `#ifndef`, `#elifdef`, `#elifndef`, `#else` および `#endif`ディレクティブを使用することで、定義されているシンボルに応じた翻訳の条件付けを行うことが可能です。

```c
#ifdef FOO
// シンボル FOO が定義済みの場合にのみ実行
#elifdef BAR
// シンボル FOO が未定義で、シンボル BARが定義済みの場合にのみ実行
#else
// シンボル FOO およびシンボル BAR がともに未定義の場合にのみ実行
#endif
```

これらのディレクティブは、モジュール定義の文脈下でのみ有効です。

### シンボルの存在
スクリプト実行の文脈中において、`#ifdef`および`#ifndef`ディレクティブを使用することで、指定したシンボルが存在するかどうかを確認することができます。
```c
#ifdef SYMBOL_NAME

#ifndef SYMBOL_NAME
```
条件が真である場合は`TRUE`シンボルを、偽である場合は`FALSE`シンボルを出力します。

### 定義
`#define` および `#transient`ディレクティブを使用することで、シンボルあるいはマクロの定義を行うことができます。
#### シンボル定義
次のような構文を用いることで、**シンボルの定義**を行うことができます。
```c
#define SYMBOL_NAME
```
定義されたシンボルはモジュールに紐づいて解釈され、`#ifdef`ディレクティブなどで使用することができます。
#### マクロ定義(オブジェクト形式)
次のような構文を用いることで、**オブジェクト形式マクロ**の定義を行うことができます。
```c
#define MACRO_NAME MACRO_BODY
``` 
次の例では、`PI`という名前のマクロを定義し、それを計算に利用しています。
```c
#define PI 3.14

PI * 2 * 2 // 12.56
``` 
オブジェクト形式のマクロは、マクロ名をシンボル名として解釈します。
#### マクロ定義(関数形式)
次のような構文を用いることで、**関数形式マクロ**の定義を行うことができます。
```c
#define MACRO_NAME(arg1, arg2, …) MACRO_BODY
```
次の例では、`ADD`という名前のマクロを定義し、それを使用しています。
```c
#define ADD(X, Y) ((X) + (Y))

ADD(2, 3) // 5
ADD(2 * 2, 5 - 1) // 8
```
関数形式のマクロは、関数名をシンボルとします。上記の`ADD(X, Y)`の例では、シンボルは`ADD`です。

#### 一時マクロの定義
`#transient`ディレクティブを使用することにより、**一時マクロ**の定義を行うことができます。  
以下のコードは、一時マクロを定義し使用する例です。
```c
#transient __STARTSWITH__(X) @TW.Where(Start == 'X')

#define STARTA __STARTSWITH__(あ)
#define STARTNU __STARTSWITH__(ぬ)
```
一時マクロはモジュール読み込み時に解釈と展開が行われ、実行時には情報を完全に消失します。

#### Ephemeral マクロの定義
`#ephemeral` ディレクティブを使用することにより、**Ephemeral マクロ**を定義することができます。
```c
// オブジェクト形式
#ephemeral PI 3.14

// 関数形式
#ephemeral ADD(X, Y) ((X) + (Y))
```
Ephemeral マクロは通常のプリプロセッサ ディレクティブより先に評価され、プリプロセス時には情報を完全に消失します。この特性により、Ephemeral マクロには`#ephemeral`および`#evaporate`ディレクティブを除くプリプロセッサ ディレクティブを含めることが可能です。
```c
#ephemeral PI(_X) #define PI _X

PI(3)

PI // 3

PI(3.14)

PI // 3.14
```

### 定義の削除
`#undef`および`#evaporate`ディレクティブを使用することで、同一モジュールで定義済みのシンボルあるいはマクロを削除することができます。

#### 指定シンボルの削除
`#undef`ディレクティブを用いることで、**シンボル指定による削除**を行うことができます。
```c
#undef SYMBOL_NAME
```
`#undef`ディレクティブによる定義の削除は同一モジュール内のシンボルにのみ有効であり、外部のシンボルを削除することはできません。

> [!NOTE]
> スクリプト実行の文脈中において外部のシンボルを無効にする必要がある場合には、`#exclude`または`#delete`ディレクティブを使用することが可能です。詳細は[モジュールの管理](https://github.com/lighter-depth/FirstLast4Sample/wiki#%E3%83%A2%E3%82%B8%E3%83%A5%E3%83%BC%E3%83%AB%E3%81%AE%E7%AE%A1%E7%90%86)を参照してください。

#### Ephemeral シンボルの削除
`#evaporate`ディレクティブを使用することで、Ephemeral シンボルの削除を行うことができます。
```c
#evaporate SYMBOL_NAME
```
`#undef`ディレクティブと同様に、`#evaporate`ディレクティブによる定義の削除は同一モジュール内のシンボルにのみ有効であり、外部のシンボルを削除することはできません。

#### ユーザー定義シンボルの削除
`#undef $ALL`ディレクティブを使用することで、ユーザーにより定義されたシンボル(`USER_DEFINED`モジュールに属するシンボル)をすべて削除することが可能です。  
```c
// マクロの定義
#define ADD(X, Y) ((X) + (Y))

ADD(1, 2) // 3

// 削除
#undef $ALL

ADD(1, 2) // エラー: 未定義のシンボル'ADD'
```
同様に、`#evaporate $ALL`ディレクティブを使用することで、ユーザーにより定義されたEphemeral シンボルをすべて削除することが可能です。
`#undef $ALL`および`#evaporate $ALL`ディレクティブは、ともにスクリプト実行の文脈中においてのみ有効です。

### 表示
`#show`ディレクティブを使用することで、パラメータに指定されたシンボルに対応する内容を表示することができます。
```c
#show SYMBOL
```
シンボルの一覧とその効果は次の表の通りです。
|シンボル|表示の対象|
|--|--|
|(なし)|`USER_DEFINED`モジュール中のマクロおよびシンボル|
|(モジュール名)|指定モジュール内のマクロおよびシンボル|
|`$ALL`|すべての追加済みモジュール内のマクロおよびシンボル|
|`$MODULE`または`$MDL`|すべての追加済みモジュール名|
|`$EXCLUDED`または`$EXC`|すべての除外済みモジュール名|
|`$IMPORTED`または`$IMP`|すべての追加済み実行時読み込みモジュール名|
|`$VARIABLE`または`$VAR`|すべての広域変数|
|`$RECORD`または`$RCD`|すべての定義済みデータ型|
|`$PROCEDURE`または`$PRC`|すべての定義済みプロシージャ|
### コンソール画面のクリア
`#clear`ディレクティブを用いることで、コンソール画面のクリアを行うことができます。
```c
#clear
```
コンソール画面のクリアを行った後も、未フラッシュのステートメント、広域変数、シンボル、マクロ、Ephemeral マクロ、および読み込み済みモジュールの情報は保存されます。
### モジュールの管理
`#include`、`#exclude`、`#delete`および`#export`ディレクティブを使用することで、モジュールの追加、除外、削除および出力を行うことができます。  
モジュールの追加、除外、削除および出力は、いずれもスクリプト実行中の文脈でのみ有効です。
#### モジュールの追加
`#include`ディレクティブを用いることで、**モジュールの追加**を行うことができます。
```c
#include MODULE_NAME
```
`MODULE_NAME`パラメータに`$ALL`シンボルを用いることで、除外されているすべてのモジュールを追加することができます。
> [!IMPORTANT]
> あるモジュールの追加を行った場合、そのモジュールに依存性を持ち、要求するモジュールがすべて追加済みであるようなモジュールも自動的に追加されます。
> これは、除外の状況に影響されません。

#### モジュールの除外
`#exclude`ディレクティブを用いることで、**モジュールの除外**を行うことができます。
```c
#exclude MODULE_NAME
```
`MODULE_NAME`パラメータに`$ALL`シンボルを用いることで、`USER_DEFINED`モジュールを除くすべてのモジュールを除外することができます。  
除外されたモジュールに含まれるシンボルおよびマクロは一時的に使用できなくなり、`#show`ディレクティブによる出力にも表示されなくなります。これは、除外されたモジュールに依存するすべてのモジュールについても適用されます。  
`USER_DEFINED`モジュールを除外することはできません。
#### モジュールの削除
`#delete`ディレクティブを用いることで、**モジュールの削除**を行うことができます。
```c
#delete MODULE_NAME
``` 
`MODULE_NAME`パラメータに`$ALL`シンボルを用いることで、実行時読み込みモジュールをすべて削除することができます。  
`#delete`ディレクティブは実行時読み込みモジュールにのみ有効であり、組み込みモジュールやユーザー定義モジュールを削除することはできません。
> [!WARNING]
> 削除されたモジュールは、そのモジュールに関するすべての情報(モジュール名、シンボル、マクロ)を完全に消失します。
> これは、削除されたモジュールに依存性をもつすべてのモジュールについても同様です。

#### モジュールの出力
`#export`ディレクティブを用いることで、**モジュールの出力**を行うことができます。
```c
#export MODULE_NAME ENCODING
```
第二パラメータに任意の文字列を入力することで、出力するモジュールのエンコードを指定することが可能です。
```c
// UTF-8
#export FOO_MDL utf8

// UTF-16
#export FOO_MDL unicode

// Shift-JIS
#export FOO_MDL shift_jis
```
第二パラメータを省略した場合、UTF-8エンコードを用いて出力されます。
### プラグマ
`#pragma`ディレクティブを用いることにより、プロセッサの挙動を変更できる場合があります。

次の例では、`#pragma auto`ディレクティブを使用して、コマンドの翻訳を切り替えています。

```c
#define ADD(X, Y) ((X) + (Y))
ADD(1, 2) // 3

#pragma auto disable
ADD(1, 2) // エラー: 未定義のシンボル 'ADD'

#pragma auto enable
ADD(1, 2) // 3
```

## ステートメント
セミコロン(`;`)で終了するクエリは**ステートメント**として解釈されます。ステートメントは値を持たず、任意の式が実行されるまで解釈されません。  
ステートメントは式中に含めることができず、含めようとした場合にはエラーとなります。
  
以下の構文は、例外的にステートメントとして解釈されます。

- 広域変数への代入
- 広域変数への複合代入
- 広域変数の削除
- データ型の宣言
- ハッシュ リテラルを含む式

また、以下の構文はステートメントとして解釈することができません。
- プリプロセッサ ディレクティブ

## リテラル
手動クエリは、以下のリテラルをサポートします。

### 論理値リテラル
`true`または`false`の値が使用可能です。これらのリテラルは`bool`型として扱われます。

### 整数リテラル
整数リテラルは、サフィックスにより`int`、`long`、`uint`あるいは`ulong`のいずれかの型を示します。すべての整数リテラルは、`0x`プレフィックスを用いることで**16進数リテラル**として扱うことができます。また、`int`型リテラルに限り、`0b`プレフィックスを用いることで**2進数リテラル**として解釈されます。

|型名|サフィックス|
| -- | -- |
|`int`|なし|
|`long`|`L`|
|`uint`|`U`|
|`ulong`|`UL`|

### 実数リテラル
実数リテラルは、サフィックスにより`float`、`double`あるいは`decimal`のいずれかの型を示します。また、`float`および`double`リテラルに限り、`e`記法を用いた科学表記が可能です。
|型名|サフィックス|
| -- | -- |
|`double`|なし|
|`float`|`f`|
|`double`|`d`|
|`decimal`|`m`|

### 文字リテラル
`'a'`のように、引用符で囲まれた文字は**文字リテラル**として解釈されます。  
[単純なエスケープ シーケンス](https://learn.microsoft.com/ja-jp/dotnet/csharp/language-reference/language-specification/lexical-structure#character-literals)、
および[Unicode文字エスケープ シーケンス](https://learn.microsoft.com/ja-jp/dotnet/csharp/language-reference/language-specification/lexical-structure#unicode-character-escape-sequences)の利用が可能です。
<br>
<br>
文字リテラルは`char`型として扱われます。

### 文字列リテラル
`"Hello"`のように、二重引用符で囲まれた0個以上の文字は**文字列リテラル**として解釈されます。  
文字列リテラル中には単純なエスケープ シーケンスおよびUnicode文字エスケープ シーケンスを含めることができます。
<br>
<br>
文字列リテラルは`string`型として扱われます。
> [!NOTE]
> FirstLast4は挿入文字列リテラル(`$"`)をサポートしません。代替として[string.Format](https://learn.microsoft.com/ja-jp/dotnet/api/system.string.format?view=net-7.0#system-string-format(system-string-system-object()))メソッドを用いることができます。

### null リテラル
`null`キーワードを用いることで、null参照を表すことができます。  
nullは、参照型の変数、およびnull許容値型の変数に代入することができます。

### 正規表現リテラル
`` `^[あ-う]{2,5}[がぐ]ー*$` ``のように、バッククオート(`` ` ``)で囲まれた文字は**正規表現リテラル**として解釈されます。  
正規表現リテラルは[`Regex`型](https://learn.microsoft.com/ja-jp/dotnet/api/system.text.regularexpressions.regex?view=net-7.0)のオブジェクトに変換されるため、`Regex`型のメソッド(`IsMatch`など)を用いたマッチングが可能です。

```javascript
// [あ, い, う, え, お] のいずれかで終わる単語にマッチ
@TW.Where(w => `[あいうえお]ー*$`.IsMatch(w.Name))
```

### 配列
波かっこ(`{}`)を用いて複数の値を囲むことにより、**配列の初期化**を行うことができます。
```csharp
// 配列を初期化
{1, 2, 3, 4, 5}.Where(it % 2 == 0)
```
配列の型は要素の型から推論されます。したがって、共通の型を推論できない場合には配列を作成することはできません。
```javascript
// 配列の型を推論できないのでエラー
{1, 2.0, 'a', /りんご YF/w}
```
ただし、共通の型への明示的なキャストを行うことにより、動的な型が異なる場合でも配列の作成が可能です。
```cpp
// キャストを行えば作成可能
{object(3), object(2.5), object("hello")}
```
### ハッシュ
次のような構文を用いることで、**ハッシュの初期化**を行うことができます。
```csharp
%{ Key1 = Value1, Key2 = Value2, … }
``` 
ハッシュの型には`Dictionary<TKey, TValue>`が用いられます。ハッシュの要素の型は、宣言中の一番目の値の動的な型から推論されます。

```csharp
// Dictionary<string, int>
%{ "A" = 1, "B" = 2 }

// エラー(型の不一致)
%{ 1 = object("A"), 2 = object(2) }
``` 
キーの型が`string`であるハッシュに限り、プロパティと同様の記法での要素アクセスが可能です。
```csharp
&hash = %{ "A" = 123, "B" = 456 }

// インデクサー
&hash["A"]

// プロパティ記法
&hash.B
``` 
### 辞書リテラル
[辞書セレクタ](#辞書セレクタ)と同じ構文を式中で用いることで、対応する辞書を参照することができます。
```csharp
@TN.Except(@4X).Concat(@D4)
```
無効な辞書セレクタを使用した場合や、型が一致しない場合にはエラーが発生します。

```csharp
@TW.Except(@AA) // エラー: 無効な辞書セレクタ

@TW.Concat(@D4) // エラー: 無効な型変換
```
### `WordType`リテラル
`$`マークに続けて既定の文字列を入力することにより、**`WordType`型のリテラル**として解釈される場合があります。  
既定の文字列には、`WordType`列挙型の各値に対応する**タイプシンボル名**および**タイプ名コード**が含まれます。  
具体的な一覧は次の通りです。
|タイプ名|タイプシンボル名|タイプ名コード|
|--|--|--|
|ノーマル|`Normal`|`N`|
|動物|`Animal`|`A`|
|植物|`Plant`|`Y`|
|地名|`Place`|`G`|
|感情|`Emote`|`E`|
|芸術|`Art`|`C`|
|食べ物|`Food`|`F`|
|暴力|`Violence`|`V`|
|医療|`Health`|`H`|
|人体|`Body`|`B`|
|機械|`Mech`|`M`|
|理科|`Science`|`Q`|
|時間|`Time`|`T`|
|人物|`Person`|`P`|
|工作|`Work`|`K`|
|服飾|`Cloth`|`L`|
|社会|`Society`|`S`|
|遊び|`Play`|`J`|
|虫|`Bug`|`D`|
|数学|`Math`|`X`|
|暴言|`Insult`|`Z`|
|宗教|`Religion`|`R`|
|スポーツ|`Sports`|`U`|
|天気|`Weather`|`W`|
|物語|`Tale`|`O`|
|無属性|`Empty`|`I`|
> [!NOTE]
> タイプ名コードはCase-Insensitiveです。また、タイプシンボル名は`WordType`列挙型のメンバー名と完全に同一です。  
> すなわち、以下の4つのコードは全て同一の意味となります。
> 
> ```
> // タイプシンボル名
> @TW.Where(x => x.\c($Sports))
> 
> // タイプ名コード(大文字)
> @TW.Where(x => x.\c($U))
> 
> // タイプ名コード(小文字)
> @TW.Where(x => x.\c($u))
> 
> // 完全修飾名
> @TW.Where(x => x.\c(WordType.Sports))
> ```

### `Word`リテラル
スラッシュ(`/`)で囲まれた文字列は、`Word`構造体のリテラルとして解釈される場合があります。  
FirstLast4は、**明示的な`Word`リテラル**、**Deduceリテラル**および**生`Word`リテラル**の3種類のリテラルをサポートします。
#### 明示的な`Word`リテラル
以下の文法により表現されるリテラルは、**明示的な`Word`リテラル**として解釈されます。
```antlr
explicit_word_literal
 : '/' literal_body '/w'
 ;

literal_body
 : word_name (' ' type_code type_code?)?
 ;

word_name
 : ('ぁ'..'ゟ' | 'ー')*
 ;

type_code
 : 'A'..'Z' | 'a'..'z'
 ;
```
明示的な`Word`リテラルは、明示的なタイプ指定を行いつつ`Word`構造体を生成する場合に適しています。

```javascript
/あいいろ C/w; // あいいろ(芸術)

/くり FY/w; // くり(食べ物/植物)

/ぬれぎぬ/w; // ぬれぎぬ(分類なし)
```

> [!IMPORTANT]
> リテラルの仕様上、不正なタイプを持つ単語を生成することも可能です。
> ```
> /るーじゅばっく B/w
> 
> /ぬりかべ VV/w
> ```
> 不正なタイプが許容されない場合には、Deduceリテラルを使用してください。
#### Deduce リテラル
以下の文法により表現されるリテラルは、**Deduceリテラル**として解釈されます。
```antlr
deduce_literal
 : '/' word_name '/d'
 ;

word_name
 : ('ぁ'..'ゟ' | 'ー')*
 ;
```
Deduceリテラルは、内部的には[Word.FromString](https://github.com/lighter-depth/FirstLast4Sample/wiki/Word-%E6%A7%8B%E9%80%A0%E4%BD%93#fromstringstring)メソッドの呼び出しと等価です。
すなわち、以下の二つのコードは完全に同一のものとみなされます。
```javascript
// Deduce リテラル
/りんご/d

// 明示的なメソッド呼び出し
Word.FromString("りんご")
```
> [!NOTE]
> タイプの推論に失敗した場合は、必ず無属性のインスタンスが生成されます。  
> 単語が無属性辞書に含まれるかどうかを加味したい場合は、`@TN`辞書セレクタを用いてください。

#### 生`Word`リテラル
以下の文法により表現されるリテラルは、**生`Word`リテラル**として扱われます。
```antlr
raw_word_literal
 : '/' literal_body '/r'
 ;

literal_body
 : word_name ( ' ' type_name ( ' ' type_name )? )?
 ;

word_name
 : [ぁ-ゟー]+
 ;

type_name
 : [ぁ-ヿ一-鿿]+
 ;
``` 
生`Word`リテラルは、明示的かつ逐語的にタイプ名を指定しつつ`Word`構造体を生成する場合に適しています。
```javascript
/りんご 食べ物 植物/r;

/ごりら 動物/r;

/うぞーむぞー/r; // うぞーむぞー(分類なし)
```
## `it`キーワード
クエリ演算子内部の文脈において、**`it`キーワード**を使用することで現在列挙されている値をキャプチャすることができます。  
`it`キーワードを含む式は、自動的にそれをラップするデリゲートへと変換されます。

<br>

以下のコードは、`it`キーワードを用いてクエリを行う例です。
```csharp
// it キーワードの例
@TW.Where(it.Start == 'あ' && it.End == 'ぬ') 

// 変換結果
@TW.Where(i => i.Start == 'あ' && i.End == 'ぬ')
```
また、`it`キーワードに対するメンバー アクセスを行う場合には、キーワードを省略することが可能です。  
すなわち、以下の二つのコードは同じコードへと展開されます。
```csharp
@TW.Select(it.Start)

@TW.Select(Start)
```
## キャスト演算子
**キャスト演算子**を用いることで、ある型を別の型に変換するキャスト演算を行うことができます。  
SBFirstLast4は静的なキャストを行う組み込み演算子(`T(x)`)を提供します。
以下の例では、`long`型の配列を`int`型の配列にキャストしています。
```cpp
{1L, 2L, 3L}.Select(x => int(x))
```
> [!IMPORTANT]
> キャスト演算子は、暗黙かつ相互に変換可能であるようなキャストのみをサポートします。
> 情報の損失を含むキャストや、特殊な型変換が必要である場合には`Convert`クラスのメソッドや`cast`ポストコール オブジェクトを使用してください。

## `in`演算子
**`in`演算子**は、`T`型のオブジェクトを左オペランドに、`IEnumerable<T>`型のオブジェクトを右オペランドにとる二項演算子です。  
左オペランドの要素が右オペランドのコレクションに含まれる場合には`true`を、そうでない場合には`false`を返します。
```javascript
2 in {1, 2, 3, 4, 5} // true
'D' in {'A', 'B', 'C'} // false
``` 
`in`演算子はクエリ内部でのみ有効です。

## ポストコール
通常のメソッド呼び出し(プリコール)は実行時にディスパッチが行われるのに対し、**ポストコール**を用いることにより、翻訳時のディスパッチを行うことができます。  
ポストコール演算子(`..`)を用いることで、ポストコールを実行します。
```c
&arr = { 1, 2, 3 };

// プリコール(実行時ディスパッチ)
&x = string.Join(&arr, ", ");

// ポストコール(翻訳時ディスパッチ)
&y = string..Join(&arr, ", ");
```
ポストコール演算子は、任意のオブジェクト、クラス名、およびその他のポストコール オブジェクトを左オペランドに、メソッド呼び出しおよびその他のポストコール オブジェクトに対応する引数を右オペランドにとる二項演算子です。
```c
// オブジェクト
&x..M();

// クラス名
Y..M();

// new ポストコール オブジェクト
new..Z();
```
> [!WARNING]
> ポストコール中で、外部の`it`変数をキャプチャすることはできません。  
> `it`変数のキャプチャを行なった場合、変数を直接参照する場合には既定値`0`が代入され、間接的に参照する場合には`ParseError`例外が投げられます。

### 型引数
ポストコールによるメソッド呼び出しには、**型引数**を指定することができます。  
角かっこ(`<>`)中に型名をカンマ(`,`)区切りで並べることで、型引数を明示します。

```csharp
&arr1 = { 1, 2, 3 };
&arr2 = { 'A', 'B', 'C' };

&result = &arr1..Zip<int, char>(&arr2)
```
型引数を省略した場合には、引数の型から自動的に型引数が推論されます。
```c
&x = { 1, 2, 3 };
&x..Count(); // &x..Count<int>()
```
引数の型から型引数を推論できない場合には、型引数を省略することはできません。
```c
// エラー: あいまいな型引数
&x = Array..Empty();
```

### ポストコール オブジェクト
ポストコール演算子が左オペランドに取ることのできる引数を**ポストコール オブジェクト**と呼びます。  
ポストコール オブジェクトとその振る舞いの一覧は次の通りです。
|種類|呼び出す関数|
|---|---|
|(任意の式)|インスタンス メソッド<br>拡張メソッド|
|(クラス名)|クラス メソッド|
|`new`|コンストラクタ|
|`init`|コレクション初期化子|
|`tuple`|タプルの初期化|
|`cast`|キャスト演算子|
|`operator`|任意の演算子|

#### `new` ポストコール オブジェクト
右オペランドの型および引数に対応するコンストラクタを呼び出します。
```c
&list = new..List<int>();
&list..Add(1);

&dic = new..Dictionary<char, string>();
&dic..Add('A', "ABC");
```
暗黙に定義される構造体の引数なしコンストラクタを呼び出すことはできません。代替として`operator..Default`メソッドを利用できる場合があります。
```c
// エラー: 不明なコンストラクタ
&x = new..int();

// 0
&x = $default<int>();
```

#### `init` ポストコール オブジェクト
右オペランドで指定された型に対応するコレクション初期化子を呼び出します。
```c
&list = init..List<int>(1, 2, 3);
&stack = init..Stack<double>(1.2, 3.4);
&dic = init..Dictionary<int, char>(,(1, 'A'), ,(2, 'B'));
```
右オペランドの型に配列を指定した場合は、コレクション初期化子の代わりに配列初期化子を呼び出します。
```c
&arr = init..int[](1, 2, 3);

// true
&arr..SequenceEqual({ 1, 2, 3 });
```

#### `tuple` ポストコール オブジェクト
タプルを生成します。
```c
&tuple = tuple..(1, 3.14, "ABC");

// 1
&tuple.Item1;
```
生成されたタプルは`ValueTuple`およびそのジェネリック型のインスタンスです。  
タプル中の要素には`ValueTuple.Item1`から`ValueTuple.Item7`までのプロパティ、および`ValueTuple.Rest`プロパティを用いてアクセスすることができます。
```c
&tuple = tuple..(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

// 9
tuple.Rest.Item2;
```
`STD_SUGARS`モジュールは、`tuple`ポストコールオブジェクトによるタプル生成を簡略化するエイリアス`,()`を提供します。
```c
&tuple = ,(1, "ABC", /りんご/d);

// りんご(食べ物/植物)
&tuple.Item3;
```

#### `cast` ポストコール オブジェクト
指定した形式を用いて、引数を指定した型へキャストします。
キャストの形式の一覧は以下の通りです。
|形式|等価な演算(C#)|備考|
|---|---|---|
|`static`|`(T)x`|静的なキャストを行います。|
|`dynamic`|`x as T`|動的なキャストを行います。|
|`convert`|`IConvertible.ToType`|変&#x200d;換&#x200d;に&#x200d;よ&#x200d;る&#x200d;キ&#x200d;ャ&#x200d;ス&#x200d;ト&#x200d;を&#x200d;行&#x200d;い&#x200d;ま&#x200d;す&#x200d;。|

```c
// 静的キャスト
&x = cast..static<int>(3.4);

// 動的キャスト
&y = cast..dynamic<string>(&obj);

// 変換キャスト
&z = cast..convert<long>(1);
```

#### `operator` ポストコール オブジェクト
右オペランドに指定した演算子を呼び出します。
```c
&x = operator..Add(1, 2);

// true
&x == 1 + 2;
```
`STD_OPERATORS`モジュールは、`operator`ポストコールオブジェクトによる演算子呼び出しを簡略化するマクロを提供します。 

```c
// 演算子名による呼び出し
&x1 = operator..Xor(1, 2);

// マクロによる呼び出し
&y1 = $^(1, 2);

// 演算子名による呼び出し
&x2 = operator..Condition(true, 2, 3);

// マクロによる呼び出し
&y2 = $?:(true, 2, 3);
```

指定可能な演算子、演算子名、および`STD_OPERATORS`モジュール中のシンボルの対応表は次の通りです。
|演算子|シンボル|演算子名|
|---|---|---|
|単項プラス|`+`|`UnaryPlus`|
|単項マイナス|`-`|`Negate`|
|論理否定|`!`|`Not`|
|ビット補数|`~`|`Complement`|
|末尾インデックス|`^`|`Index`|
|typeof|`typeof`|`TypeOf`|
|sizeof|`sizeof`|`SizeOf`|
|既定値|`default`|`Default`|
|`checked`コンテキスト|`checked`|`Checked`|
|`unchecked`&#x200d;コ&#x200d;ン&#x200d;テ&#x200d;キ&#x200d;ス&#x200d;ト|`unchecked`|`Unchecked`|
|タスクの完了待ち|(無し)|`Await`|
|範囲|`..`|`Range`|
|末尾からの範囲|`..^`|`RangeEnd`|
|加算|`+`|`Add`|
|減算|`-`|`Subtract`|
|乗算|`*`|`Multiply`|
|除算|`/`|`Divide`|
|剰余|`%`|`Modulo`|
|冪乗|`**`|`Power`|
|等値|`==`|`Equal`|
|非等値|`!=`|`NotEqual`|
|小なり|`<`|`LessThan`|
|大なり|`>`|`GreaterThan`|
|小なりイコール|`<=`|`LessThanOrEqual`|
|大なりイコール|`>=`|`GreaterThanOrEqual`|
|論理積|`&`|`And`|
|論理和|`\|`|`Or`|
|排他的論理和|`^`|`Xor`|
|条件AND|`&&`|`AndAlso`|
|条件OR|`\|\|`|`OrElse`|
|左シフト|`<<`|`LeftShift`|
|右シフト|`>>`|`RightShift`|
|論理シフト|`>>>`|`UnsignedRightShift`|
|null合体|`??`|`Coalesce`|
|所属検査|`in`|`In`|
|条件|`?:`|`Condition`|

## 広域変数
次の構文を用いることで、**広域変数**を宣言することができます。
```c
&variable_name = expression
```
広域変数には任意の式、オブジェクト、および例外を代入することが可能です。
```c
// 値の代入
&x = 1;

// 他の広域変数の代入
&y = &x;

// 例外の代入
&z = 1 / 0;
```

### 広域変数の参照
変数参照演算子(`&`)を用いることで、広域変数を参照することができます。
```csharp
&bug = @TW.Where(\c($D))
&mech = @TW.Where(\c($M))
&bug.Intersect(&mech)
```
初期化されていない広域変数を参照しようとした場合は、`KeyNotFoundException`例外が投げられます。

### 広域変数の削除
**`delete`ステートメント**を用いることで、広域変数を削除することが可能です。
```cpp
delete &variable_name
```
すでに削除された広域変数に対する参照はすべて無効となり、未初期化の広域変数と同等に振舞います。また、初期化されていない変数を削除することはできません。
```cpp
&x = "Foo"
delete &x
delete &x // エラー: 存在しない広域変数 "x"
```
### 複合演算子
以下の演算子は、広域変数にのみ適用可能です。
- インクリメント(`++`)
- デクリメント(`--`)
- 複合代入演算子(`+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `|=`, `^=`, `??=`)


また、インクリメントおよびデクリメント演算子は式中での使用が可能です。

```c
&x = 0;

// 0 から @TW.Count() までのシーケンスを生成
@TW.Select(&x++)
``` 

## コンストラクター呼び出し
型名と同名のメソッドを呼び出すことで、その型の**コンストラクター**を呼び出すことができます。
```csharp
int(10)

string("ABC")

Word("りんご", $F, $Y)
```

## データ型の定義
`record`キーワードを用いることで、**データ型の定義**を行うことができます。  
以下の例では、`string`型の`Name`プロパティおよび`int`型の`Age`プロパティを持つデータ型「`Person`」を定義しています。
```csharp
record Person(string Name, int Age)
``` 
定義されたデータ型は、コンストラクターおよび`ToString`インスタンスメソッドの実装を暗黙に含みます。  
```csharp
record Employee(string Name, int Age, int Id)

// コンストラクター呼び出し
&employee = Employee("Bob", 42, 12345689)

// ToString メソッド
&str = &employee.ToString()
&str // Employee { Name = Bob, Age = 42, Id = 12345678 }
```
生成されるコンストラクターは必ず位置指定であり、名前指定によるオブジェクトの生成はできません。

> [!WARNING]
> 一度定義されたデータ型に対して、型名の変更、メンバーの変更、および型の削除を行うことはできません。  
> 同様に、同名のデータ型を多重に定義することはできません。

## 主要な型
### 標準ライブラリ
以下の型は、.NET7 標準ライブラリに含まれる型を直接参照しています。これらの型は、組み込み型として使用することが可能です。
#### クラス
**System 名前空間**
- Object
- String
  
**System.Text.RegularExpressions 名前空間**
- Capture
- CaptureCollection
- Group
- GroupCollection
- Match
- MatchCollection
- Regex
- RegexRunner
- RegexRunnerFactory
#### 静的クラス
**System 名前空間**
- Convert
- Math
#### 構造体
**System 名前空間**
- Boolean
- Byte
- Char
- DateTime
- DateTimeOffset
- Decimal
- Double
- Guid
- Int16
- Int32
- Int64
- Nullable&lt;T&gt;
- SByte
- Single
- TimeSpan
- UInt16
- UInt32
- UInt64
#### 列挙型
**System.Text.RegularExpressions 名前空間**
- RegexOptions
- RegexParseError
### SBFirstLast4 名前空間の型
- [Word 構造体](https://github.com/lighter-depth/FirstLast4Sample/wiki/Word-構造体)
- [WordType 列挙型](https://github.com/lighter-depth/FirstLast4Sample/wiki/WordType-列挙型)
## 組み込み型の拡張
### 拡張メソッド
#### String.At(Int32) メソッド
この文字列の、指定したインデックスの文字を取得します。インデックスが無効な場合はヌル文字(`\u0000`)を返します。
```csharp
public static char At(this string str, int index);
```
#### IEnumerable&lt;T&gt;.Sort&lt;T&gt;() メソッド
シーケンスの要素を昇順に並び替えます。
```csharp
[Postcall] public static IEnumerable<T> Sort<T>(this IEnumerable<T> source);
``` 

#### IEnumerable&lt;T&gt;.Shuffle&lt;T&gt;() メソッド
シーケンスの要素をシャッフルします。
```csharp
public static IEnumerable<T> Shuffle<T>(this IEnumerable<T> source);
```

#### IEnumerable&lt;T&gt;.Flatten&lt;T&gt;() メソッド
ネストされたシーケンスを展開し、単一のシーケンスを生成します。
```csharp
public static IEnumerable<T> Flatten<T>(this IEnumerable<IEnumerable<T>> source);
```

#### IEnumerable&lt;T&gt;.At&lt;T&gt;(Int32) メソッド
シーケンスに対し、`Enumerable.ElementAtOrDefault`相当の値を得ます。
```csharp
[Postcall] public static T? At<T>(this IEnumerable<T> source, int index);
```
#### IEnumerable&lt;T&gt;.StringJoin&lt;T&gt;(Char) メソッド
指定された連結子を用いて、シーケンスを文字列に結合します。
```csharp
[Postcall] public static string StringJoin(this IEnumerable<T> source, char separator);
```

#### IEnumerable&lt;T&gt;.StringJoin&lt;T&gt;(String) メソッド
指定された連結子を用いて、シーケンスを文字列に結合します。
```csharp
[Postcall] public static string StringJoin(this IEnumerable<T> source, string separator = "");
```

#### IEnumerable&lt;T&gt;.WithIndex&lt;T&gt;() メソッド
シーケンスをインデックス付きのシーケンスに変換します。
```csharp
[Postcall] public static IEnumerable<(T Item, int Index)> WithIndex<T>(this IEnumerable<T> source);
```

### 拡張プロパティ
#### String.FirstChar プロパティ
この文字列の、しりとりのルール上適切な最初の文字を表します。
```csharp
public static char FirstChar(this string str);
```
プロパティのエイリアスは`\fc`です。
#### String.LastChar プロパティ
この文字列の、しりとりのルール上適切な最後の文字を表します。
```csharp
public static char LastChar(this string str);
``` 
プロパティのエイリアスは`\lc`です。
### メンバーのエイリアス
以下のメンバーには、エイリアスを用いたアクセスが可能です。
|メンバー名|エイリアス|
|--|--|
|`String.Format`|`\$`|
|`Regex.IsMatch`|`\~`|
## モジュール
**モジュール**とは、複数の有効なシンボルおよびマクロを含んだ、識別可能なファイルを示します。  
手動クエリにおいて有効なモジュールは、ファイル拡張子`.sbmdl`によって識別されます。  
### モジュールの定義
以下は有効なモジュールの例です。
```c
// Sample.sbmdl

module SAMPLE;
requires: MY_MODULE_1, MY_MODULE_2;

#define SAMPLE

#define ADD(X, Y) ((X) + (Y))
#define SUBTRACT(X, Y) ((X) - (Y))
#define MULTIPLY(X, Y) ((X) * (Y))
```
`module`キーワードを用いることで、モジュール名を定義することができます。
```ruby
module MODULE_NAME;
```
`module`キーワードはコメントと任意個の空白および改行を除いたモジュール中の最初のトークンでなければならず、この条件を満たさないモジュールは無効となります。  
> [!NOTE]
> モジュール名にはアルファベット(`'A'..'Z'|'a'..'z'`)およびアンダースコア(`_`)を使用することができます。
> また、モジュール名の宣言は必ずセミコロン(`;`)で終了する必要があります。
#### 依存モジュールの宣言
`requires:`キーワードを使用することで、**依存モジュール**の宣言を行うことができます。
```ruby
requires: REQUIRED_MODULE_1, REQUIRED_MODULE_2;
```
依存モジュールはカンマ(`,`)区切りで宣言し、セミコロン(`;`)を使用して宣言を終了します。  
依存モジュールが一つ以上宣言されているモジュールは、指定されたモジュールがすべて読み込まれたときに限り読み込みが行われます。  
`requires:`キーワードおよび依存モジュールの宣言は省略することが可能です。省略された場合、読み込み済みのモジュールに関わらず、任意の順序で読み込みが実行されます。
> [!WARNING]
> 依存モジュールの宣言は、モジュール名宣言の後かつモジュール本文の前に行われる必要があります。
> これを満たさないモジュールは未定義動作を引き起こす可能性があります。
#### モジュール本文
モジュール本文は、モジュール名の定義(および依存モジュールの宣言)の直後に記述されます。
モジュール本文にはコメントおよびプリプロセッサ ディレクティブのみを含めることができ、クエリ本文など、その他の要素を含めることはできません。
### モジュールの分類   
モジュールは、**組み込みモジュール**、**実行時読み込みモジュール**および**ユーザー定義モジュール**の3つに分類されます。

#### 組み込みモジュール
組み込みモジュールは、SBFirstLast4により定義済みのモジュールです。

> [!NOTE]
> 組み込みモジュールの名前は、すべて`STD`および`STD_`プレフィックスを持ちます。
> また、`STD`モジュールを除くすべての組み込みモジュールは、`STD`モジュールに依存しています。 

組み込みモジュール内で定義済みであるマクロ並びにシンボルの詳細については、[SBFirstLast4の組み込みモジュール](https://github.com/lighter-depth/FirstLast4Sample/wiki/SBFirstLast4の組み込みモジュール)を参照してください。

#### 実行時読み込みモジュール
手動クエリに読み込まれるモジュールのうち、SBFirstLast4により定義済みでないものを**実行時読み込みモジュール**と呼びます。実行時読み込みモジュールの内容はセッションを超えて保存され、手動クエリを起動するたびに自動で読み込みが行われます。

#### ユーザー定義モジュール
スクリプト実行の文脈下で定義されたシンボルおよびマクロは、**ユーザー定義モジュール**と呼ばれる特殊なモジュールに配置されます。  
ユーザー定義モジュールは`USER_DEFINED`シンボルで表現され、初期状態では`USER_DEFINED`シンボルが自動で定義されています。
> [!WARNING]
> ユーザー定義モジュールの内容は、**セッションを超えて保存されません**。
> 代替として実行時読み込みモジュールを使用できる場合があります。