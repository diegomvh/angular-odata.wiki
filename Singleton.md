```ts
let airportsResource = this.airportsService.entities();
let airportResource = airportsResource.entity('RDA');
```
## create

```ts
airportResource.create(airport).subscribe();
```

## update

```ts
airportResource.update(airport).subscribe();
```

## modify

```ts
airportResource.modify(airport).subscribe();
```

## destroy

```ts
airportResource.destroy().subscribe();
```

## fetch

```ts
airportResource.fetch().subscribe(({ entity, annots }) => {
  console.log('Airport: ', entity);
  console.log('Annotations: ', annots);
});
```

## fetchEntity

```ts
airportResource.fetchEntity().subscribe((airport) => {
  console.log('Airport: ', airport);
});
```

## fetchModel

```ts
airportResource.fetchModel().subscribe((model) => {
  console.log('Airport: ', model);
});
```