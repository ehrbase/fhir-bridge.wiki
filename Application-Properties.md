The FHIR Bridge is built on top of several frameworks including Spring Boot, HAPI FHIR and Open eHealth Integration Platform. As a result, the application uses or allows to configure some the application properties supported by those frameworks.

## FHIR Bridge Application Properties

### CORS Properties

| Key | Default Value | Description |
| --- | ------------- | ----------- |
| `fhir-bridge.cors.allow-credential` | `false` | Whether credentials are supported. |
| `fhir-bridge.cors.allowed-headers` |  `'*'` | Comma-separated list of headers to allow in a request. Default all. |
| `fhir-bridge.cors.allowed-methods` | `'*'` | Comma-separated list of methods to allow. Default all. |
| `fhir-bridge.cors.allowed-origins` | `'*'` | Comma-separated list of origins to allow. Default all. |

### Debug Properties

| Key | Default Value | Description |
| --- | ------------- | ----------- |
| `fhir-bridge.debug.enabled` | `false` | Enable debug. |
| `fhir-bridge.debug.mapping-output-directory` |  `${java.io.tmpdir}/mappings` | Location of the output mapping file. |

### EHRbase Properties

| Key | Default Value | Description |
| --- | ------------- | ----------- |
| `fhir-bridge.ehrbase.base-url` | `http://localhost:8080/ehrbase/rest/openehr/v1/` | Base URL of the EHRbase instance. |
| `fhir-bridge.ehrbase.security.type` |  `basic` | The authentication type of the EHRbase instance: `basic`, `none` |
| `fhir-bridge.ehrbase.security.user` |  `myuser` | Login user of EHRbase. |
| `fhir-bridge.ehrbase.security.password` |  `myPassword432` | Login password of EHRbase. |
| `fhir-bridge.ehrbase.security.admin-user` |  `myadmin` | Login admin user of EHRbase. |
| `fhir-bridge.ehrbase.security.admin-password` |  `mySuperAwesomePassword123` | Login admin password of EHRbase. |
| `fhir-bridge.ehrbase.template.prefix` |  `classpath:/opt/` | Location of the openEHR templates |
| `fhir-bridge.ehrbase.template.force-update` |  `false` | Wether existing templates have to be updated during application startup.<br/>***This requires to have the Admin API enabled on EHRbase***. |

### FHIR Properties

| Key | Default Value | Description |
| --- | ------------- | ----------- |
| `fhir-bridge.fhir.jpa.allow-external-references` | `true` | Specify wether resources may have references to external servers. |
| `fhir-bridge.fhir.jpa.allow-inline-match-url-references` | `true` | Specify wether references containing match URLs be resolved and replaced in create and update operations. |
| `fhir-bridge.fhir.jpa.auto-create-placeholder-references` | `true` | Specify wether a placeholder resource will be created when a resource has a reference to another local resource that does not exist. |
| `fhir-bridge.fhir.jpa.populate-identifier-in-auto-created-placeholder-references` | `true` |  Specify wether the identifier will be copied to the target resource if the source reference has an identifier populated. |
| `fhir-bridge.fhir.validation.any-extensions-allowed` | `true` | Wether extensions which are not known will pass the validation. |
| `fhir-bridge.fhir.validation.error-for-unknown-profiles` | `false` | Wether profiles which are not known will fail the validation. |
| `fhir-bridge.fhir.validation.failed-on-severity` | `error` | Specify the severity at which an issue detected by the validator will fail the request. |
| `fhir-bridge.fhir.validation.terminology.` | `error` | Specify the severity at which an issue detected by the validator will fail the request. |
| `fhir-bridge.fhir.validation.failed-on-severity` | `error` | Specify the severity at which an issue detected by the validator will fail the request. |
### Security Properties

Key | Default Value | Description
--- | ------------- | -----------
`fhir-bridge.security.authentication-type` | `none` | The authentication type: `none`, `basic`, `oauth2`
`fhir-bridge.security.basic.password` |  | Password for the default user.
`fhir-bridge.security.basic.username` |  | Default username when `basic` is enabled.
`fhir-bridge.security.oauth2.jwk-set-uri` |  | JSON Web Key URI to use to verify the JWT token.
`fhir-bridge.security.oauth2.jws-algorithm` | `RS256` | JSON Web Algorithm used for verifying the digital signatures.

## Spring Boot Application Properties
