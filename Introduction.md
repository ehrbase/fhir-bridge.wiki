## Basic components
The basic components of the fhir-bridge are explained in this chapter. As an example the mapping of an observation is used. If a path is reference it always uses fhir-bridge-poc/src/main/java/org/ehrbase/fhirbridge as origin.

### Component 
The core components are the CustomFhirComponents provided by the ipf. Such a component is used to implement operations that are not part of IHE. Such a component defines a and initializes a transaction in our case a fhir transaction e.g. [CreateObservationComponent](https://github.com/ehrbase/fhir-bridge-poc/blob/develop/src/main/java/org/ehrbase/fhirbridge/camel/component/fhir/observation/CreateObservationComponent.java).



### Transaction

### Audit Strategy

### Provider 

### Routing

### Converter




### Examples of data flow