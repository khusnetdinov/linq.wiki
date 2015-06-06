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
Enumerable.range(10,5,3) #=> 10 13 16 19 22
```
