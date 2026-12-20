# com.finbourne.sdk.services.lusid.model.ComplianceRuleV3ComputedFilterCheck
classname ComplianceRuleV3ComputedFilterCheck
The limits a computed filter's measure is checked against: an optional upper limit, an optional lower limit, and the  unit both are expressed in.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**unit** | **String** | Available values: Absolute, Percentage. | [default to String]
**upper** | [**ComplianceRuleV3CheckLimit**](ComplianceRuleV3CheckLimit.md) |  | [optional] [default to ComplianceRuleV3CheckLimit]
**lower** | [**ComplianceRuleV3CheckLimit**](ComplianceRuleV3CheckLimit.md) |  | [optional] [default to ComplianceRuleV3CheckLimit]

```java
import com.finbourne.sdk.services.lusid.model.ComplianceRuleV3ComputedFilterCheck;
import java.util.*;
import java.lang.System;
import java.net.URI;

String unit = "example unit";
ComplianceRuleV3CheckLimit upper = new ComplianceRuleV3CheckLimit();
ComplianceRuleV3CheckLimit lower = new ComplianceRuleV3CheckLimit();


ComplianceRuleV3ComputedFilterCheck complianceRuleV3ComputedFilterCheckInstance = new ComplianceRuleV3ComputedFilterCheck()
    .unit(unit)
    .upper(upper)
    .lower(lower);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)