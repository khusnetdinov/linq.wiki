# Linq.js Reference

## Generating Methods

- **choice**
```javascript
Enumerable.choice("a","b","c","d").take(10)  //=> caaadbbdbb
Enumerable.choice(["a","b","c","d"]).take(10) //=> cdabcadadd
Enumerable.choice(Enumerable.range(1,3)).take(10) //=> 3222111331
```

- **cycle** 
```javascript
Enumerable.cycle(1,"foo",true).take(10) //=> 1 foo true 1 foo true 1 foo true 1
Enumerable.cycle([1,"foo",true]).take(10) //=> 1 foo true 1 foo true 1 foo true 1
```

- **empty**
```javascript
Enumerable.empty() //=> []
```

- **from**
```javascript
var arr = [1,124,"aaa",function(){},false];
Enumerable.from(arr) //=> 1 124 aaa function(){} false

var obj = {a:3,b:"3",z:function(){},d:true};
Enumerable.from(obj).select("$.key + ':' + $.value")//=> a:3 b:3 d:true

var node = document.getElementsByTagName("h2");
Enumerable.from(node).select("$.innerHTML") //=> Show inner text of all h2 elements

Enumerable.from(5) //=> 5

Enumerable.from("foobar") //=> f o o b a r
```

- **make**
```javascript
Enumerable.make("foobar") //=> foobar
```

- **matches**
```javascript
Enumerable.matches("xbcyBCzbc", /(.)bc/i)
.select("'index='+$.index+' all='+$[0]+' capture='+$[1]")
//=> index=0 all=xbc capture=x
//=> index=3 all=yBC capture=y
//=> index=6 all=zbc capture=z

Enumerable.matches("xbcyBCzbc", "(.)bc")
.select("'index='+$.index+' all='+$[0]+' capture='+$[1]")
//=> index=0 all=xbc capture=x
//=> index=6 all=zbc capture=z
	
Enumerable.matches("xbcyBCzbc", "(.)bc", "i")
.select("'index='+$.index+' all='+$[0]+' capture='+$[1]")
index=0 all=xbc capture=x
index=3 all=yBC capture=y
index=6 all=zbc capture=z
```

- **range**
```javascript
Enumerable.range(10,5,3) //=> 10 13 16 19 22
```

- **rangeDown**
```javascript	
Enumerable.rangeDown(10,5) //=> 10 9 8 7 6	
Enumerable.rangeDown(10,5,3) //=> 10 7 4 1 -2
```

- **rangeTo**
```javascript	
Enumerable.rangeTo(10,13) //=> 10 11 12 13
Enumerable.rangeTo(2,-1) //=> 2 1 0 -1
Enumerable.rangeTo(1,2,7) //=> 1 3 5 7
```

- **repeat**
```javascript	
Enumerable.repeat(3).take(5) //=> 3 3 3 3 3
Enumerable.repeat("foo",3) //=> foo foo foo
```

- **repeatWithFinalize**
```javascript
// var fso = WScript.CreateObject("Scripting.FileSystemObject");
// Enumerable.repeatWithFinalize(
//   function () { return fso.OpenTextFile("C:\\file.txt") },
//   function (ts) { ts.Close() }
// ).takeWhile(function (ts) { return !ts.AtEndOfStream }).select(function (ts) { return ts.ReadLine() });
```

- **generate**
```javascript	
Enumerable.generate("Math.random()").take(3) //=> 0.023984353058040142 0.3909748124424368 0.02789600961841643
Enumerable.generate("Math.random()", 3) //=> 0.023984353058040142 0.3909748124424368 0.02789600961841643
```

- **toInfinity**
```javascript
Enumerable.toInfinity().take(3) //=> 1 2 3
Enumerable.toInfinity(1000).take(3) //=> 1001 1002 1003
Enumerable.toInfinity(1000,5).take(3) //=> 1000 1005 1010
```

- **toNegativeInfinity**
```javascript
Enumerable.toNegativeInfinity().take(3) //=> 0 -1 -2 
Enumerable.toNegativeInfinity(1000).take(3) //=> 1000 999 998
Enumerable.toNegativeInfinity(1000,5).take(3) 1000 995 990
```

- **unfold**
```javascript
Enumerable.unfold(5, "$+3").take(3) //=> 5 8 11
```

## Projection and Filtering Methods

