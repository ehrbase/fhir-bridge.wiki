## Provide DiagnosticReport

### Usage
Only [`DiagnosticReport`](https://www.hl7.org/fhir/diagnosticreport.html) resources using profiles listed bellow are supported.

#### Supported Profiles

Profile | Description
--------|------------
[DiagnosticReport - Laborbefund](https://www.medizininformatik-initiative.de/fhir/core/modul-labor/StructureDefinition/DiagnosticReportLab) | 
[Diagnostic Report Radiology](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/diagnostic-report-radiology) | Radiological findings in the context of an infection with SARS-CoV-2.

### create

```
POST [base]/DiagnosticReport
```

### update

```
PUT [base]/DiagnosticReport/[id]
```

```
PUT [base]/DiagnosticReport?[parameters]
```

## Find DiagnosticReport

### read

```
GET [base]/DiagnosticReport/[id]
```

### vread

```
GET [base]/DiagnosticReport/[id]/_history/[vid]
```

### search

```
GET [base]/DiagnosticReport{?[parameters]}
```

## Search Parameters

The list of search parameters for this resource is available [here](https://www.hl7.org/fhir/diagnosticreport.html#search).