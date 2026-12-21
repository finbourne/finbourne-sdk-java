# com.finbourne.sdk.services.lusid.model.AmortisationComponents
classname AmortisationComponents
An amount of amortisation and the components it falls under: premium, original issue discount, market discount and  acquisition premium. The components add up to the total.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**premium** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**originalIssueDiscount** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**marketDiscount** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]
**acquisitionPremium** | [**CurrencyAndAmount**](CurrencyAndAmount.md) |  | [optional] [default to CurrencyAndAmount]

```java
import com.finbourne.sdk.services.lusid.model.AmortisationComponents;
import java.util.*;
import java.lang.System;
import java.net.URI;

CurrencyAndAmount total = new CurrencyAndAmount();
CurrencyAndAmount premium = new CurrencyAndAmount();
CurrencyAndAmount originalIssueDiscount = new CurrencyAndAmount();
CurrencyAndAmount marketDiscount = new CurrencyAndAmount();
CurrencyAndAmount acquisitionPremium = new CurrencyAndAmount();


AmortisationComponents amortisationComponentsInstance = new AmortisationComponents()
    .total(total)
    .premium(premium)
    .originalIssueDiscount(originalIssueDiscount)
    .marketDiscount(marketDiscount)
    .acquisitionPremium(acquisitionPremium);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)