```
var array = [ "a", "b", "c" ];

!!~array.indexOf("a");
// true
```
***
```
var num = 2.5;
parseInt( num, 10 );

// is the same as...
~~num;
num >> 0;
num >>> 0;
```
***