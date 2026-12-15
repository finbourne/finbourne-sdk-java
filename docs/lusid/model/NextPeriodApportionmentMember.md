# com.finbourne.sdk.services.lusid.model.NextPeriodApportionmentMember
classname NextPeriodApportionmentMember
One share class's factor, with the opening NAV and dealing it comes from where its method splits by them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**shareClassShortCode** | **String** | The short code of the share class. | [default to String]
**openingNav** | **java.math.BigDecimal** | The share class&#39;s NAV at the valuation point, which opens the next period. Absent where the method does not split by it. | [optional] [default to java.math.BigDecimal]
**dealing** | **java.math.BigDecimal** | The share class&#39;s net dealing booked in the next period when the factors were recalculated: subscriptions, redemptions, switches and distribution reinvestments. Absent where the method does not split by it. | [optional] [default to java.math.BigDecimal]
**baseValue** | **java.math.BigDecimal** | The value the factor is the share class&#39;s part of: for prior NAV plus dealing, the opening NAV plus the dealing. Absent for a method that sets the factor directly. | [optional] [default to java.math.BigDecimal]
**factor** | **java.math.BigDecimal** | The share class&#39;s part of the next period&#39;s income for withholding tax. | [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.lusid.model.NextPeriodApportionmentMember;
import java.util.*;
import java.lang.System;
import java.net.URI;

String shareClassShortCode = "example shareClassShortCode";
@javax.annotation.Nullable java.math.BigDecimal openingNav = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal dealing = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal baseValue = new java.math.BigDecimal("100.00");
java.math.BigDecimal factor = new java.math.BigDecimal("100.00");


NextPeriodApportionmentMember nextPeriodApportionmentMemberInstance = new NextPeriodApportionmentMember()
    .shareClassShortCode(shareClassShortCode)
    .openingNav(openingNav)
    .dealing(dealing)
    .baseValue(baseValue)
    .factor(factor);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)