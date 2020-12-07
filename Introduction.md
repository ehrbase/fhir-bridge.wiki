## Basic components
The basic components of the fhir-bridge are explained in this chapter. As an example the mapping of an observation is used. If a path is reference it always uses fhir-bridge-poc/src/main/java/org/ehrbase/fhirbridge as origin.

### Endpoint
Apache camel supports different types of [endpoints](https://camel.apache.org/manual/latest/book-getting-started.html#BookGettingStarted-Endpoint). Nevertheless for us important are fhir endpoints, which come with the ipf framework. Such an endpoint could be the creation of an observation. 

### Component 
A camel component is a factory for the endpoints of the Fhir bridge. In our case we use the fhir custom component provided by ipf for Fhir endpoints. A component is auto discovered by camel and instantiates a Fhir Transaction e.g. [CreateObservationComponent](https://github.com/ehrbase/fhir-bridge-poc/blob/develop/src/main/java/org/ehrbase/fhirbridge/camel/component/fhir/observation/CreateObservationComponent.java).

### Transaction
The Transaction defines the audit strategy, the fhir version and the fhir provider that is to be used for the enpoint. 

### Audit Strategy

### Provider 

### Routing

### Converter




### Examples of data flow