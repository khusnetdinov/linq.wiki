# Linq.js Reference

## Generating Methods

- **choice**
```javascript
Enumerable.choice("a","b","c","d").take(10) #=> caaadbbdbb
Enumerable.choice(["a","b","c","d"]).take(10) #=> cdabcadadd
Enumerable.choice(Enumerable.range(1,3)).take(10) #=> 3222111331
```

- **cycle** 
```javascript
Enumerable.cycle(1,"foo",true).take(10) #=> 1 foo true 1 foo true 1 foo true 1
Enumerable.cycle([1,"foo",true]).take(10) #=> 1 foo true 1 foo true 1 foo true 1
```