- **traverseBreadthFirst**
```javascript	
Enumerable.make(1).traverseBreadthFirst("$+$").take(5) //=> 1 2 4 8 16
Enumerable.make(1).traverseBreadthFirst("$+$","$*$").take(5) //=> 1 4 16 64 256
Enumerable.make(document.body)
.traverseBreadthFirst("$.childNodes", "v,n=>{value:v,nestLevel:n}")
.where("$.nestLevel<3 && $.value.nodeType == 1")
.select("$.nestLevel + ':' + $.value.tagName") //=> 0:BODY 1:H1 1:P 1:H2 1:TABLE ...
```

- **traverseDepthFirst**	
```javascript
Enumerable.make(1).traverseDepthFirst("$+$").take(5) //=> 1 2 4 8 16
Enumerable.make(1).traverseDepthFirst("$+$","$*$").take(5) //=> 1 4 16 64 256
Enumerable.make(document.body)
.traverseDepthFirst("$.childNodes", "v,n=>{value:v,nestLevel:n}")
.where("$.nestLevel<3 && $.value.nodeType == 1")
.select("$.nestLevel + ':' + $.value.tagName") //=> 0:BODY 1:H1 1:P
```

- **flatten**
```javascript
var array = [1,[234,2,[62,3]],[234,5],3];
Enumerable.from(array).flatten() //=> 1 234 2 62 3 234 5 3
```

- **pairwise**
```javascript	
Enumerable.range(1,4)
.pairwise("prev,next=>prev + ':' + next") //=> 1:2 2:3 3:4 4:5
```

- **scan**
```javascript
Enumerable.range(1,4).scan("a,b=>a+b") //=> 1 3 6 10
Enumerable.range(1,4).scan(100,"a,b=>a+b") //=> 100 101 103 106
Enumerable.range(1,4).scan(100,"a,b=>a+b","$*10") //=> 100 101 103 106
```

- **select**
```javascript	
Enumerable.range(1,4).select("$*10") //=> 10 20 30 40
Enumerable.rangeDown(10,10).select("value,index=>index + ':' + value") //=> 0:10 1:9 2:8 3:7 4:6 5:5 6:4 7:3 8:2 9:1
```

- **selectMany**	
```javascript
Enumerable.range(1,3).selectMany("Enumerable.repeat($,3)") //=> 1 1 1 2 2 2 3 3 3
Enumerable.range(5,5).selectMany("value,index=>Enumerable.repeat('str'+value,index+1)")
//=> str5 str6 str6 str7 str7 str7 str8 str8 str8 str8 str9 str9 str9 str9 str9
Enumerable.range(1,3).selectMany("Enumerable.repeat($,3)","first,middle=>first + ':' + middle*10")
//=> 1:10 1:10 1:10 2:20 2:20 2:20 3:30 3:30 3:30
Enumerable.range(5,5).selectMany("v,i=>Enumerable.repeat('str'+v,i+1)","f,m=>f + ':' + m")
//=> 5:str5 6:str6 6:str6 7:str7 7:str7 7:str7 8:str8 8:str8 8:str8 ...
```

- **where**
```javascript	
Enumerable.range(1,10).where("$%2==0") //=> 2 4 6 8 10
Enumerable.range(1,10).where("value,index=>value*index>10") //=> 4 5 6 7 8 9 10
```

- **ofType**
```javascript
Enumerable.from([1,"a",2,"b","c",3]).ofType(Number) //=> 1 2 3
Enumerable.from([1,"a",2,"b","c",3]).ofType(String) //=> a b c
Enumerable.from([new ClassA("a"),1,2,new ClassA("b")]).ofType(ClassA).select("$.v") //=> a b
```

- **zip**
```javascript
Enumerable.rangeDown(10,10).zip(Enumerable.range(1,10),"outer,inner=>outer + ':' + inner")
//=> 10:1 9:2 8:3 7:4 6:5 5:6 4:7 3:8 2:9 1:10
Enumerable.rangeDown(10,10).zip(Enumerable.range(1,10),"outer,inner,index=>index + ':' + outer*inner")
//=> 0:10 1:18 2:24 3:28 4:30 5:30 6:28 7:24 8:18 9:10
```

## Join Methods
join	Enumerable	T[] inner, T outerKeySelector(T), T innerKeySelector(T), T resultSelector(T, T)	
var array1 = [13,413,5,135,61,631,13,61,3];
var array2 = [13,134,53,6,3,7,13,7,7,135,61,3,13];
Enumerable.from(array1)
.join(array2,"","","outer,inner=>outer + ':' + inner")
13:13
13:13
13:13
135:135
61:61
13:13
13:13
13:13
61:61
3:3
3:3

