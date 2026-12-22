# com.finbourne.sdk.services.lusid.model.WithholdingTaxClaimInstructionCorrection
classname WithholdingTaxClaimInstructionCorrection

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instructionId** | **String** | The id of the settlement instruction. | [default to String]
**kind** | **String** | What the instruction is after the write: Receipt for cash, WriteOff for a write-off, or HeldConfirmation for a confirmation of held cash as windfall. For a deletion: what it was before. Available values: Receipt, WriteOff, HeldConfirmation. | [default to String]
**type** | **String** | What the write changed: AmountChanged, DateChanged, Cancelled, Reactivated when a cancelled instruction was made active again, Deleted when the instruction was deleted or a write put it on another transaction or another claim, Rebooked when it was booked on the claim again after that, or KindChanged when it became a receipt, a write-off or a confirmation of held cash. Available values: AmountChanged, DateChanged, Cancelled, Reactivated, Deleted, Rebooked, KindChanged. | [default to String]
**modifiedAsAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt datetime at which the write was entered. | [default to OffsetDateTime]
**amountBefore** | **java.math.BigDecimal** | For AmountChanged and Deleted: the amount that the instruction stated before the write, in the claim currency. Null when it stated none, and for any other type. | [optional] [default to java.math.BigDecimal]
**amountAfter** | **java.math.BigDecimal** | For AmountChanged and Rebooked: the amount that the instruction states after the write, in the claim currency. Null when it states none, and for any other type. | [optional] [default to java.math.BigDecimal]
**dateBefore** | [**OffsetDateTime**](OffsetDateTime.md) | For DateChanged and Deleted: the actual settlement datetime of the instruction before the write. Null for any other type. | [optional] [default to OffsetDateTime]
**dateAfter** | [**OffsetDateTime**](OffsetDateTime.md) | For DateChanged and Rebooked: the actual settlement datetime of the instruction after the write. Null for any other type. | [optional] [default to OffsetDateTime]
**kindBefore** | **String** | For KindChanged: what the instruction was before the write. Kind then gives what it is after. Null for any other type. Available values: Receipt, WriteOff, HeldConfirmation. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.WithholdingTaxClaimInstructionCorrection;
import java.util.*;
import java.lang.System;
import java.net.URI;

String instructionId = "example instructionId";
String kind = "example kind";
String type = "example type";
OffsetDateTime modifiedAsAt = OffsetDateTime.now();
@javax.annotation.Nullable java.math.BigDecimal amountBefore = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal amountAfter = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable OffsetDateTime dateBefore = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime dateAfter = OffsetDateTime.now();
@javax.annotation.Nullable String kindBefore = "example kindBefore";


WithholdingTaxClaimInstructionCorrection withholdingTaxClaimInstructionCorrectionInstance = new WithholdingTaxClaimInstructionCorrection()
    .instructionId(instructionId)
    .kind(kind)
    .type(type)
    .modifiedAsAt(modifiedAsAt)
    .amountBefore(amountBefore)
    .amountAfter(amountAfter)
    .dateBefore(dateBefore)
    .dateAfter(dateAfter)
    .kindBefore(kindBefore);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)