npm init: to generate defaults and skip all questions use `npm init --yes`
***
A backing service is any service the app consumes over the network as part of its normal operation. Examples include datastores (such as MySQL or CouchDB). Each distinct backing service is a resource. For example, a MySQL database is a resource.
***
Make it a habit to update dependencies on a weekly basis. For this, you can use npm outdated or the [ncu](https://www.npmjs.com/package/npm-check-updates) package.

https://blog.risingstack.com/how-to-become-a-better-node-js-developer-in-2016
***
A benchmarking library that supports high-resolution timers & returns statistically significant results.
[http://benchmarkjs.com/](http://benchmarkjs.com/)

```javascript
var suite = new Benchmark.Suite;

// add tests
suite.add('RegExp#test', function() {
  /o/.test('Hello World!');
})
.add('String#indexOf', function() {
  'Hello World!'.indexOf('o') > -1;
})
.add('String#match', function() {
  !!'Hello World!'.match(/o/);
})
// add listeners
.on('cycle', function(event) {
  console.log(String(event.target));
})
.on('complete', function() {
  console.log('Fastest is ' + this.filter('fastest').map('name'));
})
// run async
.run({ 'async': true });
```