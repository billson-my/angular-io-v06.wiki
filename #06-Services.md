Finding:

[Observable data](https://v6.angular.io/tutorial/toh-pt4#observable-data)

HeroService.getHeroes() must have an asynchronous signature of some kind.


It can take a callback.

It could return a Promise.

It could return an Observable.


In this tutorial, HeroService.getHeroes() will return an Observable in part because it will eventually use the Angular HttpClient.get method to fetch the heroes and HttpClient.get() returns an Observable.

