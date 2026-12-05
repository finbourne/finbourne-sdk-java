# com.finbourne.sdk.services.lusid.model.SettlementConfigurationTolerance
classname SettlementConfigurationTolerance

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**absoluteAmount** | **java.math.BigDecimal** | The largest difference tolerated, as an amount in the settlement currency. Must not be negative. | [optional] [default to java.math.BigDecimal]
**percentage** | **java.math.BigDecimal** | The largest difference tolerated, as a fraction of the amount due, so that 0.0001 is 0.01%. Must be between 0 and 1. | [optional] [default to java.math.BigDecimal]
**differenceMovementName** | **String** | The movement name on the journal entry line that books a difference within the tolerance. Required if either the absolute amount or the percentage is greater than zero. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.SettlementConfigurationTolerance;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable java.math.BigDecimal absoluteAmount = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable java.math.BigDecimal percentage = new java.math.BigDecimal("100.00");
@javax.annotation.Nullable String differenceMovementName = "example differenceMovementName";


SettlementConfigurationTolerance settlementConfigurationToleranceInstance = new SettlementConfigurationTolerance()
    .absoluteAmount(absoluteAmount)
    .percentage(percentage)
    .differenceMovementName(differenceMovementName);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)