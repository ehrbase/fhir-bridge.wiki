## Provide Observation

### Profiles

Profile | Description
--------|------------
[Patient](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/Patient) | Covers demographic data about the patient

### create

```
POST [base]/Patient
```

### update

```
PUT [base]/Patient/[id]
```

```
PUT [base]/Patient?[parameters]
```

## Find Observation

### read

```
GET [base]/Patient/[id]
```

### vread

```
GET [base]/Patient/[id]/_history/[vid]
```

### search

```
GET [base]/Patient{?[parameters]}
```