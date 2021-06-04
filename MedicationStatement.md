## Provide MedicationStatement

### Usage
Only [`MedicationStatement`](https://www.hl7.org/fhir/medicationstatement.html) resources using profiles listed bellow are supported.

#### Supported Profiles

Profile | Description
--------|------------
[Pharmacological Therapy](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/pharmacological-therapy) | Pharmacological therapy in the context of Covid-19.
[Pharmacological Therapy ACE Inhibitors](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/pharmacological-therapy-ace-inhibitors) | Pharmacological therapy using ACE inhibitors in the context of Covid-19.
[Pharmacological Therapy Anticoagulants](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/pharmacological-therapy-anticoagulants) | Pharmacological therapy using anticoagulants in the context of Covid-19.
[Pharmacological Therapy Immunoglobulins](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/pharmacological-therapy-immunoglobulins) | Pharmacological therapy using immunoglobulins in the context of Covid-19.

### create

```
POST [base]/MedicationStatement
```

### update

```
PUT [base]/MedicationStatement/[id]
```

```
PUT [base]/MedicationStatement?[parameters]
```

## Find MedicationStatement

### read

```
GET [base]/MedicationStatement/[id]
```

### vread

```
GET [base]/MedicationStatement/[id]/_history/[vid]
```

### search

```
GET [base]/MedicationStatement{?[parameters]}
```

## Search Parameters

The list of search parameters for this resource is available [here](https://www.hl7.org/fhir/medicationstatement.html#search).