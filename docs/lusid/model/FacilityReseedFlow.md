# com.finbourne.sdk.services.lusid.model.FacilityReseedFlow
classname FacilityReseedFlow
A draw or repayment booked on a Facility, as a re-seed reads it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event** | **String** | The event that booked the draw or repayment. | [default to String]
**date** | [**OffsetDateTime**](OffsetDateTime.md) | The date the draw or repayment takes effect. | [default to OffsetDateTime]
**amount** | **java.math.BigDecimal** | The amount drawn or repaid. | [default to java.math.BigDecimal]
**currency** | **String** | The currency the amount was booked in. | [default to String]
**isDraw** | **Boolean** | Whether the flow draws the Facility rather than repaying it. | [default to Boolean]
**allocationMapId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**structureMemberId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**reason** | **String** | Why the flow cannot be attributed to the Fund: its allocation map&#39;s structureMemberId is not the map&#39;s member fund. Present for an unattributable flow. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.FacilityReseedFlow;
import java.util.*;
import java.lang.System;
import java.net.URI;

String event = "example event";
OffsetDateTime date = OffsetDateTime.now();
java.math.BigDecimal amount = new java.math.BigDecimal("100.00");
String currency = "example currency";
Boolean isDraw = true;
ResourceId allocationMapId = new ResourceId();
ResourceId structureMemberId = new ResourceId();
@javax.annotation.Nullable String reason = "example reason";


FacilityReseedFlow facilityReseedFlowInstance = new FacilityReseedFlow()
    .event(event)
    .date(date)
    .amount(amount)
    .currency(currency)
    .isDraw(isDraw)
    .allocationMapId(allocationMapId)
    .structureMemberId(structureMemberId)
    .reason(reason);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)