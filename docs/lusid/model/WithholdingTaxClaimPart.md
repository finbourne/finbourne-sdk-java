# com.finbourne.sdk.services.lusid.model.WithholdingTaxClaimPart
classname WithholdingTaxClaimPart

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dividendTransactionId** | **String** | The id of the dividend transaction that booked the part. | [default to String]
**subHoldingKeys** | [**Map&lt;String, PerpetualProperty&gt;**](PerpetualProperty.md) | The sub-holding keys of the part. | [optional] [default to Map<String, PerpetualProperty>]
**claimAmount** | **java.math.BigDecimal** | The amount of tax to reclaim on the part, in the claim currency. | [default to java.math.BigDecimal]
**baseAmountAtCreation** | **java.math.BigDecimal** | The amount of the part in the base currency, at the exchange rate of the dividend&#39;s trade date. Null when the dividend recorded no rate. | [optional] [default to java.math.BigDecimal]
**baseOutstandingAtCreation** | **java.math.BigDecimal** | The amount that the part still owes in the base currency, at the exchange rate of the dividend&#39;s trade date. Null when the dividend recorded no rate. | [optional] [default to java.math.BigDecimal]
**status** | **String** | The status of the part. Available values: Open, PartiallyReceived, FullyReceived, WrittenOff. | [default to String]
**received** | **java.math.BigDecimal** | The amount received in cash on the part, in the claim currency. | [default to java.math.BigDecimal]
**writtenOff** | **java.math.BigDecimal** | The amount written off on the part, in the claim currency. | [default to java.math.BigDecimal]
**outstanding** | **java.math.BigDecimal** | The amount that the part still owes, in the claim currency. | [default to java.math.BigDecimal]
**instructionIds** | **List&lt;String&gt;** | The ids of the settlement instructions that settled or wrote off the part, in settlement date order. | [default to List<String>]
**correctedUpBy** | **java.math.BigDecimal** | The amount by which a correction raised the part after a write-off or a receipt that states the claim amount at booking, in the claim currency. The booking with the latest settlement date decides, so a later booking that records the corrected claim clears it. A later booking on the whole claim clears it too. Null when no such booking shows a rise that the part still owes. A booking that covers several parts of the claim shows on the claim, not on a part. | [optional] [default to java.math.BigDecimal]
**held** | **java.math.BigDecimal** | The cash that the part holds beyond its amount, in the claim currency, with the sign of the claim amount. Zero when it holds none. | [optional] [default to java.math.BigDecimal]
**overreceivedBy** | **java.math.BigDecimal** | The part of the held cash that a correction caused, in the claim currency, with the sign of the claim amount: the amount by which the part is now below the claim amount at booking that a receipt states, up to the held cash. It has no value when no correction caused held cash. A booking that covers several parts of the claim shows on the claim, not on a part. | [optional] [default to java.math.BigDecimal]
**windfall** | **java.math.BigDecimal** | The held cash of the part that confirmations took as windfall, in the claim currency, with the sign of the claim amount. Zero when none is confirmed. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.lusid.model.WithholdingTaxClaimPart;
import java.util.*;
import java.lang.System;
import java.net.URI;

String dividendTransactionId = "example dividendTransactionId";
@javax.annotation.Nullable Map<String, PerpetualProperty> subHoldingKeys = new Map<String, PerpetualProperty>();
java.math.BigDecimal claimAmount = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal baseAmountAtCreation = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal baseOutstandingAtCreation = new java.math.BigDecimal("100.00");
String status = "example status";
java.math.BigDecimal received = new java.math.BigDecimal("100.00");
java.math.BigDecimal writtenOff = new java.math.BigDecimal("100.00");
java.math.BigDecimal outstanding = new java.math.BigDecimal("100.00");
List<String> instructionIds = new List<String>();
@javax.annotation.Nullable java.math.BigDecimal correctedUpBy = new java.math.BigDecimal("100.00");
java.math.BigDecimal held = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal overreceivedBy = new java.math.BigDecimal("100.00");
java.math.BigDecimal windfall = new java.math.BigDecimal("100.00");


WithholdingTaxClaimPart withholdingTaxClaimPartInstance = new WithholdingTaxClaimPart()
    .dividendTransactionId(dividendTransactionId)
    .subHoldingKeys(subHoldingKeys)
    .claimAmount(claimAmount)
    .baseAmountAtCreation(baseAmountAtCreation)
    .baseOutstandingAtCreation(baseOutstandingAtCreation)
    .status(status)
    .received(received)
    .writtenOff(writtenOff)
    .outstanding(outstanding)
    .instructionIds(instructionIds)
    .correctedUpBy(correctedUpBy)
    .held(held)
    .overreceivedBy(overreceivedBy)
    .windfall(windfall);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)