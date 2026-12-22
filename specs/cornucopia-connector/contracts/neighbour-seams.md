# Contract — cornucopia-connector and its neighbours

Provider: arbora ARBORA-BUILTIN-R090.1
Provider: arbora ARBORA-BUILTIN-R090.2
Provider: arbora ARBORA-BUILTIN-R090.7
Provider: webarchiver CONN-WEBARCHIVER-WEB-SOURCE-R020.1
Provider: medulla MEDULLA-BUSINESS-OPS-R007.2
Provider: medulla MEDULLA-BUSINESS-OPS-R007.5
Provider: medulla MEDULLA-BUSINESS-OPS-R008.4
Provider: medulla MEDULLA-BUSINESS-OPS-R008.5
Provider: medulla MEDULLA-BUSINESS-OPS-R008.8
Provider: medulla MEDULLA-BUSINESS-OPS-R008.9
Provider: medulla MEDULLA-SRC-AUTH-R014.2
Provider: scion-sdk SCION-CONNECTOR-BUILDER-R060.5
Provider: scion-sdk SCION-CONNECTOR-BUILDER-R063.1
Provider: scion-sdk SCION-CONNECTOR-BUILDER-R063.2
Provider: scion-sdk SCION-CONNECTOR-CONTROL-R963.2
Provider: scion-sdk SCION-CONNECTOR-CONTROL-R963.3
Provider: scion-sdk SCION-CONNECTOR-CONTROL-R963.4
Provider: scion-sdk SCION-CONNECTOR-CONTROL-R963.13
Provider: scion-sdk SCION-CONNECTOR-CONTROL-R963.14
Provider: scion-sdk SCION-CONNECTOR-CONTROL-R963.18
Provider: scion-sdk SCION-CONNECTOR-CONTROL-R995.2
Consumer: cornucopia-connector CONN-CORNUCOPIA-CONNECTOR-R001.1
Consumer: cornucopia-connector CONN-CORNUCOPIA-CONNECTOR-R001.2
Consumer: cornucopia-connector CONN-CORNUCOPIA-CONNECTOR-R001.3
Consumer: cornucopia-connector CONN-CORNUCOPIA-CONNECTOR-R001.4
Consumer: cornucopia-connector CONN-CORNUCOPIA-CONNECTOR-R001.5
Consumer: cornucopia-connector CONN-CORNUCOPIA-CONNECTOR-R001.7
Consumer: cornucopia-connector CONN-CORNUCOPIA-CONNECTOR-R002.1
Consumer: cornucopia-connector CONN-CORNUCOPIA-CONNECTOR-R002.2
Consumer: cornucopia-connector CONN-CORNUCOPIA-CONNECTOR-R002.3
Consumer: cornucopia-connector CONN-CORNUCOPIA-CONNECTOR-R002.5
Consumer: cornucopia-connector CONN-CORNUCOPIA-CONNECTOR-R002.6
Consumer: cornucopia-connector CONN-CORNUCOPIA-CONNECTOR-R003.1
Consumer: cornucopia-connector CONN-CORNUCOPIA-CONNECTOR-R003.4
Consumer: cornucopia-connector CONN-CORNUCOPIA-CONNECTOR-R003.6
Consumer: cornucopia-connector CONN-CORNUCOPIA-CONNECTOR-R004.1
Consumer: cornucopia-connector CONN-CORNUCOPIA-CONNECTOR-R004.2
Consumer: cornucopia-connector CONN-CORNUCOPIA-CONNECTOR-R004.4
Consumer: cornucopia-connector CONN-CORNUCOPIA-CONNECTOR-R005.1

## Wire shape

The page reader returns offers with outlet, name, price, currency, unit, dates, source and read time, and the host hands them to `cornucopia_normalize_offers`. The engine imports the pack and the price observations. The host binds the capability `food_offers`. The connector calls none of them.

## Refusal codes

The connector returns its own codes from requirements.md. The engine and the host own `WRITE_TARGET_*`, `WRITE_NOT_AUTHORITY`, `PLACE_VALUE_REFUSED` and `MIRROR_WRITE_INVALID`.

## Authoritative types

The core ontology of the engine for the classes. `DataLocation`, `ConnectorDeclaration` and the sensitive result mark of the connector SDK.

## Test vectors

`tests/test_sources.py` and `tests/test_content.py` (both new) hold recorded answers with invented values for each side.
