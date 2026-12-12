# com.finbourne.sdk.services.lusid.model.WithholdingTaxClaimFutureBooking
classname WithholdingTaxClaimFutureBooking

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instructionId** | **String** | The id of the settlement instruction that is the booking. | [default to String]
**kind** | **String** | What the booking is: Receipt for cash, WriteOff for a write-off, or HeldConfirmation for a confirmation of held cash as windfall. Available values: Receipt, WriteOff, HeldConfirmation. | [default to String]
**amount** | **java.math.BigDecimal** | The booked amount in the claim currency, with the sign of the instruction. Null when a receipt in another currency states no amount in the claim currency. | [optional] [default to java.math.BigDecimal]
**date** | [**OffsetDateTime**](OffsetDateTime.md) | The actual settlement datetime of the booking. | [default to OffsetDateTime]

```java
import com.finbourne.sdk.services.lusid.model.WithholdingTaxClaimFutureBooking;
import java.util.*;
import java.lang.System;
import java.net.URI;

String instructionId = "example instructionId";
String kind = "example kind";
@javax.annotation.Nullable java.math.BigDecimal amount = new java.math.BigDecimal("100.00");
OffsetDateTime date = OffsetDateTime.now();


WithholdingTaxClaimFutureBooking withholdingTaxClaimFutureBookingInstance = new WithholdingTaxClaimFutureBooking()
    .instructionId(instructionId)
    .kind(kind)
    .amount(amount)
    .date(date);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)