T[] inner, T outerKeySelector(T), T innerKeySelector(T), T resultSelector(T, T), T compareSelector(T)	
var array1 = [10,405,50,135];
var array2 = [1,4,7,8];
Enumerable.from(array1)
.join(array2,"","","outer,inner=>outer + ':' + inner","$%2==0")
10:4
10:8
405:1
405:7
50:4
50:8
135:1
135:7

groupJoin	Enumerable	T[] inner, T outerKeySelector(T), T innerKeySelector(T), T resultSelector(T, Enumerable)	
var array1 = [13,413,5,135,61,631,13,61,3];
var array2 = [13,134,53,6,3,7,13,7,7,135,61,3,13];
Enumerable.from(array1)
.groupJoin(array2,"","","outer,lookup=>outer + ':' + lookup.toJoinedString('-')")
13:13-13-13
413:
5:
135:135
61:61
631:
13:13-13-13
61:61
3:3-3

T[] inner, T outerKeySelector(T), T innerKeySelector(T), T resultSelector(T, Enumerable), T compareSelector(T)	
var array1 = [10,405,50,135];
var array2 = [1,4,7,8];
Enumerable.from(array1)
.groupJoin(array2,"","","outer,lookup=>outer + ':' + lookup.toJoinedString('-')","$%2==0")
10:4-8
405:1-7
50:4-8
135:1-7
## Set Methods
all	Boolean	bool predicate(T)	
Enumerable.range(1,10).all("$<5")
false

Enumerable.range(1,10).all("$<15")
true

any	Boolean	()	
Enumerable.range(1,0).any()
false

Enumerable.range(1,10).any()
true

bool predicate(T)	
Enumerable.range(1,10).any("$==5")
true

Enumerable.range(1,10).any("$==15")
false

concat	Enumerable	T[] second	
Enumerable.range(1,5).concat(Enumerable.repeat("foo",5))
1
2
3
4
5
foo
foo
foo
foo
foo

insert	Enumerable	int index, T[] second	
Enumerable.range(1,5).insert(3,Enumerable.repeat("foo",5))
1
2
3
foo
foo
foo
foo
foo
4
5

alternate	Enumerable	T value	
Enumerable.range(1,5).alternate(-1)
1
-1
2
-1
3
-1
4
-1
5

contains	Boolean	T value	
Enumerable.range(1,5).contains(3)
true

Enumerable.range(1,5).contains(10)
false

T value, T compareSelector(T)	
Enumerable.range(1,5).Select("{test:$}").contains(3)
error

Enumerable.range(1,5).Select("{test:$}").contains(3,"$.test")
error

defaultIfEmpty	Enumerable	T defaultValue	
Enumerable.range(1,5).defaultIfEmpty("default")
1
2
3
4
5

Enumerable.range(1,0).defaultIfEmpty("default")
default

distinct	Enumerable	()	
var array = [1,412,5,3,5,412,7];
Enumerable.from(array).distinct()
1
412
5
3
7

T compareSelector(T)	
var seq = Enumerable.range(1,10).Select("{test:$%3}");
seq.distinct("$.test").select("$.test")
error

except	Enumerable	T[] second	
var array1 = [1,412,5,3,5,412,7];
var array2 = [20,12,5,5,7,310];
Enumerable.from(array1).except(array2)
1
412
3

T[] second, T compareSelector(T)	
var seq1 = Enumerable.range(1,10).select("{test:$%5}");
var seq2 = Enumerable.range(1,10).select("{test:$%2}");
seq1.except(seq2,"$.test").select("$.test")
2
3
4

intersect	Enumerable	T[] second	
var array1 = [1,412,5,3,5,412,7];
var array2 = [20,12,5,5,7,310];
Enumerable.from(array1).intersect(array2)
5
7

T[] second, T compareSelector(T)	
var seq1 = Enumerable.range(1,10).select("{test:$%5}");
var seq2 = Enumerable.range(1,10).select("{test:$%2}");
seq1.intersect(seq2,"$.test").select("$.test")
1
0

sequenceEqual	Boolean	T[] second	
Enumerable.range(1,5).sequenceEqual(Enumerable.range(1,5))
true

Enumerable.range(1,5).sequenceEqual(Enumerable.range(1,6))
false

