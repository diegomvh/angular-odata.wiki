```ts
let airportsResource = this.airportsService.entities();
let airportResource = airportsResource.entity('RDA');
```

## key

```ts
let newAirportResource = airportResource.key('RAD');
```

## keys

```ts
let newAirportResource = airportResource.keys(['RAD', 'ERD']);
```

## media

```ts
let mediaAirportResource = airportResource.media();
```

## navigationProperty

```ts
let navResource = airportResource.navigationProperty('nav');
```

## property

```ts
let propResource = airportResource.property('prop');
```

## action

```ts
let actionResource = airportResource.action('Default.Action');
```

## function

```ts
let functionResource = airportResource.function('Default.Function');
```

## cast

```ts
let castResource = airportResource.cast('Type');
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