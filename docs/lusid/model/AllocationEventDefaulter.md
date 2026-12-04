# com.finbourne.sdk.services.lusid.model.AllocationEventDefaulter
classname AllocationEventDefaulter
One line that defaulted on the call a Default names: what the request asked for and what moved to the defaulted state.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**commitmentLineId** | **String** | The commitment line that defaulted. It must have been called on the defaulted call, have something outstanding on it, and not be defaulted on it already. | [optional] [default to String]
**amount** | **java.math.BigDecimal** | The amount the line defaulted on, in the call currency: above zero and at most what the line still owes on the call. Absent means its whole outstanding. | [optional] [default to java.math.BigDecimal]
**investorRecordId** | **String** | The investor record that holds the line, as the call shared it. | [optional] [default to String]
**defaultedAmount** | **java.math.BigDecimal** | What moved to the defaulted state on the call&#39;s receivables: still owed by the investor, but no longer counted as capital the fund expects. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.lusid.model.AllocationEventDefaulter;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String commitmentLineId = "example commitmentLineId";
@javax.annotation.Nullable java.math.BigDecimal amount = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable String investorRecordId = "example investorRecordId";
@javax.annotation.Nullable java.math.BigDecimal defaultedAmount = new java.math.BigDecimal("100.00");


AllocationEventDefaulter allocationEventDefaulterInstance = new AllocationEventDefaulter()
    .commitmentLineId(commitmentLineId)
    .amount(amount)
    .investorRecordId(investorRecordId)
    .defaultedAmount(defaultedAmount);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)