T[] second, T compareSelector(T)	
Enumerable.range(1,10).select("{test:$%5}")
.sequenceEqual(Enumerable.range(1,10).select("{test:$%5}"),"$.test")
true

union	Enumerable	T[] second	
var array1 = [1,412,5,3,5,412,7];
var array2 = [20,12,5,5,7,310];
Enumerable.from(array1).union(array2)
1
412
5
3
7
20
12
310

T[] second, T compareSelector(T)	
var seq1 = Enumerable.range(1,5).select("{test:$}");
var seq2 = Enumerable.range(3,7).select("{test:$}");
seq1.union(seq2,"$.test").select("$.test")
1
2
3
4
5
6
7
8
9
## Ordering Methods
orderBy	OrderedEnumerable	()	
var array = [1,51,61,75,8,35,43];
Enumerable.from(array).orderBy()
1
8
35
43
51
61
75

T keySelector(T)	
var array = [{a:"a"},{a:"z"},{a:"k"},{a:"l"},{a:"m"},{a:"c"}];
Enumerable.from(array).orderBy("$.a").select("$.a")
a
c
k
l
m
z

orderByDescending	OrderedEnumerable	()	
var array = [1,51,61,75,8,35,43];
Enumerable.from(array).orderByDescending()
75
61
51
43
35
8
1

T keySelector(T)	
var array = [{a:"a"},{a:"z"},{a:"k"},{a:"l"},{a:"m"},{a:"c"}];
Enumerable.from(array).orderByDescending("$.a").select("$.a")
z
m
l
k
c
a

thenBy	OrderedEnumerable	T keySelector(T)	
var list = [
           { a: 2, b: 4, c: 1 },
           { a: 2, b: 3, c: 7 },
           { a: 2, b: 3, c: 3 },
           { a: 4, b: 7, c: 5 },
           { a: 7, b: 3, c: 2 },
           { a: 4, b: 1, c: 5 }];
Enumerable.from(list).orderBy("$.a").thenBy("$.c").thenBy("$.b")
.select("$.a + ':' + $.b + ':' + $.c")
2:4:1
2:3:3
2:3:7
4:1:5
4:7:5
7:3:2

thenByDescending	OrderedEnumerable	T keySelector(T)	
var list = [
           { a: 2, b: 4, c: 1 },
           { a: 2, b: 3, c: 7 },
           { a: 2, b: 3, c: 3 },
           { a: 4, b: 7, c: 5 },
           { a: 7, b: 3, c: 2 },
           { a: 4, b: 1, c: 5 }];
Enumerable.from(list).orderBy("$.a").thenByDescending("$.c").thenByDescending("$.b")
.select("$.a + ':' + $.b + ':' + $.c")
2:3:7
2:3:3
2:4:1
4:7:5
4:1:5
7:3:2

reverse	Enumerable	()	
Enumerable.range(1,10).reverse()
10
9
8
7
6
5
4
3
2
1

shuffle	Enumerable	()	
Enumerable.range(1,10).shuffle()
1
7
4
8
10
9
3
5
6
2
## Grouping Methods
groupBy	Enumerable<Grouping>	T keySelector(T)	
Enumerable.range(1,5).groupBy("$%2==0")
.select("$.key() + ':' + $.toJoinedString('-')")
false:1-3-5
true:2-4

T keySelector(T), T elementSelector(T)	
Enumerable.range(1,5).groupBy("$%2==0","$*10")
.select("$.key() + ':' + $.toJoinedString('-')")
false:10-30-50
true:20-40

Enumerable	T keySelector(T), T elementSelector(T), T resultSelector(T, Enumerable)	
Enumerable.range(1,5)
.groupBy("$%2==0","","key,e=>key+':'+e.toJoinedString('-')")
false:1-3-5
true:2-4

TK keySelector(T), TE elementSelector(T), TR resultSelector(T, Enumerable),TC compareSelector(TK)	
Enumerable.from([{d:new Date(2000,1,1),i:0},{d:new Date(2000,1,1),i:1}])
.groupBy("$.d","","key,e=>key+':'+e.Select('$.i').toArray()","$.toString()")
[object Object]

partitionBy	Enumerable<Grouping>	T keySelector(T)	
Enumerable.from([1,2,2,3,3,2,1,1]).partitionBy("i=>i")
.select("$.key() + ':' + $.toJoinedString('-')")
1:1
2:2-2
3:3-3
2:2
1:1-1

