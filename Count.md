
```ts
let countAirportsResource = this.airportsService.entities().count();
```

## entity

```ts
countAirportsResource.fetch().subscribe(count => console.log(count));
```