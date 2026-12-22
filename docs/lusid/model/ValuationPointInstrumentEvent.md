# com.finbourne.sdk.services.lusid.model.ValuationPointInstrumentEvent
classname ValuationPointInstrumentEvent
An instrument event used by a Valuation Point, including its origin

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instrumentEvent** | [**InstrumentEventHolder**](InstrumentEventHolder.md) |  | [optional] [default to InstrumentEventHolder]
**valuationPointOrigin** | **String** | Whether the event was in the Valuation Point when it was struck (Original), was added by a NAV activity adjustment (Added), or both (OriginalAndAdded). Available values: None, Original, Added, OriginalAndAdded. | [optional] [default to String]
**addedOriginValuationPointCode** | **String** | The code of the Valuation Point whose NAV activity adjustment added the event. Only given for an added event. | [optional] [default to String]
**addedOriginValuationPointVariantCode** | **String** | The variant of the Valuation Point whose NAV activity adjustment added the event. Only given for an added event, and not when that Valuation Point is Final. | [optional] [default to String]
**valuationPointOriginSource** | **String** | The source of the NAV activity adjustment that added the event, which is the source to send when deleting that adjustment. Only given for an added event. Available values: Undefined, Manual, Auto. | [optional] [default to String]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) | For an added event, the asAt of the NAV activity adjustment that added it, which is the asAt to send when upserting or deleting that adjustment. For an original event, the asAt of the version of the event that the Valuation Point uses. | [optional] [default to OffsetDateTime]
**supportsNavActivityAdjustment** | **Boolean** | Whether a Valuation Point applies a NAV activity adjustment that names the event. It is false for an event the Fund&#39;s portfolios only inherit from a parent corporate action source: such an adjustment is accepted and the Valuation Point does not use it. | [optional] [default to Boolean]

```java
import com.finbourne.sdk.services.lusid.model.ValuationPointInstrumentEvent;
import java.util.*;
import java.lang.System;
import java.net.URI;

InstrumentEventHolder instrumentEvent = new InstrumentEventHolder();
@javax.annotation.Nullable String valuationPointOrigin = "example valuationPointOrigin";
@javax.annotation.Nullable String addedOriginValuationPointCode = "example addedOriginValuationPointCode";
@javax.annotation.Nullable String addedOriginValuationPointVariantCode = "example addedOriginValuationPointVariantCode";
@javax.annotation.Nullable String valuationPointOriginSource = "example valuationPointOriginSource";
OffsetDateTime asAt = OffsetDateTime.now();
Boolean supportsNavActivityAdjustment = true;


ValuationPointInstrumentEvent valuationPointInstrumentEventInstance = new ValuationPointInstrumentEvent()
    .instrumentEvent(instrumentEvent)
    .valuationPointOrigin(valuationPointOrigin)
    .addedOriginValuationPointCode(addedOriginValuationPointCode)
    .addedOriginValuationPointVariantCode(addedOriginValuationPointVariantCode)
    .valuationPointOriginSource(valuationPointOriginSource)
    .asAt(asAt)
    .supportsNavActivityAdjustment(supportsNavActivityAdjustment);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)