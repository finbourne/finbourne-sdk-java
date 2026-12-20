# com.finbourne.sdk.services.lusid.model.CollateralSubstitutionConstituent
classname CollateralSubstitutionConstituent
A single collateral instrument taking part in a FlexibleRepoCollateralSubstitutionEvent, either as outgoing  collateral being returned or as incoming collateral replacing it. Contains a reference to the instrument as a  NewInstrument object, an optional amount and the type of that amount (Units or Percentage of current units).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instrument** | [**NewInstrument**](NewInstrument.md) |  | [default to NewInstrument]
**amount** | **java.math.BigDecimal** | If AmountType is set to Units, this field represents the number of units of the instrument being transferred.  If AmountType is set to Percentage, this field represents the percentage of the repoed units of the instrument being transferred.  Required for outgoing collateral. For incoming collateral it is required when AdjustCollateralUnits is false,  when the instrument is held in the units given and its AmountType must be Units; it must be omitted when  AdjustCollateralUnits is true, and is then filled in with the units calculated automatically from market  value when the event is read on or after its settlement date, and null before it. | [optional] [default to java.math.BigDecimal]
**amountType** | **String** | The type of amount represented by the Amount field.  I.e., does it represent a number of units or a percentage of the repoed units of the instrument?  Supported string (enumeration) values are: [Percentage, Units]. Defaults to Units. Must be Units for incoming  collateral. Available values: Percentage, Units. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.CollateralSubstitutionConstituent;
import java.util.*;
import java.lang.System;
import java.net.URI;

NewInstrument instrument = new NewInstrument();
@javax.annotation.Nullable java.math.BigDecimal amount = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable String amountType = "example amountType";


CollateralSubstitutionConstituent collateralSubstitutionConstituentInstance = new CollateralSubstitutionConstituent()
    .instrument(instrument)
    .amount(amount)
    .amountType(amountType);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)