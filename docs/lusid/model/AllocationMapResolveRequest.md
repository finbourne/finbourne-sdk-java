# com.finbourne.sdk.services.lusid.model.AllocationMapResolveRequest
classname AllocationMapResolveRequest
A dry run of an Allocation Map: the event to share, and the basis values to share it by.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**eventType** | **String** | The kind of allocation event to resolve: CapitalCall, Distribution, FeeExpense or ValuationMove. The map must define a basis for it. Available values: CapitalCall, Distribution, FeeExpense, ValuationMove, Commitment, Equalisation, RecallExpiry, Transfer, Default, DealFunding, PartnerReallocation. | [default to String]
**amount** | **java.math.BigDecimal** | The amount of the event to share between the participants, in the event currency. | [default to java.math.BigDecimal]
**currency** | **String** | The currency of the amount. | [default to String]
**basisValues** | [**List&lt;AllocationMapBasisValue&gt;**](AllocationMapBasisValue.md) | The basis value of investor records the map weights. Optional for a register-backed basis such as Committed or PaidIn, where the members&#39; registers are read when none are supplied. Supplied values override the register value of the investor records they name rather than defining who takes part: every other open line on the map&#39;s members still takes part at its register value, so to leave an investor record out, exclude it on the map. Required for a ValueWeighted or PropertyWeighted basis. Not needed for a FixedPercentage basis. | [optional] [default to List<AllocationMapBasisValue>]

```java
import com.finbourne.sdk.services.lusid.model.AllocationMapResolveRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String eventType = "example eventType";
java.math.BigDecimal amount = new java.math.BigDecimal("100.00");
String currency = "example currency";
@javax.annotation.Nullable List<AllocationMapBasisValue> basisValues = new List<AllocationMapBasisValue>();


AllocationMapResolveRequest allocationMapResolveRequestInstance = new AllocationMapResolveRequest()
    .eventType(eventType)
    .amount(amount)
    .currency(currency)
    .basisValues(basisValues);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)