## Provide Procedure

### Usage
Only [`Condition`](https://www.hl7.org/fhir/condition.html) resources using profiles listed bellow are supported.

#### Supported Profiles

Profile | Description
--------|------------
[Apheresis](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/apheresis) | Apheresis procedures.
[Dialysis](https://simplifier.net/forschungsnetzcovid-19/dialysis) | Dialysis procedures.
[Extracorporeal membrane oxygenation](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/extracorporeal-membrane-oxygenation) | Extracorporeal membrane oxygenation (ECMO) procedures.
[Profile - Procedure - Prozedur](https://www.medizininformatik-initiative.de/fhir/core/modul-prozedur/StructureDefinition/Procedure) |
[Prone Position](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/prone-position) | Placing the patient in prone position.
[Radiology Procedures](https://simplifier.net/forschungsnetzcovid-19/radiologyprocedures) | Records the details of radiological imaging procedures performed on the patient.
[Respiratory Therapies](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/respiratory-therapies) | Respiratory therapies as a risk factor for a severe course of an infection with SARS-Cov-2

### create

```
POST [base]/Procedure
```

### update

```
PUT [base]/Procedure/[id]
```

```
PUT [base]/Procedure?[parameters]
```

## Find Procedure

### read

```
GET [base]/Procedure/[id]
```

### vread

```
GET [base]/Procedure/[id]/_history/[vid]
```

### search

```
GET [base]/Procedure{?[parameters]}
```

## Search Parameters

The list of search parameters for this resource is available [here](https://www.hl7.org/fhir/procedure.html#search).