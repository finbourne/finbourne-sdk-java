# com.finbourne.sdk.services.lusid.model.FacilityPayableDifference
classname FacilityPayableDifference
A date on which a Facility's principal balance and its payable differ.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date** | [**OffsetDateTime**](OffsetDateTime.md) | The date the principal balance and the payable differ on. | [default to OffsetDateTime]
**balance** | **java.math.BigDecimal** | The principal balance at the end of the date. | [default to java.math.BigDecimal]
**payable** | **java.math.BigDecimal** | The principal on the payable at the end of the date. | [default to java.math.BigDecimal]
**difference** | **java.math.BigDecimal** | The principal balance less the payable. | [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.lusid.model.FacilityPayableDifference;
import java.util.*;
import java.lang.System;
import java.net.URI;

OffsetDateTime date = OffsetDateTime.now();
java.math.BigDecimal balance = new java.math.BigDecimal("100.00");
java.math.BigDecimal payable = new java.math.BigDecimal("100.00");
java.math.BigDecimal difference = new java.math.BigDecimal("100.00");


FacilityPayableDifference facilityPayableDifferenceInstance = new FacilityPayableDifference()
    .date(date)
    .balance(balance)
    .payable(payable)
    .difference(difference);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)