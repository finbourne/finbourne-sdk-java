# com.finbourne.sdk.services.lusid.model.AdditionalRecipeReference
classname AdditionalRecipeReference
A further recipe to value the same request under. Its result is one block of additionalResults.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**recipeId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**label** | **String** | An optional name for the block, unique within the request ignoring case. Starts with a letter and holds  letters, digits, underscores or hyphens. When omitted the block is labelled &#39;scope/code&#39;. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.AdditionalRecipeReference;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId recipeId = new ResourceId();
@javax.annotation.Nullable String label = "example label";


AdditionalRecipeReference additionalRecipeReferenceInstance = new AdditionalRecipeReference()
    .recipeId(recipeId)
    .label(label);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)