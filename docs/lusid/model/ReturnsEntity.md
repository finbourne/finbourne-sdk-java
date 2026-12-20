# com.finbourne.sdk.services.lusid.model.ReturnsEntity
classname ReturnsEntity
Returns entity, used for configuring the calculation of aggregated returns.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**recipeId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**recipeEntity** | **String** | Entity a recipe is retrieved from for use in the aggregated returns calculation. Either RecipeId or RecipeEntity must be specified. Available values: Portfolio, PortfolioGroup, ABOR. | [optional] [default to String]
**feeHandling** | **String** | Configures how fees are handled in the aggregated returns calculation. Available values: Net, Gross. | [optional] [default to String]
**flowHandling** | **String** | How a day&#39;s flows count in the base its calculated return is measured against. EndOfDay, which is the default when unset: the base is the net opening market value, so a flow booked during the day is not in it. BeginningOfDay: the base is the net opening market value plus the day&#39;s net flow. Available values: BeginningOfDay, EndOfDay. | [optional] [default to String]
**businessCalendar** | **String** | The calendar that picks the business days Volatility is measured over, named by its code among the standard holiday calendars or as scope/code. The return of a day that is not a business day is linked into the next business day. When unset, the business days are Monday to Friday. It is also the calendar FX rates and prices are read with, which matters where a recipe rule looks back in business days. For those reads it must be in the recipe&#39;s calendar scope, which is the standard holiday calendars when the recipe names none. There is a row for every calendar day whatever the calendar. A portfolio group uses the calendar of its own Returns entity, the one the request names. | [optional] [default to String]
**handleFlowDiscrepancy** | **String** | Configures handling for the case where net flows do not match the sum of tagged flows. Available values: TreatAsFlow, TreatAsGainloss, Error. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.ReturnsEntity;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId id = new ResourceId();
ResourceId recipeId = new ResourceId();
@javax.annotation.Nullable String recipeEntity = "example recipeEntity";
@javax.annotation.Nullable String feeHandling = "example feeHandling";
@javax.annotation.Nullable String flowHandling = "example flowHandling";
@javax.annotation.Nullable String businessCalendar = "example businessCalendar";
@javax.annotation.Nullable String handleFlowDiscrepancy = "example handleFlowDiscrepancy";


ReturnsEntity returnsEntityInstance = new ReturnsEntity()
    .id(id)
    .recipeId(recipeId)
    .recipeEntity(recipeEntity)
    .feeHandling(feeHandling)
    .flowHandling(flowHandling)
    .businessCalendar(businessCalendar)
    .handleFlowDiscrepancy(handleFlowDiscrepancy);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)