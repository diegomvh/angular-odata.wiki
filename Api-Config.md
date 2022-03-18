```typescript
import { ApiConfig, EDM_PARSERS, ODataInStorageCache } from 'angular-odata';

//#region ODataApi Imports
import { NorthwindModelSchema } from './NorthwindModel/northwindmodel.schema';
import { ModelSchema } from './ODataWebExperimental/Northwind/Model/model.schema';
//#endregion

export const NorthwindConfig = {
  serviceRootUrl: 'https://services.odata.org/V4/Northwind/Northwind.svc/',
  name: 'Northwind',
  // '4.0', '3.0', '2.0'
  version: '4.0',
  creation: new Date(),
  default: true,
  cache: new ODataInMemoryCache({timeout: 60}),
  errorHandler: (error: HttpErrorResponse) => {
    if (error.status === 400) {
      let odataError = // Handle OData Server Errors
      return throwError(odataError);
    }
    return throwError(error);
  },
  options: {
    stringAsEnum: true,
    withCredentials: true,
    headers: {...},
    params: {...},
    // 'cache-first' | 'cache-and-network' | 'network-only' | 'no-cache' | 'cache-only'
    fetchPolicy: 'cache-and-network',
    etag: {
      ifMatch: true,
      ifNoneMatch: false
    },
    accept: {
      // 'minimal' | 'full' | 'none'
      metadata: 'minimal',
      ieee754Compatible: true,
    },
    prefer: {
      maxPageSize: 10,
      return: 'representation',
      continueOnError: false,
      includeAnnotations: '*'
    },
    stripMetadata: 'minimal',
    bodyQueryOptions: ['filter', 'select'],
    deleteRefBy: 'path',
    nonParenthesisForEmptyParameterFunction: false
  },
  schemas: [
    NorthwindModelSchema,
    ModelSchema
  ],
  parsers: EDM_PARSERS
} as ApiConfig;
```

## serviceRootUrl

## name

## version

## creation

## default

## cache

[More About Cache](cache)

## errorHandler

## options

### stringAsEnum

### withCredentials

### headers

### params

### fetchPolicy

### etag

#### ifMatch

[Oasis](http://docs.oasis-open.org/odata/odata/v4.0/errata02/os/complete/part1-protocol/odata-v4.0-errata02-os-part1-protocol-complete.html#_Toc406398229)

#### ifNoneMatch

[Oasis](http://docs.oasis-open.org/odata/odata/v4.0/errata02/os/complete/part1-protocol/odata-v4.0-errata02-os-part1-protocol-complete.html#_Toc406398230)

### accept

#### metadata

[Oasis](http://docs.oasis-open.org/odata/odata-json-format/v4.01/odata-json-format-v4.01.html#sec_RequestingtheJSONFormat)

#### ieee754Compatible

#### streaming

### prefer

#### maxPageSize

[Oasis](http://docs.oasis-open.org/odata/odata/v4.0/errata02/os/complete/part1-protocol/odata-v4.0-errata02-os-part1-protocol-complete.html#_Toc406398238)

#### return

[Oasis](http://docs.oasis-open.org/odata/odata/v4.0/errata02/os/complete/part1-protocol/odata-v4.0-errata02-os-part1-protocol-complete.html#_Toc406398240)

#### continueOnError

[Oasis](http://docs.oasis-open.org/odata/odata/v4.0/errata02/os/complete/part1-protocol/odata-v4.0-errata02-os-part1-protocol-complete.html#_Toc406398236)

#### includeAnnotations

[Oasis](http://docs.oasis-open.org/odata/odata/v4.0/errata02/os/complete/part1-protocol/odata-v4.0-errata02-os-part1-protocol-complete.html#_Toc406398237)

### stripMetadata

### bodyQueryOptions

[Oasis](http://docs.oasis-open.org/odata/odata/v4.01/odata-v4.01-part2-url-conventions.html#sec_PassingQueryOptionsintheRequestBody)

### deleteRefBy

[Issue](https://github.com/OData/WebApi/issues/1974)

[Issue](https://github.com/OData/WebApi/issues/1647)

### nonParenthesisForEmptyParameterFunction

[Issue](https://github.com/OData/AspNetCoreOData/issues/171)