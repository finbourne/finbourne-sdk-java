# com.finbourne.sdk.services.lusid.model.ComplianceRuleV3CheckBound
classname ComplianceRuleV3CheckBound
A single bound of a check: at most one failure limit (hard or soft) and at most one warning limit (hard or soft),  and at least one limit. Breaching a failure limit fails the group and breaching only a warning limit warns it.  Hard and soft do not change the outcome: they tag the breach.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hardFailure** | [**ComplianceRuleV3CheckLimit**](ComplianceRuleV3CheckLimit.md) |  | [optional] [default to ComplianceRuleV3CheckLimit]
**softFailure** | [**ComplianceRuleV3CheckLimit**](ComplianceRuleV3CheckLimit.md) |  | [optional] [default to ComplianceRuleV3CheckLimit]
**hardWarning** | [**ComplianceRuleV3CheckLimit**](ComplianceRuleV3CheckLimit.md) |  | [optional] [default to ComplianceRuleV3CheckLimit]
**softWarning** | [**ComplianceRuleV3CheckLimit**](ComplianceRuleV3CheckLimit.md) |  | [optional] [default to ComplianceRuleV3CheckLimit]

```java
import com.finbourne.sdk.services.lusid.model.ComplianceRuleV3CheckBound;
import java.util.*;
import java.lang.System;
import java.net.URI;

ComplianceRuleV3CheckLimit hardFailure = new ComplianceRuleV3CheckLimit();
ComplianceRuleV3CheckLimit softFailure = new ComplianceRuleV3CheckLimit();
ComplianceRuleV3CheckLimit hardWarning = new ComplianceRuleV3CheckLimit();
ComplianceRuleV3CheckLimit softWarning = new ComplianceRuleV3CheckLimit();


ComplianceRuleV3CheckBound complianceRuleV3CheckBoundInstance = new ComplianceRuleV3CheckBound()
    .hardFailure(hardFailure)
    .softFailure(softFailure)
    .hardWarning(hardWarning)
    .softWarning(softWarning);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)