T keySelector(T), T elementSelector(T)	
Enumerable.from([1,2,2,3,3,2,1,1]).partitionBy("i=>i","i=>i*100")
.select("$.key() + ':' + $.toJoinedString('-')")
1:100
2:200-200
3:300-300
2:200
1:100-100

Enumerable	T keySelector(T), T elementSelector(T), T resultSelector(T, Enumerable)	
Enumerable.from([1,2,2,3,3,2,1,1])
.partitionBy("i=>i","i=>i","key,e=>key+':'+e.toJoinedString('-')")
1:1
2:2-2
3:3-3
2:2
1:1-1

TK keySelector(T), TE elementSelector(T), TR resultSelector(T, Enumerable), TC compareSelector(TK)	
Enumerable.from([{d:new Date(2000,1,1),i:0},{d:new Date(2000,1,1),i:1}])
.partitionBy("$.d","","key,e=>key+':'+e.Select('$.i').toArray()","$.toString()")
[object Object]

buffer	Enumerable<Array>	int count	
Enumerable.range(1,10).buffer(4)
1,2,3,4
5,6,7,8
9,10
## Aggregate Methods
aggregate	T	T func(T, T)	
Enumerable.range(1,5).aggregate("a,b=>a*b")
T seed, T func(T, T)	
Enumerable.range(1,10).aggregate(100,"a,b=>a+b")
T seed, T func(T, T), T resultSelector(T)	
Enumerable.range(1,10).aggregate(100,"a,b=>a+b","$*10")
average	Number	()	
Enumerable.range(1,10).average()
Number selector(T)	
Enumerable.from([{a:"foo",b:5},{a:"bar",b:20},{a:"foobar",b:10}])
.average("$.b")
count	Number	()	
Enumerable.range(1,10).count()
bool predicate(T)	
Enumerable.range(1,10).count("$>7")
max	Number	()	
Enumerable.range(1,10).max()
Number selector(T)	
Enumerable.from([{a:"foo",b:5},{a:"bar",b:20},{a:"foobar",b:10}])
.max("$.b")
min	Number	()	
Enumerable.range(1,10).min()
Number selector(T)	
Enumerable.from([{a:"foo",b:5},{a:"bar",b:20},{a:"foobar",b:10}])
.min("$.b")
maxBy	T	Number selector(T)	
Enumerable.from([{a:"foo",b:5},{a:"bar",b:20},{a:"foobar",b:10}])
.maxBy("$.b").a
minBy	T	Number selector(T)	
Enumerable.from([{a:"foo",b:5},{a:"bar",b:20},{a:"foobar",b:10}])
.minBy("$.b").a
sum	Number	()	
Enumerable.range(1,10).sum()
Number selector(T)	
Enumerable.from([{a:"foo",b:5},{a:"bar",b:20},{a:"foobar",b:10}])
.sum("$.b")
## Paging Methods
elementAt	T	int index	
Enumerable.range(1,10).elementAt(3)
4

elementAtOrDefault	T	int index, T defaultValue	
Enumerable.range(1,10).elementAtOrDefault(15,-1)
-1

first	T	()	
Enumerable.range(1,10).first()
1

bool predicate(T)	
Enumerable.range(1,10).first("$>4")
5

firstOrDefault	T	T defaultValue	
Enumerable.empty().firstOrDefault(-1)
T defaultValue, bool predicate(T)	
Enumerable.range(1,10).firstOrDefault(-1,"$>15")
error

last	T	()	
Enumerable.range(1,10).last()
10

bool predicate(T)	
Enumerable.range(1,10).last("$<4")
3

lastOrDefault	T	T defaultValue	
Enumerable.empty().lastOrDefault(-1)
T defaultValue, bool predicate(T)	
Enumerable.range(1,10).lastOrDefault(-1,"$>15")
single	T	()	
Enumerable.from("a").single()
a

bool predicate(T)	
Enumerable.range(1,10).single("$==4")
4

singleOrDefault	T	T defaultValue	
Enumerable.empty().singleOrDefault(-1)
T defaultValue, bool predicate(T)	
Enumerable.range(1,10).singleOrDefault(-1,"$==15")
error

skip	Enumerable	int count	
Enumerable.range(1,10).skip(5)
6
7
8
9
10

skipWhile	Enumerable	bool predicate(T)	
Enumerable.range(1,10).skipWhile("$<=5")
6
7
8
9
10

