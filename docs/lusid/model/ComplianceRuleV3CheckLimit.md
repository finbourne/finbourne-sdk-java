# com.finbourne.sdk.services.lusid.model.ComplianceRuleV3CheckLimit
classname ComplianceRuleV3CheckLimit
A limit the measured value must not pass: its value, whether a value landing exactly on it satisfies it, and an  optional property to read the value from.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **java.math.BigDecimal** |  | [default to java.math.BigDecimal]
**inclusive** | **Boolean** |  | [default to Boolean]
**property** | **String** |  | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.ComplianceRuleV3CheckLimit;
import java.util.*;
import java.lang.System;
import java.net.URI;

java.math.BigDecimal value = new java.math.BigDecimal("100.00");
Boolean inclusive = true;
@javax.annotation.Nullable String property = "example property";


ComplianceRuleV3CheckLimit complianceRuleV3CheckLimitInstance = new ComplianceRuleV3CheckLimit()
    .value(value)
    .inclusive(inclusive)
    .property(property);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)