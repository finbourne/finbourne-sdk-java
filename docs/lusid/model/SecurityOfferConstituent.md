# com.finbourne.sdk.services.lusid.model.SecurityOfferConstituent
classname SecurityOfferConstituent

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**newInstrument** | [**NewInstrument**](NewInstrument.md) |  | [default to NewInstrument]
**unitsRatio** | [**UnitsRatio**](UnitsRatio.md) |  | [default to UnitsRatio]
**settlementDate** | [**OffsetDateTime**](OffsetDateTime.md) |  | [default to OffsetDateTime]
**minPieceSize** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**minIncrement** | **java.math.BigDecimal** |  | [optional] [default to java.math.BigDecimal]
**costAllocationFactor** | **java.math.BigDecimal** | Optional. The share of the cost of the old holding that is carried to this constituent, from 0 to 1. Only supported on a BankruptcyEvent. Supply it on every security constituent of the election or on none. Without a cash constituent the factors must add up to 1 (within 0.000001). With a cash constituent the cash share of the cost is 1 minus the sum of the factors. Without it the cost is split by the units each constituent delivers. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.lusid.model.SecurityOfferConstituent;
import java.util.*;
import java.lang.System;
import java.net.URI;

NewInstrument newInstrument = new NewInstrument();
UnitsRatio unitsRatio = new UnitsRatio();
OffsetDateTime settlementDate = OffsetDateTime.now();
@javax.annotation.Nullable java.math.BigDecimal minPieceSize = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal minIncrement = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal costAllocationFactor = new java.math.BigDecimal("100.00");


SecurityOfferConstituent securityOfferConstituentInstance = new SecurityOfferConstituent()
    .newInstrument(newInstrument)
    .unitsRatio(unitsRatio)
    .settlementDate(settlementDate)
    .minPieceSize(minPieceSize)
    .minIncrement(minIncrement)
    .costAllocationFactor(costAllocationFactor);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)