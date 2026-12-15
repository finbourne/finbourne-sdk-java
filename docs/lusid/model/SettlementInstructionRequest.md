# com.finbourne.sdk.services.lusid.model.SettlementInstructionRequest
classname SettlementInstructionRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**settlementInstructionId** | **String** | The instruction identifier. Unique within the portfolio. | [default to String]
**transactionId** | **String** | The ID for the transaction being instructed. | [default to String]
**settlementCategory** | **String** | A category representing the set of movement types that this instruction applies to. Available values: StockSettlement, CashSettlement, DeferredCashReceipt. | [default to String]
**instructionType** | **String** | The type of instruction which can be Complete or CancelAutomatic. Complete means that the instruction is intended to completely settle a settlement bucket. CancelAutomatic means that it is intended to cancel Automatic settlement. Available values: Complete, CancelAutomatic, Partial. | [optional] [default to String]
**instrumentIdentifiers** | **Map&lt;String, String&gt;** | A set of instrument identifiers that can resolve the settlement instruction to a unique instrument. | [default to Map<String, String>]
**contractualSettlementDate** | [**OffsetDateTime**](OffsetDateTime.md) | The contractual settlement date. Used to match the instruction to the correct settlement bucket. Required when the portfolio&#39;s settlement method for the instruction&#39;s settlement category is Automatic, or when that category has an override settlement method, whatever value the override returns and whatever the transaction type. An instruction without the date is then refused. The date can be left out only when the settlement method for the category is Instructed and the category has no override settlement method. An instruction of type CancelAutomatic always needs the date, and it must equal the actual settlement date. A date that differs from the transaction&#39;s settlement date is accepted, but the instruction then does not match the settlement bucket and does not settle it. | [optional] [default to OffsetDateTime]
**actualSettlementDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date that settlement takes place. | [default to OffsetDateTime]
**units** | **java.math.BigDecimal** | The number of units for the instruction. | [default to java.math.BigDecimal]
**subHoldingKeyOverrides** | [**Map&lt;String, PerpetualProperty&gt;**](PerpetualProperty.md) | Allows one or more sub-holding keys to be overridden for any movement being settled by an instruction. Providing a key and value will set the sub-holding key to the specified value; Providing a key only will nullify the sub-holding key. Not referenced sub-holding keys will not be impacted.  | [optional] [default to Map<String, PerpetualProperty>]
**custodianAccountOverride** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**instructionToPortfolioRate** | **java.math.BigDecimal** | The exchange rate between the Settlement Instruction and Portfolio. | [optional] [default to java.math.BigDecimal]
**settlementInLieu** | [**SettlementInLieu**](SettlementInLieu.md) |  | [optional] [default to SettlementInLieu]
**properties** | [**List&lt;PerpetualProperty&gt;**](PerpetualProperty.md) | A list of unique settlement instruction properties and associated values to store for the instruction. Each property must be from the &#39;SettlementInstruction&#39; domain. | [optional] [default to List<PerpetualProperty>]
**applyTolerance** | **Boolean** | Whether the portfolio&#39;s settlement tolerance may be applied to this instruction. If not provided, a new instruction defaults to true and an existing instruction keeps its current value. | [optional] [default to Boolean]

```java
import com.finbourne.sdk.services.lusid.model.SettlementInstructionRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String settlementInstructionId = "example settlementInstructionId";
String transactionId = "example transactionId";
String settlementCategory = "example settlementCategory";
@javax.annotation.Nullable String instructionType = "example instructionType";
Map<String, String> instrumentIdentifiers = new Map<String, String>();
@javax.annotation.Nullable OffsetDateTime contractualSettlementDate = OffsetDateTime.now();
OffsetDateTime actualSettlementDate = OffsetDateTime.now();
java.math.BigDecimal units = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable Map<String, PerpetualProperty> subHoldingKeyOverrides = new Map<String, PerpetualProperty>();
ResourceId custodianAccountOverride = new ResourceId();
@javax.annotation.Nullable java.math.BigDecimal instructionToPortfolioRate = new java.math.BigDecimal("100.00");
SettlementInLieu settlementInLieu = new SettlementInLieu();
@javax.annotation.Nullable List<PerpetualProperty> properties = new List<PerpetualProperty>();
@javax.annotation.Nullable Boolean applyTolerance = true;


SettlementInstructionRequest settlementInstructionRequestInstance = new SettlementInstructionRequest()
    .settlementInstructionId(settlementInstructionId)
    .transactionId(transactionId)
    .settlementCategory(settlementCategory)
    .instructionType(instructionType)
    .instrumentIdentifiers(instrumentIdentifiers)
    .contractualSettlementDate(contractualSettlementDate)
    .actualSettlementDate(actualSettlementDate)
    .units(units)
    .subHoldingKeyOverrides(subHoldingKeyOverrides)
    .custodianAccountOverride(custodianAccountOverride)
    .instructionToPortfolioRate(instructionToPortfolioRate)
    .settlementInLieu(settlementInLieu)
    .properties(properties)
    .applyTolerance(applyTolerance);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)