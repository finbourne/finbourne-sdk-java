# com.finbourne.sdk.services.lusid.model.AggregateMatchingRule
classname AggregateMatchingRule

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ruleName** | **String** | The reference name of the rule. | [default to String]
**leftFormula** | **String** | Derivation formula evaluated against the left side of the reconciliation. | [default to String]
**leftOperation** | **String** | Group-level operation applied to the left side&#39;s per-item values during reconciliation. Sum adds up decimal values. UniformValue requires all items on the side to carry the same value of any type, and compares it with the other side&#39;s value. UniformValue must be used on both sides or on neither. Available values: Sum, UniformValue. | [default to String]
**rightFormula** | **String** | Derivation formula evaluated against the right side of the reconciliation. | [default to String]
**rightOperation** | **String** | Group-level operation applied to the right side&#39;s per-item values during reconciliation. Sum adds up decimal values. UniformValue requires all items on the side to carry the same value of any type, and compares it with the other side&#39;s value. UniformValue must be used on both sides or on neither. Available values: Sum, UniformValue. | [default to String]
**isCaseSensitive** | **Boolean** | Whether the comparison of a string rule is case sensitive. Optional, defaults to false. Only a rule whose values are strings can declare it. | [optional] [default to Boolean]

```java
import com.finbourne.sdk.services.lusid.model.AggregateMatchingRule;
import java.util.*;
import java.lang.System;
import java.net.URI;

String ruleName = "example ruleName";
String leftFormula = "example leftFormula";
String leftOperation = "example leftOperation";
String rightFormula = "example rightFormula";
String rightOperation = "example rightOperation";
@javax.annotation.Nullable Boolean isCaseSensitive = true;


AggregateMatchingRule aggregateMatchingRuleInstance = new AggregateMatchingRule()
    .ruleName(ruleName)
    .leftFormula(leftFormula)
    .leftOperation(leftOperation)
    .rightFormula(rightFormula)
    .rightOperation(rightOperation)
    .isCaseSensitive(isCaseSensitive);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)