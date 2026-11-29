# com.finbourne.sdk.services.lusid.model.MatchingRuleset
classname MatchingRuleset

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**displayName** | **String** | The name of the matching ruleset. | [default to String]
**recType** | **String** | The type of reconciliation to perform. External reconciles non-native data on both sides, described by the datasetSchemas and the externalRecType. A custom entity type is written as its name, which starts with ~. Available values: Holding, CashHolding, Valuation, InputTransaction, OutputTransaction, SettlementActivity, External, Instrument, LegalEntity, Portfolio, Person. | [default to String]
**externalRecType** | [**ExternalRecType**](ExternalRecType.md) |  | [optional] [default to ExternalRecType]
**datasetSchemas** | [**RecDatasetSchemas**](RecDatasetSchemas.md) |  | [default to RecDatasetSchemas]
**filters** | [**GroupReconciliationFilters**](GroupReconciliationFilters.md) |  | [optional] [default to GroupReconciliationFilters]
**coreRules** | [**List&lt;CoreMatchingRule&gt;**](CoreMatchingRule.md) | The core comparison rules evaluated as derivation formulae against each side of the reconciliation. | [default to List<CoreMatchingRule>]
**aggregateRules** | [**List&lt;AggregateMatchingRule&gt;**](AggregateMatchingRule.md) | The aggregate comparison rules evaluated as derivation formulae against values on each side of the reconciliation and operation to aggregate those values. | [default to List<AggregateMatchingRule>]
**coreTolerances** | [**List&lt;ToleranceBase&gt;**](ToleranceBase.md) | Tolerance configurations applied to core rule matching, in the specified order. | [optional] [default to List<ToleranceBase>]
**aggregateTolerances** | [**List&lt;ToleranceBase&gt;**](ToleranceBase.md) | Tolerance configurations applied to aggregate rule matching. | [optional] [default to List<ToleranceBase>]
**allowPartialMatching** | **Boolean** | Whether to permit partial matches when applying rules. Optional, defaults to true if a value is not provided. | [optional] [default to Boolean]
**supplementalAttributes** | [**List&lt;SupplementalAttribute&gt;**](SupplementalAttribute.md) | Supplemental attributes that decorate reconciliation results with additional values without participating in the reconciliation itself. Each attribute&#39;s formulas are compiled and evaluated as a rule&#39;s are, so both must return the same value type. | [optional] [default to List<SupplementalAttribute>]
**writebackConfigurations** | [**List&lt;WritebackConfiguration&gt;**](WritebackConfiguration.md) | The writeback suggestions generated against this ruleset&#39;s results. Suggestions are made at item level on target-side items only, and are suggestions only: a user is expected to review them before acting. Optional, and may be empty. | [optional] [default to List<WritebackConfiguration>]
**populateResultProperties** | [**List&lt;PopulateResultProperty&gt;**](PopulateResultProperty.md) | The RecResult properties to populate on this ruleset&#39;s results, each from a formula over the result. Optional, and may be empty; at most 20. | [optional] [default to List<PopulateResultProperty>]
**href** | [**URI**](URI.md) | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] [default to URI]
**version** | [**Version**](Version.md) |  | [optional] [default to Version]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.sdk.services.lusid.model.MatchingRuleset;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId id = new ResourceId();
String displayName = "example displayName";
String recType = "example recType";
ExternalRecType externalRecType = new ExternalRecType();
RecDatasetSchemas datasetSchemas = new RecDatasetSchemas();
GroupReconciliationFilters filters = new GroupReconciliationFilters();
List<CoreMatchingRule> coreRules = new List<CoreMatchingRule>();
List<AggregateMatchingRule> aggregateRules = new List<AggregateMatchingRule>();
@javax.annotation.Nullable List<ToleranceBase> coreTolerances = new List<ToleranceBase>();
@javax.annotation.Nullable List<ToleranceBase> aggregateTolerances = new List<ToleranceBase>();
Boolean allowPartialMatching = true;
@javax.annotation.Nullable List<SupplementalAttribute> supplementalAttributes = new List<SupplementalAttribute>();
@javax.annotation.Nullable List<WritebackConfiguration> writebackConfigurations = new List<WritebackConfiguration>();
@javax.annotation.Nullable List<PopulateResultProperty> populateResultProperties = new List<PopulateResultProperty>();
@javax.annotation.Nullable URI href = URI.create("http://example.com/href");
Version version = new Version();
@javax.annotation.Nullable List<Link> links = new List<Link>();


MatchingRuleset matchingRulesetInstance = new MatchingRuleset()
    .id(id)
    .displayName(displayName)
    .recType(recType)
    .externalRecType(externalRecType)
    .datasetSchemas(datasetSchemas)
    .filters(filters)
    .coreRules(coreRules)
    .aggregateRules(aggregateRules)
    .coreTolerances(coreTolerances)
    .aggregateTolerances(aggregateTolerances)
    .allowPartialMatching(allowPartialMatching)
    .supplementalAttributes(supplementalAttributes)
    .writebackConfigurations(writebackConfigurations)
    .populateResultProperties(populateResultProperties)
    .href(href)
    .version(version)
    .links(links);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)