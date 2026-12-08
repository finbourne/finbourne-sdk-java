# com.finbourne.sdk.services.lusid.model.AdditionalRecipeResultOfListAggregationBlock
classname AdditionalRecipeResultOfListAggregationBlock
The outcome of valuing the request under one additional recipe. Blocks are alternatives: join them to the  primary result by the groupBy key values, never by row position, and never add a metric across blocks.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**label** | **String** | The label of the requested element, or &#39;scope/code&#39; of its recipe when none was given. | [optional] [default to String]
**recipeId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**status** | **String** | &#39;Succeeded&#39; when the block holds a result, &#39;Failed&#39; when the recipe failed while running. Available values: Succeeded, Failed. | [default to String]
**result** | [**ListAggregationBlock**](ListAggregationBlock.md) |  | [optional] [default to ListAggregationBlock]
**failure** | [**AdditionalRecipeFailure**](AdditionalRecipeFailure.md) |  | [optional] [default to AdditionalRecipeFailure]

```java
import com.finbourne.sdk.services.lusid.model.AdditionalRecipeResultOfListAggregationBlock;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String label = "example label";
ResourceId recipeId = new ResourceId();
String status = "example status";
ListAggregationBlock result = new ListAggregationBlock();
AdditionalRecipeFailure failure = new AdditionalRecipeFailure();


AdditionalRecipeResultOfListAggregationBlock additionalRecipeResultOfListAggregationBlockInstance = new AdditionalRecipeResultOfListAggregationBlock()
    .label(label)
    .recipeId(recipeId)
    .status(status)
    .result(result)
    .failure(failure);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)