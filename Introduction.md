## Basic components
The basic components of the fhir-bridge are explained in this chapter. As an example the mapping of an observation is used. If a path is referenced it always uses `fhir-bridge-poc/src/main/java/org/ehrbase/fhirbridge` as origin.

### Endpoint
Channel to which a system can receive or send a message. Apache camel supports different types of [endpoints](https://camel.apache.org/manual/latest/book-getting-started.html#BookGettingStarted-Endpoint). Another specific endpoint that is important here are the Fhir endpoints. They provide specific endpoints for Fhir resource that are to be processed, in our case e.g. mapped to openEHR. 

### Component 
A camel component is a factory for the endpoints of the Fhir bridge. In our case we use the Fhir custom component provided by ipf for Fhir endpoints. A component is auto discovered by camel when starting the spring server and instantiates a Fhir Transaction e.g. [CreateObservationComponent](https://github.com/ehrbase/fhir-bridge-poc/blob/develop/src/main/java/org/ehrbase/fhirbridge/camel/component/fhir/observation/CreateObservationComponent.

### Transaction
A Transaction initializes the endpoint by setting its [parameters](https://oehf.github.io/ipf-docs/docs/ihe/fhirAdvanced/) e.g. [CreateObservationTransaction](https://github.com/ehrbase/fhir-bridge-poc/blob/develop/src/main/java/org/ehrbase/fhirbridge/fhir/observation/CreateObservationTransaction.java). Such parameters are as an example the FHIR version, the Audit Strategy and the Provider etc. .

### Audit Strategy
Defines the audit logging for the endpoint. 

### Provider 
The provider provides the URL endpoint where the resource is submitted to by the user e.g. POST {server_url}/fhir/Observation.

### Exchange and Message
The Message contains the data that is transfered to a route, it has a header and a body. The exchange is the container of the message, allows different types of messages e.g. one-way, request-response etc.

### Routes
Routes contain the flow of logic and interaction between the components and systems. To understand how routing works we will take a look at the following [method](https://github.com/ehrbase/fhir-bridge-poc/blob/841764f97c5409d102ca1e09edaf2f7b17404e3f/src/main/java/org/ehrbase/fhirbridge/camel/route/ObservationRoutes.java#L42) of the Observation Routing.
#### 1. From 
```Java 
from("fhir-create-observation:fhirConsumer?fhirContext=#fhirContext")
```
This defines from what endpoint data should be routed, in our case the one we already shown above [CreateObservationTransaction](https://github.com/ehrbase/fhir-bridge-poc/blob/develop/src/main/java/org/ehrbase/fhirbridge/fhir/observation/CreateObservationTransaction.java) (has the name fhir-create-observation). The ```fhirContext=#fhirContext``` defines the fhirContext, in our case the global HAPI Fhir context of the fhir-bridge (defined by IPF). 

#### 2. Exception 
```Java 
      .onException(Exception.class)
      .process(defaultExceptionHandler)
      .end()
 ```
When an exception appears (onException) it is to be processed (defaultExceptionHandler) and the routing ended.

#### 3. Validate Resource
```Java
      .process(requestValidator)
```
The process requestValidator, validates the profile if it is e.g. supported, if not an error message is returned.
The method also sets the header ```FhirBridgeConstants.PROFILE``` of the exchange, with the profile enum (e.g. Profile.BODY_HEIGHT).

#### 4. Providing a data access object 
```Java
      .bean(observationDao, "create(${body})")
```
Sends the exchange to a bean endpoint, where the method create of the observationDao is called. The create takes the body of the exchange as parameter, so in this case our Fhir json. This provides an easier access of the resource json using a DAO.

#### 5. Set header for method outcome
```Java
      .setHeader(FhirBridgeConstants.METHOD_OUTCOME, body())
```
Sets the header of the exchange with the constant```FhirBridgeConstants.METHOD_OUTCOME``` and the value of the header with the current body of the exchange, so the Fhir json.

#### 6. Set Body 
```Java
      .setBody(simple("${body.resource}")) 
```
Sets the body of the exchange with the fhir json (access via the former bean DAO). The body is a DaoMethodOutcome of Fhir, to access the resource directly. ```.resource``` is called.

#### 7. Check Patient ids
```Java
      .process(patientIdProcessor) // check if patient id exists
```
In this process the PatientID is verified. It is checked if it exist in the fhir json and that it is also contained in the ehrbase instance. If not a error message is returned. 

#### 8. Set header Composition converter
```Java
    .setHeader(CompositionConstants.COMPOSITION_CONVERTER, method(compositionConverterResolver, "resolve(${header.CamelFhirBridgeProfile})"))
```
Sets the header with the name ```CompositionConstants.COMPOSITION_CONVERTER```, calls the resolve method of the bean ```compositionConverterResolver```. As parameters of this method the Profile enum which was saved as part of the header CamelFhirBridgeProfile in the request validator is used. This part of the routing sets the mapping class that is to be used to map the Fhir resource to the openEHR composition.

#### 9. Execute mapping and send result to ehrbase
```Java
   .to("ehr-composition:compositionProducer?operation=mergeCompositionEntity") 
```
Sends the echange to the composition endpoiint. Here the mergeComposition Entity method is called. This method executes the CompositionConverter (mapping of the fhir resource to an ehrbase composition) and sends the result to ehrbase. 

#### 10. Set return Body
```Java
   .setBody(header(FhirBridgeConstants.METHOD_OUTCOME)); 
```
Sets the Body of the exchange with the value of the Header, in this case the unmodified fhir observation json that was initally submitted to the server. This json is returned to the user, if the mapping was successful.

### Converter
Class that contains the mapping from a fhir resource to a openehr composition and vice versa. 

### Examples of data flow
[Example flow of a POST BodyTemp](https://drive.google.com/file/d/14blDTU7aB0mMUKBHdYvAubnWT13rOyO_/view?usp=sharing)