Welcome to the apigw-client wiki!



| Variable | Description | Set by | Used by | Format | structure | Possible values |
| -------- |:-----------:| ------:|:-------:| ------:|:---------:| ----------------|
| PDS      | Type of Personal Data Store | apigw-client, request-manager | perseal | String | - |Null ,localMobile, remoteMobile, Browser, googleDrive, oneDrive |
| edugain-session| Identifier used to retrieve session on response from eduGAIN IdP | edugain-idp |edugain-idp| String | - |- |
| eidas-session| Identifier used to retrieve session on response from eIDAS IdP | eidas-idp-ms |eidas-idp-ms| String | - |- |
| ClientCallbackAddr | URL callback address to module that sent the front-channel API | dashboard, request-manager ms |edugain-idp, eidas-idp-ms, perseal, vc-issuer, link-service, derivation| String | - |- |
| ClientCallbackAddr | URL callback address to module that sent the front-channel API | dashboard, request-manager ms |edugain-idp, eidas-idp-ms, perseal, vc-issuer, link-service, derivation| String | URL|- |