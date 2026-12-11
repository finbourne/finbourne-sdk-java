# com.finbourne.sdk.services.lusid.model.IndexConvention
classname IndexConvention
A set of conventions that describe the conventions for calculation of payments made on rates interbank lending and similar.  Based on ISDA 2006 conventions and similar documentation. Please see the knowledge base for further documentation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fixingReference** | **String** | The reference rate name for fixings. | [default to String]
**publicationDayLag** | **Integer** | Number of days between spot and publication of the rate. | [default to Integer]
**paymentTenor** | **String** | The tenor of the payment. For an OIS index this is always 1 day. For other indices, e.g. LIBOR it will have a variable tenor typically between 1 day and 1 year.    For more information on tenors, see [Specifying tenors in LUSID](https://support.lusid.com/docs/specifying-tenors-in-lusid) | [default to String]
**dayCountConvention** | **String** | when calculating the fraction of a year between two dates, what convention is used to represent the number of days in a year  and difference between them.  For more information on day counts, see [Day count conventions supported by LUSID](https://support.lusid.com/docs/day-count-conventions-supported-by-lusid)                Supported string (enumeration) values are: [Actual360, Act360, MoneyMarket, Actual365, Act365, Thirty360, ThirtyU360, Bond, ThirtyE360, EuroBond, ActualActual, ActAct, ActActIsda, ActActIcma, ActActIsma, OneOne, Act364, Act365F, Act365L, Act365_25, Act252, Bus252, NL360, NL365]. | [default to String]
**currency** | **String** | Currency of the index convention. | [default to String]
**indexName** | **String** | The name of the index for which this represents the conventions of.  For instance, \&quot;SOFR\&quot;, \&quot;LIBOR\&quot;, \&quot;EURIBOR\&quot;, etc.  Defaults to \&quot;INDEX\&quot; if not specified. | [optional] [default to String]
**swapFixedLegPaymentTenor** | **String** | For a swap-rate (CMS) index, such as EURIBOR ICE Swap Rate, the payment tenor of the fixed leg of the swap  whose par rate the index quotes, e.g. \&quot;1Y\&quot;. When both this and SwapFixedLegDayCountConvention are set, unfixed  fixings of the index are projected as the forward par swap rate of PaymentTenor, rather than as a simple forward  rate over PaymentTenor. Optional: omit for any other index.  Defaults to null - not a swap-rate index - when not supplied.                For more information on tenors, see [Specifying tenors in LUSID](https://support.lusid.com/docs/specifying-tenors-in-lusid) | [optional] [default to String]
**swapFixedLegDayCountConvention** | **String** | For a swap-rate (CMS) index, the day count convention of the fixed leg of the swap whose par rate the index  quotes, e.g. \&quot;ThirtyE360Isda\&quot;. See SwapFixedLegPaymentTenor. Optional: omit for any other index.  Defaults to null - not a swap-rate index - when not supplied.                Supported string (enumeration) values are: [Actual360, Act360, MoneyMarket, Actual365, Act365, Thirty360, ThirtyU360, Bond, ThirtyE360, EuroBond, ActualActual, ActAct, ActActIsda, ActActIcma, ActActIsma, OneOne, Act364, Act365F, Act365L, Act365_25, Act252, Bus252, NL360, NL365, ActActAFB, Act365Cad, ThirtyActIsda, Thirty365Isda, ThirtyEActIsda, ThirtyE360Isda, ThirtyE365Isda, ThirtyU360EOM]. | [optional] [default to String]
**scope** | **String** | The scope used when updating or inserting the convention. | [optional] [default to String]
**code** | **String** | The code of the convention. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.IndexConvention;
import java.util.*;
import java.lang.System;
import java.net.URI;

String fixingReference = "example fixingReference";
Integer publicationDayLag = new Integer("100.00");
String paymentTenor = "example paymentTenor";
String dayCountConvention = "example dayCountConvention";
String currency = "example currency";
@javax.annotation.Nullable String indexName = "example indexName";
@javax.annotation.Nullable String swapFixedLegPaymentTenor = "example swapFixedLegPaymentTenor";
@javax.annotation.Nullable String swapFixedLegDayCountConvention = "example swapFixedLegDayCountConvention";
@javax.annotation.Nullable String scope = "example scope";
@javax.annotation.Nullable String code = "example code";


IndexConvention indexConventionInstance = new IndexConvention()
    .fixingReference(fixingReference)
    .publicationDayLag(publicationDayLag)
    .paymentTenor(paymentTenor)
    .dayCountConvention(dayCountConvention)
    .currency(currency)
    .indexName(indexName)
    .swapFixedLegPaymentTenor(swapFixedLegPaymentTenor)
    .swapFixedLegDayCountConvention(swapFixedLegDayCountConvention)
    .scope(scope)
    .code(code);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)