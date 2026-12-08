# com.finbourne.sdk.services.lusid.model.ListAggregationResponse
classname ListAggregationResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**aggregationEffectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**aggregationAsAt** | [**OffsetDateTime**](OffsetDateTime.md) |  | [optional] [default to OffsetDateTime]
**href** | [**URI**](URI.md) |  | [optional] [default to URI]
**data** | [**List&lt;Map&lt;String, Object&gt;&gt;**](Map.md) |  | [optional] [default to List<Map<String, Object>>]
**aggregationCurrency** | **String** |  | [optional] [default to String]
**dataSchema** | [**ResultDataSchema**](ResultDataSchema.md) |  | [optional] [default to ResultDataSchema]
**aggregationFailures** | [**List&lt;AggregationMeasureFailureDetail&gt;**](AggregationMeasureFailureDetail.md) |  | [optional] [default to List<AggregationMeasureFailureDetail>]
**recipeId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**scenarioDiagnostics** | [**ScenarioDiagnostics**](ScenarioDiagnostics.md) |  | [optional] [default to ScenarioDiagnostics]
**recipeProvenance** | [**RecipeProvenance**](RecipeProvenance.md) |  | [optional] [default to RecipeProvenance]
**warnings** | [**List&lt;Warning&gt;**](Warning.md) |  | [optional] [default to List<Warning>]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]
**additionalResults** | [**List&lt;AdditionalRecipeResultOfListAggregationBlock&gt;**](AdditionalRecipeResultOfListAggregationBlock.md) | One entry per element of the request&#39;s additionalRecipes, in request order. Absent when none was requested.  Blocks are alternatives: join them by the groupBy key values and never by row position. | [optional] [default to List<AdditionalRecipeResultOfListAggregationBlock>]

```java
import com.finbourne.sdk.services.lusid.model.ListAggregationResponse;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime aggregationEffectiveAt = OffsetDateTime.now();
OffsetDateTime aggregationAsAt = OffsetDateTime.now();
@javax.annotation.Nullable URI href = URI.create("http://example.com/href");
@javax.annotation.Nullable List<Map<String, Object>> data = new List<Map<String, Object>>();
@javax.annotation.Nullable String aggregationCurrency = "example aggregationCurrency";
ResultDataSchema dataSchema = new ResultDataSchema();
@javax.annotation.Nullable List<AggregationMeasureFailureDetail> aggregationFailures = new List<AggregationMeasureFailureDetail>();
ResourceId recipeId = new ResourceId();
ScenarioDiagnostics scenarioDiagnostics = new ScenarioDiagnostics();
RecipeProvenance recipeProvenance = new RecipeProvenance();
@javax.annotation.Nullable List<Warning> warnings = new List<Warning>();
@javax.annotation.Nullable List<Link> links = new List<Link>();
@javax.annotation.Nullable List<AdditionalRecipeResultOfListAggregationBlock> additionalResults = new List<AdditionalRecipeResultOfListAggregationBlock>();


ListAggregationResponse listAggregationResponseInstance = new ListAggregationResponse()
    .aggregationEffectiveAt(aggregationEffectiveAt)
    .aggregationAsAt(aggregationAsAt)
    .href(href)
    .data(data)
    .aggregationCurrency(aggregationCurrency)
    .dataSchema(dataSchema)
    .aggregationFailures(aggregationFailures)
    .recipeId(recipeId)
    .scenarioDiagnostics(scenarioDiagnostics)
    .recipeProvenance(recipeProvenance)
    .warnings(warnings)
    .links(links)
    .additionalResults(additionalResults);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)