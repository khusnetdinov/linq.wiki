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
## Set Methods
## Ordering Methods
## Grouping Methods
## Aggregate Methods
## Paging Methods
## Convert Methods
## Action Methods
## Functional Methods
## Error Handling Methods
## For Debug Methods
## DisposableEnumerable(inherit Eunmerable)
## Grouping(inherit Eunmerable)
## Utils
## IEnumerator
## Dictionary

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