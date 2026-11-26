# com.finbourne.sdk.services.lusid.model.FacilityLimitChange
classname FacilityLimitChange
A change to a Facility's committed limit: the limit in force from a date until the next change.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**effectiveFrom** | [**OffsetDateTime**](OffsetDateTime.md) |  | [default to OffsetDateTime]
**limit** | **java.math.BigDecimal** |  | [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.lusid.model.FacilityLimitChange;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime effectiveFrom = OffsetDateTime.now();
java.math.BigDecimal limit = new java.math.BigDecimal("100.00");


FacilityLimitChange facilityLimitChangeInstance = new FacilityLimitChange()
    .effectiveFrom(effectiveFrom)
    .limit(limit);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)