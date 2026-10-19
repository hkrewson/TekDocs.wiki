# Integrations and API

Integrations project explicitly supported external data into an exact workspace. The external ticketing, PSA, RMM, MDM or identity platform remains authoritative unless a connector's contract states otherwise.

## Configure an integration

Choose the correct workspace and supported provider. Configure only the required credentials and permissions through the protected integration workflow. Review connection results, observation times and proposed changes before applying supported reconciliation actions.

NetBox and the read-only UniFi Network, Microsoft 365/Entra/Intune, HaloPSA and NinjaOne capabilities have bounded provider contracts. Separately credentialed UniFi-to-NetBox changes require an exact reviewed proposal and audit event. A general integration connection is not blanket permission to write to a provider.

Use scoped tokens for API automation and keep secrets out of documents and logs.

See [API v1](API-v1), [Imports and migration](Imports-and-migration) and [Security model](Security-model).

## Reviewed source

[Engineering reference](https://github.com/hkrewson/TekDocs/blob/05abb130625ae875c58253e309ba6821ee89ed66/README.md).
