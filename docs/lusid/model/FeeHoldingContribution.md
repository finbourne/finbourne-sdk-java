# com.finbourne.sdk.services.lusid.model.FeeHoldingContribution
classname FeeHoldingContribution

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**lusidInstrumentId** | **String** | The LUSID instrument identifier of the holding. | [default to String]
**subHoldingKey** | **String** | The holding&#39;s sub-holding keys as comma-separated key&#x3D;value pairs, or null when it has none. | [optional] [default to String]
**measure** | **String** | The measure read from the holding, MarketValue or NotionalExposure, prefixed with &#39;Previous.&#39; when read at the previous valuation point. | [default to String]
**amount** | **java.math.BigDecimal** | What the holding contributed to the calculation base, in the fund currency. For a share class fee this is the class&#39;s capital-ratio share of the holding&#39;s value. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.lusid.model.FeeHoldingContribution;
import java.util.*;
import java.lang.System;
import java.net.URI;

String lusidInstrumentId = "example lusidInstrumentId";
@javax.annotation.Nullable String subHoldingKey = "example subHoldingKey";
String measure = "example measure";
java.math.BigDecimal amount = new java.math.BigDecimal("100.00");


FeeHoldingContribution feeHoldingContributionInstance = new FeeHoldingContribution()
    .lusidInstrumentId(lusidInstrumentId)
    .subHoldingKey(subHoldingKey)
    .measure(measure)
    .amount(amount);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)