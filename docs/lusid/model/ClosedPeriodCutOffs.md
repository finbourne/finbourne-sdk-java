# com.finbourne.sdk.services.lusid.model.ClosedPeriodCutOffs
classname ClosedPeriodCutOffs

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**asAtClosed** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt closed datetime for the Closed Period | [optional] [default to OffsetDateTime]
**holdingsAsAtClosedOverride** | [**OffsetDateTime**](OffsetDateTime.md) | The optional AsAtClosed Override to use for building holdings in the Closed Period. If not specified, the AsAtClosed on the Closed Period will be used. | [optional] [default to OffsetDateTime]
**valuationAsAtClosedOverride** | [**OffsetDateTime**](OffsetDateTime.md) | The optional AsAtClosed Override to use for performing valuations in the Closed Period. If not specified, the AsAtClosed on the Closed Period will be used. | [optional] [default to OffsetDateTime]

```java
import com.finbourne.sdk.services.lusid.model.ClosedPeriodCutOffs;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime asAtClosed = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime holdingsAsAtClosedOverride = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime valuationAsAtClosedOverride = OffsetDateTime.now();


ClosedPeriodCutOffs closedPeriodCutOffsInstance = new ClosedPeriodCutOffs()
    .asAtClosed(asAtClosed)
    .holdingsAsAtClosedOverride(holdingsAsAtClosedOverride)
    .valuationAsAtClosedOverride(valuationAsAtClosedOverride);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)