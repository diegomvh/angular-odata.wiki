
```ts
let airportsResource = this.airportsService.entities();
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