bool predicate(T, int index)	
Enumerable.range(1,10).skipWhile("value,index=>value+index<=5")
4
5
6
7
8
9
10

take	Enumerable	int count	
Enumerable.range(1,10).take(5)
1
2
3
4
5

takeWhile	Enumerable	bool predicate(T)	
Enumerable.range(1,10).takeWhile("$<=5")
1
2
3
4
5

bool predicate(T, int index)	
Enumerable.range(1,10).takeWhile("value,index=>value+index<=5")
1
2
3

takeExceptLast	Enumerable	()	
Enumerable.range(1,10).takeExceptLast()
1
2
3
4
5
6
7
8
9

Number count	
Enumerable.range(1,10).takeExceptLast(3)
1
2
3
4
5
6
7

takeFromLast	Enumerable	Number count	
Enumerable.range(1,10).takeFromLast(3)
8
9
10

indexOf	int	T item	
Enumerable.range(1,10).indexOf(3)
2

Enumerable.range(1,10).indexOf(15)
-1

lastIndexOf	int	T item	
Enumerable.from([1,2,3,2,5]).lastIndexOf(2)
3

Enumerable.from([1,2,3,2,5]).lastIndexOf(20)
-1
## Convert Methods
toArray	Array	()	
Enumerable.range(1,10).toArray()
1,2,3,4,5,6,7,8,9,10

toLookup	Lookup	TKey keySelector(T)	
var lookup = Enumerable.from(["temp.xls", "temp.pdf", "temp.jpg", "temp2.pdf"])
.toLookup("$.match(/\\.(.+$)/)[1]");
lookup.toEnumerable().select("$.key() + ' : ' + $.toArray()")
xls : temp.xls
pdf : temp.pdf,temp2.pdf
jpg : temp.jpg

TKey keySelector(T), TElement elementSelector(T)	
var lookup = Enumerable.from(["temp.xls", "temp.pdf", "temp.jpg", "temp2.pdf"])
.toLookup("$.match(/\\.(.+$)/)[1]","$.match(/(.+)\\.[^.]+$/)[1]");
lookup.toEnumerable().select("$.key() + ' : ' + $.toArray()")
xls : temp
pdf : temp,temp2
jpg : temp

TKey keySelector(T), TElement elementSelector(T), TCompare compareSelector(TKey)	
var lookup = Enumerable.from(["temp.xls", "temp.pdf", "temp.jpg", "temp2.pdf"])
.toLookup("","","$.match(/\\.(.+$)/)[1]");
lookup.toEnumerable().select("$.key() + ' : ' + $.toArray()")
temp.xls : temp.xls
temp.pdf : temp.pdf,temp2.pdf
temp.jpg : temp.jpg

toObject	Object	String keySelector(T), T elementSelector(T)	
var obj = Enumerable.range(1,10).select("value,index=>{id:'id_' + index,value:value}")
.toObject("$.id","$.value");
Enumerable.from(obj).select("$.key + ':' + $.value")
id_0:1
id_1:2
id_2:3
id_3:4
id_4:5
id_5:6
id_6:7
id_7:8
id_8:9
id_9:10

toDictionary	Dictionary	TKey keySelector(T), TElement elementSelector(T)	
var dict = Enumerable.range(1,10).select("value,index=>{id:'id_' + index,value:value}")
.toDictionary("$.id","$.value");
dict.toEnumerable().select("$.key + ':' + $.value")
id_0:1
id_1:2
id_2:3
id_3:4
id_4:5
id_5:6
id_6:7
id_7:8
id_8:9
id_9:10

TKey keySelector(T), TElement elementSelector(T), TCompare compareSelector(TKey)	
var dict = Enumerable.range(1,10).select("value,index=>{id:'id_' + index,value:value}")
.toDictionary("$","$.value","$;id");
dict.toEnumerable().select("$.key.id + ':' + $.value")
id_0:1
id_1:2
id_2:3
id_3:4
id_4:5
id_5:6
id_6:7
id_7:8
id_8:9
id_9:10

toJSONString	String	()	
// toJSONString only work Native JSON support browser or include json2.js
Enumerable.from([{Foo:1, Bar:'z'},{Foo:5, Bar:null}]).toJSONString()
[{"Foo":1,"Bar":"z"},{"Foo":5,"Bar":null}]

TResult replacer(TKey, TValue)	
Enumerable.from(["a","b","c"])
.toJSONString(function(k,v){return (typeof v === 'object') ? v : v.toString().toUpperCase()})
["A","B","C"]

