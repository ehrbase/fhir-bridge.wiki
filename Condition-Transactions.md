## Provide Conditon

### Usage
Compliant [`Condition`](https://www.hl7.org/fhir/condition.html) resources are supported as well as the ones using profiles listed bellow.

#### Profiles

### Profiles

Profile | Description
--------|------------
[Cardiovascular Diseases](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/cardiovascular-diseases) | Cardiovascular diseases as a risk factor for a severe course of an infection with SARS-CoV-2.
[Chronic Kidney Diseases](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/chronic-kidney-diseases) | Chronic kidney diseases as a risk factor for a severe course of an infection with SARS-CoV-2.
[Chronic Liver Diseases](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/chronic-liver-diseases) | Chronic liver diseases as a risk factor for a severe course of an infection with SARS-CoV-2.
[Chronic Lung Diseases](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/chronic-lung-diseases) | Chronic lung diseases as a risk factor for a severe course of an infection with SARS-CoV-2.
[Chronic Neurological or Mental Diseases](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/chronic-neurological-mental-diseases) | Chronic neurological or mental diseases as a risk factor for a severe course of an infection with SARS-CoV-2.
[Complications of Covid-19](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/complications-covid-19) | Complications in the context of Covid-19.
[Dependence on Ventilator](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/dependence-on-ventilator) | Ventilator dependence of a patient.
[Diabetes Mellitus](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/diabetes-mellitus) | Diabetes mellitus as a risk factor for a severe course of an infection with SARS-CoV-2.
[Diagnosis Covid-19](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/diagnosis-covid-19) | Profile to capture the diagnosis of disease caused by 2019 novel coronavirus. Includes the stage at diagnosis.
[Gastrointestinal Ulcers](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/gastrointestinal-ulcers) | Gastrointestinal ulcers as a risk factor for a severe course of an infection with SARS-CoV-2.
[History of Organ Recipient](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/organ-recipient) | History of being a tissue or organ recipient.
[Human Immunodeficiency Virus Infection](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/human-immunodeficiency-virus-infection) | HIV infection as a risk factor for a severe course of an infection with SARS-CoV-2.
[Malignant Neoplastic Disease](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/malignant-neoplastic-disease) | Malignant neoplastic diseases as a risk factor for a severe course of an infection with SARS-CoV-2.
[Rheumatological Immunological Diseases](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/rheumatological-immunological-diseases) | Rheumatological immunological diseases as a risk factor for a severe course of an infection with SARS-CoV-2.
[Symptoms Covid-19](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/symptoms-covid-19) | Symptoms of Covid-19.

### create

```
POST [base]/Condition
```

### update

```
PUT [base]/Condition/[id]
```

```
PUT [base]/Condition?[parameters]
```

## Find Condition

### read

```
GET [base]/Condition/[id]
```

### vread

```
GET [base]/Condition/[id]/_history/[vid]
```

### search

```
GET [base]/Condition{?[parameters]}
```

## Search Parameters

The list of search parameters for this resource is available [here](https://www.hl7.org/fhir/condition.html#search).