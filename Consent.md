## Provide Consent

### Usage
Only [`Consent`](https://www.hl7.org/fhir/consent.html) resources using profiles listed bellow are supported.

#### Supported Profiles

Profile | Description
--------|------------
[Do-Not-Resuscitate Order](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/do-not-resuscitate-order) | A do-not-resuscitate (DNR) order.

### create

```
POST [base]/Consent
```

### update

```
PUT [base]/Consent/[id]
```

```
PUT [base]/Consent?[parameters]
```

## Find Consent

### read

```
GET [base]/Consent/[id]
```

### vread

```
GET [base]/Consent/[id]/_history/[vid]
```

### search

```
GET [base]/Consent{?[parameters]}
```

## Search Parameters

The list of search parameters for this resource is available [here](https://www.hl7.org/fhir/consent.html#search).