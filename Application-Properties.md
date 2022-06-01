The FHIR Bridge is built on top of several frameworks including Spring Boot, HAPI FHIR and Open eHealth Integration Platform. As a result, the application uses or allows to configure some the application properties supported by those frameworks.

## FHIR Bridge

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

### mode Properties

| Key | Default Value | Description |
| --- | ------------- | ----------- |
| `fhir-bridge.mode` | `openehr` | How composition should be send either directly to an openEHR platform or via ITI41 mode: `openehr`, `xds`|

### ITI41 properties

| Key | Default Value | Description |
| --- | ------------- | ----------- |
| `fhir-bridge.mode.allow-credential` | `false` | Whether credentials are supported. |
| `fhir-bridge.cors.allowed-headers` |  `'*'` | Comma-separated list of headers to allow in a request. Default all. |
| `fhir-bridge.cors.allowed-methods` | `'*'` | Comma-separated list of methods to allow. Default all. |
| `fhir-bridge.cors.allowed-origins` | `'*'` | Comma-separated list of origins to allow. Default all. |


### openEHR Properties

| Key | Default Value | Description |
| --- | ------------- | ----------- |
| `fhir-bridge.openehr.base-url` | `http://localhost:8080/ehrbase/rest/openehr/v1/` | Base URL of the openehr instance. |
| `fhir-bridge.openehr.security.type` |  `basic` | The authentication type of the openehr instance: `none`, `basic`, `oauth2` |
| `fhir-bridge.openehr.security.oath2.client-id` |  | Client Id assigned to the FHIR Bridge. |
| `fhir-bridge.openehr.security.oath2.client-secret` |  | Client secret assigned to the FHIR Bridge. |
| `fhir-bridge.openehr.security.oath2.token-url` |  | Token endpoint url to request an access token. |
| `fhir-bridge.openehr.security.user.name` |  `myuser` | Login user of openehr. |
| `fhir-bridge.openehr.security.user.password` |  `myPassword432` | Login password of openehr. |
| `fhir-bridge.openehr.security.user.admin-name` |  `myadmin` | Login admin user of openehr. |
| `fhir-bridge.openehr.security.user.admin-password` |  `mySuperAwesomePassword123` | Login admin password of openehr. |
| `fhir-bridge.openehr.template.prefix` |  `classpath:/opt/` | Location of the openEHR templates |
| `fhir-bridge.openehr.template.force-update` |  `false` | Wether existing templates have to be updated during application startup.<br/>***This requires to have the Admin API enabled on openehr***. |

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
| `fhir-bridge.fhir.validation.terminology.` | `none` | Terminology validation mode: `internal`, `remote`, `mixed`, `none` |
| `fhir-bridge.fhir.validation.terminology.server-base-url` |  | Base URL of the server used for the terminology validation. |

### HTTP Client Properties

| Key | Default Value | Description |
| --- | ------------- | ----------- |
| `fhir-bridge.http-client.ssl.enabled` | `false` | Whether to enable Two-Way SSL support. |
| `fhir-bridge.http-client.ssl.key-password` |  | Password used to access the key in the key store. |
| `fhir-bridge.http-client.ssl.key-store` |  | Path to the key store that holds the SSL certificate. |
| `fhir-bridge.http-client.ssl.key-store-password` |  | Password used to access the key store. |
| `fhir-bridge.http-client.ssl.key-store-type` |  | Type of the key store. |
| `fhir-bridge.http-client.ssl.trust-store` |  | Trust store that holds SSL certificates. |
| `fhir-bridge.http-client.ssl.trust-store-password` |  | Password used to access the trust store. |
| `fhir-bridge.http-client.ssl.trust-store-type` |  | Type of the trust store. |

### Security Properties

Key | Default Value | Description
--- | ------------- | -----------
`fhir-bridge.security.authentication-type` | `none` | The authentication type: `none`, `basic`, `oauth2`
`fhir-bridge.security.basic.password` |  | Password for the default user.
`fhir-bridge.security.basic.username` |  | Default username when `basic` is enabled.
`fhir-bridge.security.oauth2.jwk-set-uri` |  | JSON Web Key URI to use to verify the JWT token.
`fhir-bridge.security.oauth2.jws-algorithm` | `RS256` | JSON Web Algorithm used for verifying the digital signatures.

## Spring Boot

The complete documentation regarding the application properties available in Spring Boot is available on the [official website](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/#application-properties).

### Core Properties

| Key | Default Value | Description |
| --- | ------------- | ----------- |
| `logging.file.name` | | Location of the log file. |
| `logging.file.path` | | Log file name. Names can be an exact location or relative to the current directory. |
| `logging.group.*` |  | Log groups to quickly change multiple loggers at the same time. |
| `logging.level.*` |  | Log levels severity mapping. |
| `logging.logback.rollingpolicy.max-file-size` | `10MB` | Maximum log file size. |
| `logging.logback.rollingpolicy.max-history` | `7` | Maximum number of days archive log files are kept. |
| `logging.logback.rollingpolicy.total-size-cap` | `0B` | Total size of log backups to be kept. |
| `spring.application.name` | `FHIR Bridge App` | Application name. |

### Data Properties

| Key | Default Value | Description |
| --- | ------------- | ----------- |
| `spring.datasource.password` |  | Login password of the database. |
| `spring.datasource.url` |  | JDBC URL of the database. |
| `spring.datasource.username` |  | Login username of the database. |
| `spring.jpa.properties.*` |  | Additional native properties to set on the JPA provider. |

### Server Properties

| Key | Default Value | Description |
| --- | ------------- | ----------- |
| `server.port` | `8888` | Server HTTP port. |
| `server.servlet.context-path` | `/fhir-bridge` | Context path of the application. |

## Open eHealth Integration Platform

### Audit Properties

| Key | Default Value | Description |
| --- | ------------- | ----------- |
| `ipf.atna.audit-enabled` | `true` | Whether auditing is enabled. |
| `ipf.atna.audit-repository-host` | `localhost`| Host of the ATNA repository to send the events to. |
| `ipf.atna.audit-repository-port` | `3001` | Port of the ATNA repository to send the events to. |
| `ipf.atna.audit-source-id` | `${spring.application.name}` | Source ID for ATNA events. |
| `ipf.atna.audit-value-if-missing` | `UNKNOWN` | Value used for mandatory audit attributes that are not set. |
