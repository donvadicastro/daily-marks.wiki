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

Node - send different responses based on requested content type
```
app.get('/', function(req, res) {
    res.format({
        'text/plain': function() {
            res.send('Plain text');
        },
        'text/html': function() {
            res.send('<b>welcome</b>');
        },
        'application/json': function() {
            res.json({ message: 'welcome' });
        },
        'default': function() {
            res.send(406, 'Not Acceptable');
        }
    });
});
```