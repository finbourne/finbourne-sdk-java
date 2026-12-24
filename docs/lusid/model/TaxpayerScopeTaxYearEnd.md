# com.finbourne.sdk.services.lusid.model.TaxpayerScopeTaxYearEnd
classname TaxpayerScopeTaxYearEnd
The last day of a taxpayer's tax year, as a month and a day of that month.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**month** | **Integer** | The month of the last day of the tax year, from 1 to 12. | [default to Integer]
**day** | **Integer** | The day of the month of the last day of the tax year. It must be a day the month has in every year, so 29 February is not accepted. 28 February means the last day of February, so a tax year that ends in February ends on 29 February in a leap year. A 52-53 week tax year cannot be stored. | [default to Integer]

```java
import com.finbourne.sdk.services.lusid.model.TaxpayerScopeTaxYearEnd;
import java.util.*;
import java.lang.System;
import java.net.URI;

Integer month = new Integer("100.00");
Integer day = new Integer("100.00");


TaxpayerScopeTaxYearEnd taxpayerScopeTaxYearEndInstance = new TaxpayerScopeTaxYearEnd()
    .month(month)
    .day(day);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)