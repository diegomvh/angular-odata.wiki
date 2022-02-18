
## `fetch`

```ts
let airports = this.airportsService.entities();

airports.fetch().subscribe(({ entities, annots }) => {
  console.log('Airports: ', entities);
  console.log('Annotations: ', annots);
});
```