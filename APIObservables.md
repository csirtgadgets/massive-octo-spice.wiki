- [Get a single Observable](#get-a-single-observable)
- [Get a list of observables](#get-a-list-of-observables)

Parameters:

Name | Type | Description
---|----|---
limit|int32|Limit's the number of results. Default: ``500``
since|string|Filters out any observables before the given time. This is a timestamp in ISO 8601 format: YYYY-MM-DDTHH:MM:SSZ.

#### Get a single observable
```
GET /observable/:id
```

#### Get a list of observables
```
GET /observable/:observable
```

#### Get a list of observables by tag
```
GET /tag/:tag
```

#### Get a list of observables by type
```
GET /otype/:otype
```