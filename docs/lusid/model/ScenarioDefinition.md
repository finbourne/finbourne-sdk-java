# com.finbourne.sdk.services.lusid.model.ScenarioDefinition
classname ScenarioDefinition

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | **String** |  | [default to String]
**code** | **String** |  | [default to String]
**displayName** | **String** |  | [optional] [default to String]
**description** | **String** |  | [optional] [default to String]
**shortCode** | **String** | A short, memorable identifier for the scenario, for use in reporting. Optional on upsert:  when omitted, reads return a value inferred from the display name (falling back to the  code) rather than null; the inferred value is computed fresh on every read and is never  persisted. When supplied, the value is stored and returned verbatim. Independent of  scenarioType. | [optional] [default to String]
**scenarioType** | **String** | Classifies the scenario. Required on upsert; supported string (enumeration) values are:  [Historical, Regulatory, Hypothetical]. Independent of shortCode. Available values: Historical, Regulatory, Hypothetical. | [default to String]
**shifts** | [**List&lt;ScenarioShiftDefinition&gt;**](ScenarioShiftDefinition.md) |  | [optional] [default to List<ScenarioShiftDefinition>]
**cashFlowRules** | [**List&lt;ScenarioCashFlowRule&gt;**](ScenarioCashFlowRule.md) | What the scenario does to cash flows: a haircut, a delay of the payment date, or both. Rules are read in order and only the first rule that matches a cash flow applies to it. At most 200. Empty when not given. | [optional] [default to List<ScenarioCashFlowRule>]
**liquiditySchedule** | [**List&lt;LiquidityScheduleRow&gt;**](LiquidityScheduleRow.md) | How fast holdings can be sold or redeemed under the scenario. Rows are read in order and only the first row that matches a holding applies to it. At most 200. Empty when not given. | [optional] [default to List<LiquidityScheduleRow>]
**cashFlowForecastOverrides** | [**List&lt;ScenarioCashFlowForecastOverride&gt;**](ScenarioCashFlowForecastOverride.md) | Documents this scenario&#39;s loaded cash flows are read from on the cash ladder, in order and ahead of the document the recipe names. At most 10. Empty when not given. | [optional] [default to List<ScenarioCashFlowForecastOverride>]

```java
import com.finbourne.sdk.services.lusid.model.ScenarioDefinition;
import java.util.*;
import java.lang.System;
import java.net.URI;

String scope = "example scope";
String code = "example code";
@javax.annotation.Nullable String displayName = "example displayName";
@javax.annotation.Nullable String description = "example description";
@javax.annotation.Nullable String shortCode = "example shortCode";
String scenarioType = "example scenarioType";
@javax.annotation.Nullable List<ScenarioShiftDefinition> shifts = new List<ScenarioShiftDefinition>();
@javax.annotation.Nullable List<ScenarioCashFlowRule> cashFlowRules = new List<ScenarioCashFlowRule>();
@javax.annotation.Nullable List<LiquidityScheduleRow> liquiditySchedule = new List<LiquidityScheduleRow>();
@javax.annotation.Nullable List<ScenarioCashFlowForecastOverride> cashFlowForecastOverrides = new List<ScenarioCashFlowForecastOverride>();


ScenarioDefinition scenarioDefinitionInstance = new ScenarioDefinition()
    .scope(scope)
    .code(code)
    .displayName(displayName)
    .description(description)
    .shortCode(shortCode)
    .scenarioType(scenarioType)
    .shifts(shifts)
    .cashFlowRules(cashFlowRules)
    .liquiditySchedule(liquiditySchedule)
    .cashFlowForecastOverrides(cashFlowForecastOverrides);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)