# com.finbourne.sdk.services.lusid.model.OpenCloseMovementRecord
classname OpenCloseMovementRecord
One row of the open, close and movement report: the net asset economic buckets at the opening and closing  of the window, the period's movements by economic bucket, and the requested valuation metrics and  instrument properties, per instrument or per kept sub-holding key.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**holdingType** | **String** | The code for the type of the holding e.g. P, B, C, R, F etc. | [optional] [default to String]
**instrumentScope** | **String** | The unique Lusid Instrument Id (LUID) of the instrument that the holding is in. | [optional] [default to String]
**instrumentUid** | **String** | The unique Lusid Instrument Id (LUID) of the instrument that the holding is in. | [optional] [default to String]
**subHoldingKeys** | [**Map&lt;String, PerpetualProperty&gt;**](PerpetualProperty.md) | The values of the sub-holding keys the request kept separate. Empty when the row is consolidated to the instrument. | [optional] [default to Map<String, PerpetualProperty>]
**currency** | **String** | The holding currency. | [optional] [default to String]
**opening** | [**List&lt;EconomicBucketAmount&gt;**](EconomicBucketAmount.md) | The net asset economic buckets at the opening of the window, from the opening valuation. Empty when nothing was held. Amounts follow the journal entry line sign convention: a long position&#39;s balances are positive. Note that the A2B report&#39;s signs are the opposite for gains. | [optional] [default to List<EconomicBucketAmount>]
**closing** | [**List&lt;EconomicBucketAmount&gt;**](EconomicBucketAmount.md) | The net asset economic buckets at the closing of the window, from the closing valuation. Empty when nothing is held. Signs as for the opening. The balances are the book figures: for a NAV type that elects the US wash sale rule, a loss the rule defers is in the movements (component &#39;WashSaleDeferral&#39;) and not in the opening or closing &#39;NA_Cost&#39; and &#39;NA_UnrealPriceGL&#39;. | [optional] [default to List<EconomicBucketAmount>]
**movements** | [**List&lt;EconomicBucketAmount&gt;**](EconomicBucketAmount.md) | The period&#39;s movements by economic bucket, component and variant, classified exactly as the journal entry lines classify them: the transaction lines of the window (cost flows in the NA buckets, carry, fees and realised gains in the PL buckets) plus the remeasurement of each net asset bucket between the two valuations, booked to its PL bucket. Signs follow the journal entry line convention, so income and gains are negative. The row reconciles as: closing &#x3D; opening + movements in NA buckets - movements in the remeasurement buckets (PL_UnrealPriceGL, PL_UnrealFXGL, PL_Accrued, PL_UnrealisedAmortised, PL_PIKAccrued, PL_DelayedCompensation); any residual is booked to PL_Rounding. A &#39;PL_UnrealPriceGL&#39; movement with the component &#39;WashSaleDeferral&#39; is not a remeasurement and is left out of that sum: the &#39;NA_Cost&#39; and &#39;NA_UnrealPriceGL&#39; movements of the same component offset each other. Where amortisation is recognised on a schedule, what is booked on a recognition date, or taken off by a sale, is already in the NA movements, so its PL_UnrealisedAmortised side is not subtracted. | [optional] [default to List<EconomicBucketAmount>]
**openingMetrics** | **Map&lt;String, java.math.BigDecimal&gt;** | The requested valuation metrics at the opening of the window, keyed by address key. Absent when nothing was held; null where the metric is unavailable or differs across the consolidated holdings. | [optional] [default to Map<String, java.math.BigDecimal>]
**closingMetrics** | **Map&lt;String, java.math.BigDecimal&gt;** | The requested valuation metrics at the closing of the window, keyed by address key, as the opening metrics. | [optional] [default to Map<String, java.math.BigDecimal>]
**properties** | [**Map&lt;String, Property&gt;**](Property.md) | The properties which have been requested to be decorated onto the holding. These will be from the &#39;Instrument&#39; domain. | [optional] [default to Map<String, Property>]
**errors** | [**List&lt;ResponseMetaData&gt;**](ResponseMetaData.md) | Any errors with the row are reported here, including metrics that could not be consolidated and reconciliation residuals beyond rounding. | [optional] [default to List<ResponseMetaData>]

```java
import com.finbourne.sdk.services.lusid.model.OpenCloseMovementRecord;
import java.util.*;
import java.lang.System;
import java.net.URI;

ResourceId portfolioId = new ResourceId();
@javax.annotation.Nullable String holdingType = "example holdingType";
@javax.annotation.Nullable String instrumentScope = "example instrumentScope";
@javax.annotation.Nullable String instrumentUid = "example instrumentUid";
@javax.annotation.Nullable Map<String, PerpetualProperty> subHoldingKeys = new Map<String, PerpetualProperty>();
@javax.annotation.Nullable String currency = "example currency";
@javax.annotation.Nullable List<EconomicBucketAmount> opening = new List<EconomicBucketAmount>();
@javax.annotation.Nullable List<EconomicBucketAmount> closing = new List<EconomicBucketAmount>();
@javax.annotation.Nullable List<EconomicBucketAmount> movements = new List<EconomicBucketAmount>();
@javax.annotation.Nullable Map<String, java.math.BigDecimal> openingMetrics = new Map<String, java.math.BigDecimal>();
@javax.annotation.Nullable Map<String, java.math.BigDecimal> closingMetrics = new Map<String, java.math.BigDecimal>();
@javax.annotation.Nullable Map<String, Property> properties = new Map<String, Property>();
@javax.annotation.Nullable List<ResponseMetaData> errors = new List<ResponseMetaData>();


OpenCloseMovementRecord openCloseMovementRecordInstance = new OpenCloseMovementRecord()
    .portfolioId(portfolioId)
    .holdingType(holdingType)
    .instrumentScope(instrumentScope)
    .instrumentUid(instrumentUid)
    .subHoldingKeys(subHoldingKeys)
    .currency(currency)
    .opening(opening)
    .closing(closing)
    .movements(movements)
    .openingMetrics(openingMetrics)
    .closingMetrics(closingMetrics)
    .properties(properties)
    .errors(errors);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)