TResult replacer(TKey, TValue), Number space	
Enumerable.range(1, 5).toJSONString(null, 4)
[
    1,
    2,
    3,
    4,
    5
]

toJoinedString	String	()	
Enumerable.range(0,10).toJoinedString()
0123456789

String separator	
Enumerable.range(0,10).toJoinedString("-")
0-1-2-3-4-5-6-7-8-9

String separator, T selector(T)	
Enumerable.from([{k:"foo"},{k:"bar"}]).toJoinedString("-","$.k")
foo-bar
## Action Methods
doAction	Enumerable	void action(T)	
Enumerable.range(1,10).doAction(function(i){
    document.write('do:'+ i +'|');})
 .where("$%2==0")
do:1|do:2|2
do:3|do:4|4
do:5|do:6|6
do:7|do:8|8
do:9|do:10|10

void action(T, index)	
Enumerable.range(1,10).doAction(function(value,index){
    document.write("do:" + index + '-' + value + "<br/>");})
.orderBy("").take(2)
do:0-1
do:1-2
do:2-3
do:3-4
do:4-5
do:5-6
do:6-7
do:7-8
do:8-9
do:9-10
1
2

forEach	void	void action(T)	
Enumerable.range(1,10).forEach(function(i){
    document.write(i);})
12345678910

void action(T, index)	
Enumerable.range(1,10).forEach(function(value,index){
    document.write(index + ':' + value + "<br/>");})
0:1
1:2
2:3
3:4
4:5
5:6
6:7
7:8
8:9
9:10

bool func(T)	
Enumerable.range(1, 10).forEach(function(i)
{
    if (i % 2 == 0) return; // continue
    if (i > 6) return false; // break
    document.write(i + "<br/>");
})
1
3
5

bool func(T, index)	
Enumerable.repeat("aaa", 10).forEach(function(s,index)
{
    if (index % 2 == 0) return; // continue
    if (index > 6) return false; // break
    document.write(index + s + "<br/>");
})
1aaa
3aaa
5aaa

write	void	()	
Enumerable.range(1,10).write()
12345678910

String separator	
Enumerable.range(1,10).write("-")
1-2-3-4-5-6-7-8-9-10

String separator, T selector(T)	
Enumerable.from([{a:"foo",b:1},{a:"bar",b:3}])
.write("-","$.a + ':' + $.b")
foo:1-bar:3

writeLine	void	()	
Enumerable.range(1,10).writeLine()
1
2
3
4
5
6
7
8
9
10

T selector(T)	
Enumerable.from([{a:"foo",b:1},{a:"bar",b:3}])
.writeLine("$.a + ':' + $.b")
foo:1
bar:3

force	void	()	
Enumerable.range(1,10).trace().force()
## Functional Methods
letBind	Enumerable	Enumerable<TR> func(Enumerable<T>)	
Enumerable.range(1,10).letBind(function(x){return x.zip(x.skip(1),"x,y=>x + ':' + y")})
1:2
2:3
3:4
4:5
5:6
6:7
7:8
8:9
9:10

share	Enumerable	()	
var share = Enumerable.range(1,10).share();
share.take(4).writeLine();
document.write("--- <br>");
share.skip(2)
1
2
3
4
--- 
7
8
9
10

memoize	Enumerable	()	
var mem = Enumerable.range(1,10)
.doAction("document.write('--->' + $ + '<br>')").memoize();
mem.where("$%2==0").writeLine();
document.write("--- <br>");
mem.where("$%2==0")
--->1
--->2
2
--->3
--->4
4
--->5
--->6
6
--->7
--->8
8
--->9
--->10
10
--- 
2
4
6
8
10
## Error Handling Methods
catchError	Enumerable	void handler(Error)	
Enumerable.range(1,10).select(function(i){
    if(i == 5) throw new Error("enumerable_error"); else return i;})
.catchError("document.write($.message)")
1
2
3
4
enumerable_error

