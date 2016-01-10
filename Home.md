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
***
RESTful services:
* addressability
* statelessness

A resource is a source of representations, and a representation is just some data about
the current state of a resource.

Http HEAD method is used to retrieve resource metadata representation without downloading entity body.
Http OPTIONS methodis used to check which HTTP methods this reource supports. As a response client receive header "Allow: GET, POST, ..."

The difference between PUT and POST
is this: the client uses PUT when it’s in charge of deciding which URI the new resource
should have. The client uses POST when the server is in charge of deciding which URI
the new resource should have.

The response of POST request usually has an HTTP status code of 201
(“Created”). Its Location header contains the URI of the newly created subordinate
resource.

When correctly used, GET and HEAD requests are safe. GET, HEAD, PUT
and DELETE requests are idempotent.A GET or HEAD request is a request to read some data, not a request to change any
server state. The client can make a GET or HEAD request 10 times and it’s the same
as making it once, or never making it at all.

Resource is idempotent if making one request is the same as making a series of identical requests. The second and subsequent requests leave the
resource state in exactly the same state as the first request did. POST is neither safe nor idempotent.