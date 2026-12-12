# com.finbourne.sdk.services.lusid.model.WithholdingTaxClaimInstruction
classname WithholdingTaxClaimInstruction

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instructionId** | **String** | The id of the settlement instruction. | [default to String]
**kind** | **String** | What the instruction is: Receipt for cash, WriteOff for a write-off, or HeldConfirmation for a confirmation of held cash as windfall. Available values: Receipt, WriteOff, HeldConfirmation. | [default to String]
**amount** | **java.math.BigDecimal** | The amount that the instruction states, in the claim currency. For a receipt in another currency that states no amount in the claim currency: the amount that LUSID applied to this claim, or null when LUSID did not apply it. | [optional] [default to java.math.BigDecimal]
**date** | [**OffsetDateTime**](OffsetDateTime.md) | The actual settlement datetime of the instruction. | [default to OffsetDateTime]
**status** | **String** | What LUSID did with the instruction: Applied, Rejected when LUSID refused it on the claim, Invalid when LUSID could not put it on the claim, or Inactive when it was cancelled. Available values: Applied, Rejected, Invalid, Inactive. | [default to String]
**problemCode** | **String** | Why LUSID did not apply the instruction. Null when the instruction is Applied or Inactive. | [optional] [default to String]
**reasonCode** | **String** | The reason code of a write-off or of a confirmation of held cash. Null for a receipt. | [optional] [default to String]
**paidCurrency** | **String** | The currency of the cash paid, for a receipt in another currency than the claim currency. Null otherwise. | [optional] [default to String]
**paidAmount** | **java.math.BigDecimal** | The cash paid, in the paid currency, for a receipt in another currency than the claim currency. Null otherwise. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.lusid.model.WithholdingTaxClaimInstruction;
import java.util.*;
import java.lang.System;
import java.net.URI;

String instructionId = "example instructionId";
String kind = "example kind";
@javax.annotation.Nullable java.math.BigDecimal amount = new java.math.BigDecimal("100.00");
OffsetDateTime date = OffsetDateTime.now();
String status = "example status";
@javax.annotation.Nullable String problemCode = "example problemCode";
@javax.annotation.Nullable String reasonCode = "example reasonCode";
@javax.annotation.Nullable String paidCurrency = "example paidCurrency";
@javax.annotation.Nullable java.math.BigDecimal paidAmount = new java.math.BigDecimal("100.00");


WithholdingTaxClaimInstruction withholdingTaxClaimInstructionInstance = new WithholdingTaxClaimInstruction()
    .instructionId(instructionId)
    .kind(kind)
    .amount(amount)
    .date(date)
    .status(status)
    .problemCode(problemCode)
    .reasonCode(reasonCode)
    .paidCurrency(paidCurrency)
    .paidAmount(paidAmount);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)