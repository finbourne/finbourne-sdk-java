# com.finbourne.sdk.services.lusid.model.SettlementActivity
classname SettlementActivity

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**activityId** | **String** | A unique identifier for the settlement activity row, composed from the portfolio, activity type and the underlying transaction or settlement instruction. | [default to String]
**portfolioId** | [**ResourceId**](ResourceId.md) |  | [default to ResourceId]
**activityType** | **String** | The type of settlement activity: Expected for outstanding units that are due or overdue, or Settled for units that have settled. Available values: Expected, Settled. | [default to String]
**activityBasis** | **String** | The basis on which the settlement activity arose: Inferred for outstanding units, Automatic for units settled per the portfolio&#39;s settlement configuration, or Instruction for units settled by a settlement instruction. Available values: Inferred, Automatic, Instruction. | [default to String]
**activityDate** | [**OffsetDateTime**](OffsetDateTime.md) | The date of the settlement activity. For Expected activity this is the query&#39;s end activity date; for Automatic settlement it is the contractual settlement date; for Instruction settlement it is the instruction&#39;s actual settlement date. | [default to OffsetDateTime]
**settlementCategory** | **String** | The settlement category of the underlying movements. Available values: StockSettlement, CashSettlement, DeferredCashReceipt, NotApplicable. | [default to String]
**transactionId** | **String** | The identifier of the transaction that gave rise to this settlement activity. Always populated for Expected and Settled activity. | [optional] [default to String]
**settlementInstructionId** | **String** | The identifier of the settlement instruction that settled the activity. Populated only for Instruction settlement; null for Inferred and Automatic activity. | [optional] [default to String]
**holdingIds** | **List&lt;Long&gt;** | The identifiers of the holdings whose movements contributed to this settlement activity. | [optional] [default to List<Long>]
**lusidInstrumentId** | **String** | The LUSID instrument identifier (LUID) of the instrument being settled. | [default to String]
**instrumentScope** | **String** | The scope in which the instrument is defined. | [default to String]
**contractualSettlementDate** | [**OffsetDateTime**](OffsetDateTime.md) | The contractual settlement date of the underlying movements. | [default to OffsetDateTime]
**custodianAccountId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**custodianAccountNumber** | **String** | The account number of the associated custodian account, if any. | [optional] [default to String]
**custodianAccountName** | **String** | The name of the associated custodian account, if any. | [optional] [default to String]
**units** | **java.math.BigDecimal** | The signed number of units settled or expected to settle for this activity. | [default to java.math.BigDecimal]
**direction** | **String** | The direction of the settlement from the portfolio&#39;s perspective. Available values: Debit, Credit. | [default to String]
**daysOverdue** | **java.math.BigDecimal** | The number of days the activity is overdue, calculated as the activity date minus the contractual settlement date. Zero for settled activity. | [optional] [default to java.math.BigDecimal]
**transaction** | [**OutputTransaction**](OutputTransaction.md) |  | [optional] [default to OutputTransaction]
**settlementInstruction** | [**TransactionSettlementInstruction**](TransactionSettlementInstruction.md) |  | [optional] [default to TransactionSettlementInstruction]
**activityStatus** | **String** | The status of the settlement on a fund&#39;s valuation point report, which follows the settlement and not the transaction: Active, ActiveReversal, ActiveTrueUp, Amended or Cancelled. Populated only on that report. Available values: Active, ActiveReversal, ActiveTrueUp, Amended, Cancelled. | [optional] [default to String]
**custodianAccount** | [**CustodianAccount**](CustodianAccount.md) |  | [optional] [default to CustodianAccount]

```java
import com.finbourne.sdk.services.lusid.model.SettlementActivity;
import java.util.*;
import java.lang.System;
import java.net.URI;

String activityId = "example activityId";
ResourceId portfolioId = new ResourceId();
String activityType = "example activityType";
String activityBasis = "example activityBasis";
OffsetDateTime activityDate = OffsetDateTime.now();
String settlementCategory = "example settlementCategory";
@javax.annotation.Nullable String transactionId = "example transactionId";
@javax.annotation.Nullable String settlementInstructionId = "example settlementInstructionId";
@javax.annotation.Nullable List<Long> holdingIds = new List<Long>();
String lusidInstrumentId = "example lusidInstrumentId";
String instrumentScope = "example instrumentScope";
OffsetDateTime contractualSettlementDate = OffsetDateTime.now();
ResourceId custodianAccountId = new ResourceId();
@javax.annotation.Nullable String custodianAccountNumber = "example custodianAccountNumber";
@javax.annotation.Nullable String custodianAccountName = "example custodianAccountName";
java.math.BigDecimal units = new java.math.BigDecimal("100.00");
String direction = "example direction";
@javax.annotation.Nullable java.math.BigDecimal daysOverdue = new java.math.BigDecimal("100.00");
OutputTransaction transaction = new OutputTransaction();
TransactionSettlementInstruction settlementInstruction = new TransactionSettlementInstruction();
@javax.annotation.Nullable String activityStatus = "example activityStatus";
CustodianAccount custodianAccount = new CustodianAccount();


SettlementActivity settlementActivityInstance = new SettlementActivity()
    .activityId(activityId)
    .portfolioId(portfolioId)
    .activityType(activityType)
    .activityBasis(activityBasis)
    .activityDate(activityDate)
    .settlementCategory(settlementCategory)
    .transactionId(transactionId)
    .settlementInstructionId(settlementInstructionId)
    .holdingIds(holdingIds)
    .lusidInstrumentId(lusidInstrumentId)
    .instrumentScope(instrumentScope)
    .contractualSettlementDate(contractualSettlementDate)
    .custodianAccountId(custodianAccountId)
    .custodianAccountNumber(custodianAccountNumber)
    .custodianAccountName(custodianAccountName)
    .units(units)
    .direction(direction)
    .daysOverdue(daysOverdue)
    .transaction(transaction)
    .settlementInstruction(settlementInstruction)
    .activityStatus(activityStatus)
    .custodianAccount(custodianAccount);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)