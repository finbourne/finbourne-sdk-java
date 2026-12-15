# com.finbourne.sdk.services.lusid.model.AllocationEventComponent
classname AllocationEventComponent
One component of an Allocation Event: a part of the amount shared on its own basis and booked to its own slot.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**component** | **String** | The component. For a CapitalCall one of Investment, MgmtFee, OtherFee, PartnershipExpense, OrgCost, Recall, EqualisationInterest or LatePaymentInterest; for a Distribution one of ROC, RealisedGain, Dividend, Interest, OtherIncome, CarryPaid, Withholding or ReturnOfExcess. | [default to String]
**amount** | **java.math.BigDecimal** | The part of the event amount this component carries, in the event currency. May be zero, in which case the component allocates nothing. | [default to java.math.BigDecimal]
**originMemberShortCode** | **String** | The deal the component is for, as the short code of the structure member it originates from. A component weighted on PaidInForDeal is shared by what each participant has paid into this deal, and is refused when no deal is named here unless a basis value is supplied for every participant. | [optional] [default to String]
**waterfallTier** | **String** | For a distribution component, the tier of the waterfall it was paid under: ReturnOfContributions, PreferredReturn, CatchUp, CarriedInterest or Residual. | [optional] [default to String]
**taxCharacter** | **String** | For a distribution component, the tax character of the amount: ROC, Gain, Income or Deemed. | [optional] [default to String]
**recallableAmount** | **java.math.BigDecimal** | For the ROC component of a Distribution only, how much of the component the fund may call back, between zero and the component amount. Shared pro rata to each investor&#39;s ROC share. Absent means the allocation map&#39;s recall window decides. | [optional] [default to java.math.BigDecimal]
**recallableUntil** | [**OffsetDateTime**](OffsetDateTime.md) | For the ROC component of a Distribution only, the last date the recallable amount may be called back. Must not be before the event date and requires a non-zero recallable amount. | [optional] [default to OffsetDateTime]

```java
import com.finbourne.sdk.services.lusid.model.AllocationEventComponent;
import java.util.*;
import java.lang.System;
import java.net.URI;

String component = "example component";
java.math.BigDecimal amount = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable String originMemberShortCode = "example originMemberShortCode";
@javax.annotation.Nullable String waterfallTier = "example waterfallTier";
@javax.annotation.Nullable String taxCharacter = "example taxCharacter";
@javax.annotation.Nullable java.math.BigDecimal recallableAmount = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable OffsetDateTime recallableUntil = OffsetDateTime.now();


AllocationEventComponent allocationEventComponentInstance = new AllocationEventComponent()
    .component(component)
    .amount(amount)
    .originMemberShortCode(originMemberShortCode)
    .waterfallTier(waterfallTier)
    .taxCharacter(taxCharacter)
    .recallableAmount(recallableAmount)
    .recallableUntil(recallableUntil);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)