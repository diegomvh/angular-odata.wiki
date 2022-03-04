```ts
let airportsResource = this.airportsService.entities();
let actionAirportsResource = airportsResource.action('Default.Action');
let actionAirportResource = airportsResource.entity('ARD').action('Default.Action');
```

## callProperty

```ts
actionAirportsResource.callProperty().subscribe();
```

## callEntity

```ts
actionAirportsResource.callEntity().subscribe();
```

## callModel

```ts
actionAirportsResource.callModel().subscribe();
```

## callEntities

```ts
actionAirportsResource.callEntities().subscribe();
```

## callCollection

```ts
actionAirportsResource.callCollection().subscribe();
```