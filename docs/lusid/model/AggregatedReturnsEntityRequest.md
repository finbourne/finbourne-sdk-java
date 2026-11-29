# com.finbourne.sdk.services.lusid.model.AggregatedReturnsEntityRequest
classname AggregatedReturnsEntityRequest
The request body for the aggregated-returns endpoint: the entity to report returns for, the returns id  under which upserted returns are stored and the Returns entity that configures a calculation, the  effective window, the metrics to report and the period grid granularity. Supports a `Portfolio` or a  `PortfolioGroup` entity, the period `Return` and `IndicativeAmount` metrics and a `Daily` grid.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**entity** | [**AggregatedReturnsEntityId**](AggregatedReturnsEntityId.md) |  | [default to AggregatedReturnsEntityId]
**returnsId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**metrics** | [**List&lt;ReturnsMetric&gt;**](ReturnsMetric.md) |  | [default to List<ReturnsMetric>]
**period** | **String** | Available values: Daily, Monthly. | [optional] [default to String]
**fromEffectiveAt** | **String** |  | [optional] [default to String]
**toEffectiveAt** | **String** |  | [optional] [default to String]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**currency** | **String** |  | [optional] [default to String]
**outputFrequency** | **String** | Available values: Daily, Weekly, Monthly, Quarterly, HalfYearly, Yearly. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.AggregatedReturnsEntityRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

AggregatedReturnsEntityId entity = new AggregatedReturnsEntityId();
ResourceId returnsId = new ResourceId();
List<ReturnsMetric> metrics = new List<ReturnsMetric>();
@javax.annotation.Nullable String period = "example period";
@javax.annotation.Nullable String fromEffectiveAt = "example fromEffectiveAt";
@javax.annotation.Nullable String toEffectiveAt = "example toEffectiveAt";
@javax.annotation.Nullable OffsetDateTime asAt = OffsetDateTime.now();
@javax.annotation.Nullable String currency = "example currency";
@javax.annotation.Nullable String outputFrequency = "example outputFrequency";


AggregatedReturnsEntityRequest aggregatedReturnsEntityRequestInstance = new AggregatedReturnsEntityRequest()
    .entity(entity)
    .returnsId(returnsId)
    .metrics(metrics)
    .period(period)
    .fromEffectiveAt(fromEffectiveAt)
    .toEffectiveAt(toEffectiveAt)
    .asAt(asAt)
    .currency(currency)
    .outputFrequency(outputFrequency);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)