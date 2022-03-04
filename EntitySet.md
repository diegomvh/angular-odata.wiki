
```ts
let airportsResource = this.airportsService.entities();
```

## entity

```ts
let airportResource = airportsResource.entity('ARD');
```

## action

```ts
let actionResource = airportsResource.action('Default.Action');
```

## function

```ts
let functionResource = airportsResource.function('Default.Function');
```

## count

```ts
let countResource = airportsResource.count();
```

## cast

```ts
let castResource = airportsResource.cast('Type');
```

## create

```ts
airportsResource.create(airport).subscribe();
```

## fetch

```ts
airportsResource.fetch().subscribe(({ entities, annots }) => {
  console.log('Airports: ', entities);
  console.log('Annotations: ', annots);
});
```

## fetchEntities

```ts
airportsResource.fetchEntities().subscribe((airports) => {
  console.log('Airports: ', airports);
});
```

## fetchCollection

```ts
airportsResource.fetchCollection().subscribe((col) => {
  console.log('Airports: ', col.models());
});
```

## fetchAll

```ts
airportsResource.fetchAll().subscribe((airports) => {
  console.log('Airports: ', airports);
});
```