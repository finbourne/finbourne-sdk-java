# com.finbourne.sdk.services.lusid.model.ComplianceRunV3BreakdownLimit
classname ComplianceRunV3BreakdownLimit
One threshold on one side of a V3 compliance rule's check, and whether a value is within it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**level** | **String** | Available values: HardFailure, SoftFailure, HardWarning, SoftWarning. | [optional] [default to String]
**side** | **String** | Available values: Upper, Lower. | [optional] [default to String]
**value** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**inclusive** | **Boolean** |  | [optional] [default to Boolean]
**source** | **String** |  | [optional] [default to String]
**withinLimit** | **Boolean** |  | [optional] [default to Boolean]

```java
import com.finbourne.sdk.services.lusid.model.ComplianceRunV3BreakdownLimit;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String level = "example level";
@javax.annotation.Nullable String side = "example side";
@javax.annotation.Nullable java.math.BigDecimal value = new java.math.BigDecimal("100.00");
Boolean inclusive = true;
@javax.annotation.Nullable String source = "example source";
@javax.annotation.Nullable Boolean withinLimit = true;


ComplianceRunV3BreakdownLimit complianceRunV3BreakdownLimitInstance = new ComplianceRunV3BreakdownLimit()
    .level(level)
    .side(side)
    .value(value)
    .inclusive(inclusive)
    .source(source)
    .withinLimit(withinLimit);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)