finallyAction	Enumerable	void finallyAction()	
Enumerable.range(1,5).finallyAction(function(){document.write("finally")})
1
2
3
4
5
finally
## For Debug Methods
trace	Enumerable	()	
// trace is output to console.log
Enumerable.range(1,10).trace().force()
String message	
Enumerable.range(1,10).trace("Gen").where("$%3==0").trace("Filtered").force()
String message, T selector(T)	
Enumerable.from([{a:"foo",b:1},{a:"bar",b:3}])
.trace("Gen","$.a").force()
## DisposableEnumerable(inherit Eunmerable)
dispose	void	()	
Enumerable.range(1,10).share().dispose()
## Grouping(inherit Eunmerable)
key	TKey	()	
Enumerable.from([{id:"foo",x:10},{id:"bar",x:20},{id:"foo",x:100}])
.groupBy("$.id").toArray()[0] // grouping
.key()
foo
## Utils
createLambda	Function	null/undefined	
Enumerable.Utils.createLambda()
function (x) { return x; }

Function expression	
Enumerable.Utils.createLambda(function(x){ return x % 2 == 0})
function (x){ return x % 2 == 0}

string expression	
Enumerable.Utils.createLambda("")
function (x) { return x; }

Enumerable.Utils.createLambda("x, y => x + y")
function anonymous(x, y
/**/) {
return  x + y
}

Enumerable.Utils.createLambda("$ * $$ * $$$")
createEnumerable	Enumerable	Func<IEnumerator> getEnumerator	
Enumerable.Utils.createEnumerable(function(){ return Enumerable.Utils.createEnumerator(); })
[object Object]

createEnumerator	Enumerable	Action initialize, Action tryGetNext, Action dispose	
var enumerator;
Enumerable.Utils.createEnumerator(
    function(){ enumerator = Enumerable.range(1,10).getEnumerator(); },
    // tryGetNext's "this" is yielder, it have yieldReturn and yieldBreak
    function(){ return (enumerator.moveNext()) 
                    ? this.yieldReturn(enumerator.current())
                    : this.yieldBreak();},
    function(){ enumerator.dispose(); })
error

extendTo	void	Constructor type	
Enumerable.Utils.extendTo(Array)
## IEnumerator
getEnumerator	IEnumerator	()	
Enumerable.range(1,10).getEnumerator()
[object Object]

moveNext	Boolean	()	
Enumerable.range(1,10).getEnumerator().moveNext()
true

current	T	()	
Enumerable.range(1,10).getEnumerator().current()
dispose	void	()	
Enumerable.range(1,10).getEnumerator().dispose()
## Dictionary
add	void	TKey key, TValue value	
Enumerable.empty().toDictionary().add(1, 'aaa')
get	TValue	TKey key	
Enumerable.empty().toDictionary().get(1)
set	Boolean	TKey key, TValue value	
Enumerable.empty().toDictionary().set(1, 'zzz')
false

contains	Boolean	TKey key	
Enumerable.empty().toDictionary().contains(1)
false

clear	void	()	
Enumerable.empty().toDictionary().clear()
remove	void	TKey key	
Enumerable.empty().toDictionary().remove(1)
count	Number	()	
Enumerable.empty().toDictionary().count()
0

toEnumerable	Enumerable	()	
var dict = Enumerable.empty().toDictionary();
dict.add("foo", 10); dict.add("bar", 200);
dict.toEnumerable().select("$.key + ':' + $.value")
foo:10
bar:200

## Lookup
- **get**	
```javascript
Enumerable.from([{x:1,s:'a'},{x:1,s:'z'}]).toLookup("$.x").get(1).select("$.x + ':' + $.s")
//=> 1:a 1:z
```

- **contains**
```javascript
Enumerable.from([{x:1,s:'a'},{x:1,s:'z'}]).toLookup("$.x").contains(1)
//=> true
```

- **count**
```javascript
Enumerable.range(1,5).toLookup().count()
//=> 5
```

- **toEnumerable**
```javascript	
Enumerable.from([{a:1,s:'foo'},{a:1,s:'bar'},{a:2,s:'zzzzz'}])
.toLookup("$.a").toEnumerable().select("$.key() + ':' + $.select('$.s').toJoinedString('-')")
//=> 1:foo-bar 2:zzzzz
```

## jQuery Extension(linq.jquery.js)
- **tojQuery**
```javascript
// Enumerable.repeat("foo",10).tojQuery()
```

- **tojQueryAsArray**
```javascript
// Enumerable.repeat("foo",10).tojQueryAsArray()
```

- **toEnumerable**
```javascript
// $("div").toEnumerable()
```

## RxJS Extension(linq.rx.js)
- **toObservable**
```javascript
// Enumerable.range(1,10).toObservable()
```

- **toEnumerable**
```javascript	
// Rx.Observable.range(1,10).toEnumerable()
```