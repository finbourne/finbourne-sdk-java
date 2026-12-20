# com.finbourne.sdk.services.lusid.model.WithholdingTaxClaimInstructionPart
classname WithholdingTaxClaimInstructionPart

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dividendTransactionId** | **String** | The id of the dividend transaction whose reclaim leg the part is. | [default to String]
**subHoldingKeys** | [**Map&lt;String, PerpetualProperty&gt;**](PerpetualProperty.md) | The sub-holding key values of the part. | [optional] [default to Map<String, PerpetualProperty>]
**appliedAmount** | **java.math.BigDecimal** | The amount of the instruction that LUSID applied to the part, in the claim currency. | [default to java.math.BigDecimal]
**heldAmount** | **java.math.BigDecimal** | The part of the applied amount that the part of the claim holds beyond its amount, in the claim currency. | [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.lusid.model.WithholdingTaxClaimInstructionPart;
import java.util.*;
import java.lang.System;
import java.net.URI;

String dividendTransactionId = "example dividendTransactionId";
@javax.annotation.Nullable Map<String, PerpetualProperty> subHoldingKeys = new Map<String, PerpetualProperty>();
java.math.BigDecimal appliedAmount = new java.math.BigDecimal("100.00");
java.math.BigDecimal heldAmount = new java.math.BigDecimal("100.00");


WithholdingTaxClaimInstructionPart withholdingTaxClaimInstructionPartInstance = new WithholdingTaxClaimInstructionPart()
    .dividendTransactionId(dividendTransactionId)
    .subHoldingKeys(subHoldingKeys)
    .appliedAmount(appliedAmount)
    .heldAmount(heldAmount);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)