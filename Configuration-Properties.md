⚠️ Work In Progress

# FHIR Bridge

## CORS Properties
Key | Default Value | Description
--- | ------------- | -----------
`fhir-bridge.cors.allow-credential` | `false` | Whether credentials are supported.
`fhir-bridge.cors.allowed-headers` |  `'*'` | Comma-separated list of headers to allow in a request. Default all.
`fhir-bridge.cors.allowed-methods` | `'*'` | Comma-separated list of methods to allow. Default all.
`fhir-bridge.cors.allowed-origins` | `'*'` | Comma-separated list of origins to allow. Default all.

## Debug Properties
Key | Default Value | Description
--- | ------------- | -----------
`fhir-bridge.debug.enabled` | `false` | Enable debug.
`fhir-bridge.debug.mapping-output-directory` |  `${java.io.tmpdir}/mappings` | Location of the output mapping file.

## CORS Properties
Key | Default Value | Description
--- | ------------- | -----------
`fhir-bridge.cors.allow-credential` | `false` | Whether credentials are supported.
`fhir-bridge.cors.allowed-headers` |  `'*'` | Comma-separated list of headers to allow in a request. Default all.
`fhir-bridge.cors.allowed-methods` | `'*'` | Comma-separated list of methods to allow. Default all.
`fhir-bridge.cors.allowed-origins` | `'*'` | Comma-separated list of origins to allow. Default all.

## Security Properties
The following properties enables the configuration of the security mechanism implemented in the FHIR Bridge.
Key | Default Value | Description
--- | ------------- | -----------
`fhir-bridge.security.authentication-type` | `none` | The authentication type: `none`, `basic`, `oauth2` (Not yet implemented) .
`fhir-bridge.security.basic.password` |  | Password for the default user.
`fhir-bridge.security.basic.username` |  | Default username when `basic` is enabled.
`fhir-bridge.security.oauth2.jwk-set-uri` |  | JSON Web Key URI to use to verify the JWT token.
`fhir-bridge.security.oauth2.jws-algorithm` | `RS256` | JSON Web Algorithm used for verifying the digital signatures.
