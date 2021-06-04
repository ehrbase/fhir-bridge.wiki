## Provide Observation

### Usage
Only [`Observation`](https://www.hl7.org/fhir/observsation.html) resources using profiles listed bellow are supported.

#### Supported Profiles

Profile | Description
--------|------------
[Blood Gas Panel](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/blood-gas-panel) | Blood gas panel is a grouper observation with references to the individual measurements as separate observations.
[Blood Pressure](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/blood-pressure) | The blood pressure of a patient.
[Body Height](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/body-height) | Body Height of a patient.
[Body Temperature](http://hl7.org/fhir/StructureDefinition/bodytemp) | FHIR Body Temperature Profile.
[Body Weight](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/body-weight) | Body Weight of a patient.
[Clinical Frailty Scale Score](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/frailty-score) | Clinical Frailty Scale score.
[Discharge Disposition](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/discharge-disposition) | The type of discharge from a hospital or care facility.
[FiO2](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/inhaled-oxygen-concentration) | Fraction of inspired oxygen.
[Heart Rate](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/heart-rate) | Heart rate of a patient.
[History Of Travel](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/history-of-travel) | A patient's history of travel.
[Interventional Clinical Trial Participation](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/interventional-clinical-trial-participation) | This observation captures if the patient participated in one or more interventional clinical trials.
[Known Exposure to Covid-19](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/known-exposure) | Contact with persons suffering from COVID-19.
[Observation - Laboruntersuchung](https://www.medizininformatik-initiative.de/fhir/core/modul-labor/StructureDefinition/ObservationLab) | 
[Oxygen Saturation](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/oxygen-saturation) | Oxygen saturation of a patient.
[PaCO2](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/carbon-dioxide-partial-pressure) | Carbon dioxide partial pressure in blood.
[PaO2](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/oxygen-partial-pressure) | Oxygen partial pressure in blood.
[Patient in ICU](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/patient-in-icu) | This observation captures if the patient is currently treated in the intensive care unit.
[pH](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/pH) | pH-value of Blood.
[Pregnancy Status](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/pregnancy-status) | This profile constrains the Observation resource to represent the pregnancy status.
[Respiratory Rate](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/respiratory-rate) | Respiratory rate of a patient.
[SARS-CoV-2 (COVID-19) Ab panel - Serum or Plasma by Immunoassay](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/sars-cov-2-ab-pnl-ser-pl-ia) | SARS-CoV-2 (COVID-19) Ab panel - Serum or Plasma by Immunoassay.
[SARS-CoV-2 Nachweis](https://charite.infectioncontrol.de/fhir/core/StructureDefinition/CoronavirusNachweisTest) | Dieses Profil beschreibt die Tests zum Nachweis des Virus SARS-CoV-2 oder der Antikörper gegen SARS-CoV-2.
[Sars-CoV-2-RT-PCR](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/sars-cov-2-rt-pcr) | Qualitative detection of SARS-CoV-2 in respiratory specimens by RT-PCR.
[SOFA Score](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/sofa-score) | Observation to capture the SOFA score. Based on: Vincent JL, Moreno R, Takala J, et al. The SOFA (Sepsis-related Organ Failure Assessment) score to describe organ dysfunction/failure. On behalf of the Working Group on Sepsis-Related Problems of the European Society of Intensive Care Medicine. Intensive Care Med. 1996;22(7):707-710. doi:10.1007/BF01709751.
[Smoking Status](https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/smoking-status) | Tobacco use assessment.

### create

```
POST [base]/Observation
```

### update

```
PUT [base]/Observation/[id]
```

```
PUT [base]/Observation?[parameters]
```

## Find Observation

### read

```
GET [base]/Observation/[id]
```

### vread

```
GET [base]/Observation/[id]/_history/[vid]
```

### search

```
GET [base]/Observation{?[parameters]}
```

## Search Parameters

The list of search parameters for this resource is available [here](https://www.hl7.org/fhir/observation.html#search).