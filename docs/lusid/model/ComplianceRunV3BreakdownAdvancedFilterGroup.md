# com.finbourne.sdk.services.lusid.model.ComplianceRunV3BreakdownAdvancedFilterGroup
classname ComplianceRunV3BreakdownAdvancedFilterGroup
One group of a V3 compliance rule's advanced filter, its figure, and whether its items were kept.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**group** | **Map&lt;String, String&gt;** |  | [optional] [default to Map<String, String>]
**value** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**limits** | [**List&lt;ComplianceRunV3BreakdownLimit&gt;**](ComplianceRunV3BreakdownLimit.md) |  | [optional] [default to List<ComplianceRunV3BreakdownLimit>]
**kept** | **Boolean** |  | [optional] [default to Boolean]
**description** | **String** |  | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.ComplianceRunV3BreakdownAdvancedFilterGroup;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable Map<String, String> group = new Map<String, String>();
@javax.annotation.Nullable java.math.BigDecimal value = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable List<ComplianceRunV3BreakdownLimit> limits = new List<ComplianceRunV3BreakdownLimit>();
Boolean kept = true;
@javax.annotation.Nullable String description = "example description";


ComplianceRunV3BreakdownAdvancedFilterGroup complianceRunV3BreakdownAdvancedFilterGroupInstance = new ComplianceRunV3BreakdownAdvancedFilterGroup()
    .group(group)
    .value(value)
    .limits(limits)
    .kept(kept)
    .description(description);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)