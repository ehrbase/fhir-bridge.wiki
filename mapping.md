## Setup 
After seting up and running the FHIR-Bridge a mapping can be added by following the steps explained beyond.
All steps are explained following the example of implementing a mapping for body temperature.

### 1. Create a new branch
Each change to the FHIR bridge should have a ticket created, explaining the change. Create a new feature branch with
ticket number like: `feature/123_mapping_body_temperature`, where `123` stands for the issue number
```
    # optional: make a new checkout
    git clone git@github.com:ehrbase/fhir-bridge-poc.git
    # default:
    cd fhir-bridge-poc
    git checkout -b feature/123_mapping_body_temperature
    # At the first push:
    git push -u origin feature/123_mapping_body_temperature
    # For later pushes:
    git push
```

### 2. Add the operational template and FHIR profile for the mapping
#### 2a. Operational template (OPT format)
  1. visit http://88.198.146.13/ckm/projects/1246.152.26/resourcecentre
  2. download the `Körpertemperatur.opt` by clicking on it
  3. add the file to the directory `fhir-bridge-poc/src/main/resources/opt`
  - Optional: Check the OPT in Pablos Tool:  toolkit.cabolabs.com

#### 2b. Generate the openEHR Composition classes 
  1. leave the fhir-bridge-poc folder 
  2. clone the following project with `git clone https://github.com/ehrbase/openEHR_SDK`
  3. enter the directory and execute `mvn clean install`
  4. execute `java -jar YOUR_OPENEHR-SDK_PATH/generator/target/generator-0.3.7.jar -opt YOUR_FHIR-BRIDGE-POC_PATH/src/main/resources/opt/Körpertemperatur.opt -out YOUR_FHIR-BRIDGE-POC_PATH/src/main/java/ -package org.ehrbase.fhirbridge.ehr.opt`
This serializes Java classes for the Body temp Composition. 




#### 2c. FHIR profile
  1. Visit https://simplifier.net/ForschungsnetzCovid-19/~resources?fhirVersion=R4&sortBy=RankScore_desc
  2. search for Body Temperature (Profile)
  3. click on the Profile and Download a Snapshot as XML
  4. Move the Downloaded XML into the directory `fhir-bridge-poc/src/main/resources/profiles`

#### 2d. FHIR profile example
To later test the implemented mapping, an example of the profile also needs to be provided
  1. Visit https://simplifier.net/ForschungsnetzCovid-19/~resources?fhirVersion=R4&sortBy=RankScore_desc
  2. search for Body Temperature (Example)
  3. click on the Example and Download it as JSON
  4. Open the JSON and search for the value of the field `¨resourceType¨`, in this case it is a **Observation**
  5. Move it to fhir-bridge-poc/src/test/resources/**Observation**
  6. rename it to `create-body-temp.json`
  7. open the file and replace the JSON object `subject` with the following lines:
```
"subject": {
    "identifier": {
      "system": "urn:ietf:rfc:4122",
      "value": "{{patientId}}"
    }
  },
```
### 3. Add the routing for the mapping
To add a mapping to the fhir-bridge, the routing for the input has to be defined. Since the basic functionality is already provided only two classes need to edited.

#### 3a. Adding the fhir profile to the profile Enum
  1. open `fhir-bridge-poc/src/main/org/ehrbase/fhir-bridge/config/profile`
  2. add the line 
```Java 
BODY_TEMP(Observation.class, "https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/body-temperature"),
```
to the enum class e.g.:
```Java
public enum Profile {
    PATIENT(Patient.class, "https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/Patient"),
    BODY_TEMP(Observation.class, "https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/body-temperature"),
    BODY_WEIGHT(Observation.class, "https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/body-weight");
```
The values entered here derive from your fhir resource you want to map. In case of our example, body temperature is a Observation. This may vary depending on the resourceType of your fhir resource!
The URL contained as the second parameter is found in your fhir JSON example within the JSON object meta e.g.:
```Javascript
"meta": {
        "profile":  [
            "https://www.netzwerk-universitaetsmedizin.de/fhir/StructureDefinition/body-temperature"
        ]
    },
```

#### 3b. Adding the profile to the routing of camel
 1. open ```fhirbridge-poc/src/main/org/ehrbase/fhirbridge/ehr/converter/CompositionConverterResolver.java```
 2. go to the method afterPropertiesSet()
 3. add 
```Java
 profiles.put(Profile.BODY_TEMP, new BodyTemperatureCompositionConverter());
``` 
to the method. Result should look like that :
```Java
   @Override
    public void afterPropertiesSet() {
        profiles.put(Profile.DIAGNOSTIC_REPORT_LAB, new DiagnosticReportLabCompositionConverter());
        profiles.put(Profile.BODY_HEIGHT, new BodyHeightCompositionConverter());
        profiles.put(Profile.BLOOD_PRESSURE, new BloodPressureCompositionConverter());
        profiles.put(Profile.BODY_TEMP, new BodyTemperatureCompositionConverter());
```
Hereby camel can route the input of an BodyTemp to the BodyTemperatureCompositionConverter where the mapping logic is to be contained. 
 
#### 3c. Creating the CompositionConverter class containing the mapping logic
 1. create the class BodyTemperatureCompositionConverter in ```fhir-bridge-poc/src/main/java/org/ehrbase/fhirbridge/ehr/converter/```
 2. this class needs to implement the CompositionConverter interface using the KoerpertermperaturComposition and Observation (remember body temp is an Observation). 
Example:
```Java
public class BodyTemperatureCompositionConverter implements CompositionConverter<KoerpertemperaturComposition, Observation>
``` 
 3. the CompositionConverter interface has two methods that needs to be set for each mappings that is done, the toComposition and fromComposition methods. The first one maps fhir into the openEHR composition, the latter one the composition into fhir. In our example the method toComposition would look something like that:
```Java
@Override
    public KoerpertemperaturComposition toComposition(Observation observation) { 
     // your mapping code
    // return the mapped KoerpertemperaturComposition of Koerpertemperatur
   }
```
and fromComposition:
```Java
   @Override
    public Observation fromComposition(KoerpertemperaturComposition composition) {
     //your mapping code
    // return the mapped Observation of body temp
  }
```

### 4. Designing the mapping
  1. download the following [graphic](https://drive.google.com/file/d/1naGVhto6efWfF2sDoO86pYTnaUiiMq3J/view)
  2.  open [draw.io](www.draw.io)
  3. import the graphic  (file -> open from -> device)
  4. Go to Simplifier and open the resource you want to map (not the example !) e.g. [body temp](https://simplifier.net/forschungsnetzcovid-19/bodytemperature)
  5. compare the fields with the ones of the template, to do so open this [link](http://88.198.146.13/ckm/projects/1246.152.26/resourcecentre), search your template and click "View template"
  6. add this value mappings to the grapic (see examples, also in the left top corner is a legend)
 
### 5. Programming your mappings
In the next step the mapping needs to be implemented in your new CompositionConverter, in our case BodyTemperatureCompositionConverter.

Afterwards POST the example fhir json to the fhir-bridge ({base_url/fhir/Observation}). Within the log of the fhir-bridge server, the composition version uid is returned. Copy this uid and send an request to ehrbase to return this composition. Check if the composition contains all the values as intended. 

### 6. Test your mappings
add example also as explained in
related [#42](https://github.com/ehrbase/fhir-bridge-poc/issues/42)

### 7. Wait for the CI 

### 8. Refactor your Code

### 9. Submit Pull Request
