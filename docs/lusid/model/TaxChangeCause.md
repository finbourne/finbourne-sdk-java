# com.finbourne.sdk.services.lusid.model.TaxChangeCause
classname TaxChangeCause

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **String** | The kind of change. Available values: TransactionAdded, TransactionAmended, TransactionCancelled, InstrumentEvent, Price, Classification, Override, ConfigurationVersion, Acknowledgement. Price and ConfigurationVersion are never produced, and further values may be added. | [default to String]
**id** | **String** | The identifier of the change: the transaction id for a transaction cause, the instrument event id for an InstrumentEvent, instrument:property for a Classification or an Override, and the row&#39;s itemId for an Acknowledgement. | [default to String]
**description** | **String** | A description of the change. The reason given, for an Acknowledgement. | [default to String]
**portfolio** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**userId** | **String** | The user who made the change. Absent where the records do not carry it. | [optional] [default to String]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt the change was made at. Absent where the records do not carry it. | [optional] [default to OffsetDateTime]

```java
import com.finbourne.sdk.services.lusid.model.TaxChangeCause;
import java.util.*;
import java.lang.System;
import java.net.URI;

String type = "example type";
String id = "example id";
String description = "example description";
ResourceId portfolio = new ResourceId();
@javax.annotation.Nullable String userId = "example userId";
@javax.annotation.Nullable OffsetDateTime asAt = OffsetDateTime.now();


TaxChangeCause taxChangeCauseInstance = new TaxChangeCause()
    .type(type)
    .id(id)
    .description(description)
    .portfolio(portfolio)
    .userId(userId)
    .asAt(asAt);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)