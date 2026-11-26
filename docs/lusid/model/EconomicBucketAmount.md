# com.finbourne.sdk.services.lusid.model.EconomicBucketAmount
classname EconomicBucketAmount
An amount in one economic bucket, in the holding's currency and the portfolio currency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bucket** | **String** | The economic bucket, such as &#39;NA_Cost&#39;, &#39;NA_Accrued&#39;, &#39;PL_Carry&#39; or &#39;PL_RealPriceGL&#39;. | [optional] [default to String]
**component** | **String** | The component of the economic bucket, such as &#39;TradedInterest&#39;, &#39;Income&#39;, &#39;Expense&#39; or &#39;CoreMarket&#39;. Null where the bucket has no component. | [optional] [default to String]
**variant** | **String** | The variant of the economic bucket, such as &#39;Bought&#39;, &#39;Sold&#39;, &#39;Coupon&#39;, &#39;Dividend&#39;, &#39;Fee&#39;, &#39;Tax&#39;, &#39;ShortTerm&#39; or &#39;LongTerm&#39;. Null where the bucket has no variant. | [optional] [default to String]
**local** | **java.math.BigDecimal** | The amount in the holding&#39;s currency. | [optional] [default to java.math.BigDecimal]
**portfolio** | **java.math.BigDecimal** | The amount in the portfolio currency. | [optional] [default to java.math.BigDecimal]

```java
import com.finbourne.sdk.services.lusid.model.EconomicBucketAmount;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable String bucket = "example bucket";
@javax.annotation.Nullable String component = "example component";
@javax.annotation.Nullable String variant = "example variant";
java.math.BigDecimal local = new java.math.BigDecimal("100.00");
java.math.BigDecimal portfolio = new java.math.BigDecimal("100.00");


EconomicBucketAmount economicBucketAmountInstance = new EconomicBucketAmount()
    .bucket(bucket)
    .component(component)
    .variant(variant)
    .local(local)
    .portfolio(portfolio);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)