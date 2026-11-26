# com.finbourne.sdk.services.lusid.model.CoreMatchingSetTolerance
classname CoreMatchingSetTolerance

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ruleNames** | **List&lt;String&gt;** | The core rules in the set, at least 2 and each once. The set pairs two items if at least one rule has a value on both sides and the values agree, and no rule has two values that differ. A rule with no value on one or both sides is ignored. No other core tolerance can name a rule of the set. | [default to List<String>]
**toleranceType** | **String** | Polymorphic discriminator. Supported types: CoreStringCross, CoreAttributeOptionality, CoreDateTolerance, Numeric, CoreMatchingSet. Available values: CoreStringCross, CoreAttributeOptionality, CoreDateTolerance, Numeric, CoreMatchingSet. | [default to String]

```java
import com.finbourne.sdk.services.lusid.model.CoreMatchingSetTolerance;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<String> ruleNames = new List<String>();
String toleranceType = "example toleranceType";


CoreMatchingSetTolerance coreMatchingSetToleranceInstance = new CoreMatchingSetTolerance()
    .ruleNames(ruleNames)
    .toleranceType(toleranceType);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)