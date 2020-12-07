## Basic components
The basic components of the fhir-bridge are explained in this chapter. As an example the mapping of an observation is used. If a path is reference it always uses fhir-bridge-poc/src/main/java/org/ehrbase/fhirbridge as origin.

### Endpoint
Apache camel supports different types of [endpoints](https://camel.apache.org/manual/latest/book-getting-started.html#BookGettingStarted-Endpoint). Another specific endpoint that is important here are the Fhir endpoints. They provide specific endpoints for Fhir resource that are to be processed, in our case e.g. mapped to openEHR. 

### Component 
A camel component is a factory for the endpoints of the Fhir bridge. In our case we use the Fhir custom component provided by ipf for Fhir endpoints. A component is auto discovered by camel when starting the spring server and instantiates a Fhir Transaction e.g. [CreateObservationComponent](https://github.com/ehrbase/fhir-bridge-poc/blob/develop/src/main/java/org/ehrbase/fhirbridge/camel/component/fhir/observation/CreateObservationComponent.

### Transaction
A Transaction initializes the endpoint by setting its [parameters](https://oehf.github.io/ipf-docs/docs/ihe/fhirAdvanced/) e.g. [CreateObservationTransaction](https://github.com/ehrbase/fhir-bridge-poc/blob/develop/src/main/java/org/ehrbase/fhirbridge/fhir/observation/CreateObservationTransaction.java). Such parameters are as an example the FHIR version, the Audit Strategy and the Provider etc. .

### Audit Strategy
Defines the audit logging for the endpoint. 

### Provider 
The provider provides the URL endpoint where the resource is submitted to by the user e.g. POST {server_url}/fhir/Observation.

### Routing


### Converter




### Examples of data flow