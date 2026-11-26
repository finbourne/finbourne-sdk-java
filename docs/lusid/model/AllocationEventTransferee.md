# com.finbourne.sdk.services.lusid.model.AllocationEventTransferee
classname AllocationEventTransferee
A transferee a Transfer's booking gives a line: the line, and the investment account it is opened under.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**investorRecordId** | **String** | The transferee&#39;s investor record, as the leg names it. | [optional] [default to String]
**fundId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**lineId** | **String** | The commitment line opened for the transferee. | [optional] [default to String]
**line** | **String** | What happens to the line: Open when a booking would open it, Opened when this booking opened it. | [optional] [default to String]
**investmentAccountScope** | **String** | The scope of the investment account the line is opened under: the fund&#39;s. | [optional] [default to String]
**investmentAccountIdentifierType** | **String** | The type of the investment account&#39;s identifier, as a property key. An account a transfer opens is identified by InvestmentAccount/system/TransfereeAccountId. | [optional] [default to String]
**investmentAccountIdentifierValue** | **String** | The value of the investment account&#39;s identifier. An account a transfer opens has the value &#39;{fundCode}-{investor record LUID}&#39;, so a retry or a concurrent transfer finds the same account. | [optional] [default to String]
**investmentAccount** | **String** | What happens to the investment account: Existing when the transferee already holds it, Create when a booking would open it, Created when this booking opened it. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.AllocationEventTransferee;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String investorRecordId = "example investorRecordId";
ResourceId fundId = new ResourceId();
@javax.annotation.Nullable String lineId = "example lineId";
@javax.annotation.Nullable String line = "example line";
@javax.annotation.Nullable String investmentAccountScope = "example investmentAccountScope";
@javax.annotation.Nullable String investmentAccountIdentifierType = "example investmentAccountIdentifierType";
@javax.annotation.Nullable String investmentAccountIdentifierValue = "example investmentAccountIdentifierValue";
@javax.annotation.Nullable String investmentAccount = "example investmentAccount";


AllocationEventTransferee allocationEventTransfereeInstance = new AllocationEventTransferee()
    .investorRecordId(investorRecordId)
    .fundId(fundId)
    .lineId(lineId)
    .line(line)
    .investmentAccountScope(investmentAccountScope)
    .investmentAccountIdentifierType(investmentAccountIdentifierType)
    .investmentAccountIdentifierValue(investmentAccountIdentifierValue)
    .investmentAccount(investmentAccount);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)