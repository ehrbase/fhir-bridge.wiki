## Provide Patient

### Usage
Only [`Patient`](https://www.hl7.org/fhir/patient.html) resources using profiles listed bellow are supported.

#### Supported Profiles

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

## Find Patient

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

## Search Parameters

The list of search parameters for this resource is available [here](https://www.hl7.org/fhir/patient.html#search).