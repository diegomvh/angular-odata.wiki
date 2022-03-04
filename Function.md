```ts
let airportsResource = this.airportsService.entities();
let functionAirportsResource = airportsResource.function('Default.Function');
let functionAirportResource = airportsResource.entity('ARD').function('Default.Function');
```

## callProperty

```ts
functionAirportsResource.callProperty().subscribe();
```

## callEntity

```ts
functionAirportsResource.callEntity().subscribe();
```

## callModel

```ts
functionAirportsResource.callModel().subscribe();
```

## callEntities

```ts
functionAirportsResource.callEntities().subscribe();
```

## callCollection

```ts
functionAirportsResource.callCollection().subscribe();
```