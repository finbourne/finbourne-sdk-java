# com.finbourne.sdk.services.lusid.model.FacilityRequest
classname FacilityRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **String** | The code of the Facility, unique within the Fund. | [default to String]
**displayName** | **String** | The name of the Facility. | [default to String]
**description** | **String** | A description for the Facility. | [optional] [default to String]
**lender** | **String** | The name of the lender providing the Facility. | [default to String]
**limit** | **java.math.BigDecimal** | The committed limit of the Facility. Must be greater than zero. | [default to java.math.BigDecimal]
**currency** | **String** | The three-letter currency code in which the Facility is denominated. | [default to String]
**rateReference** | **String** | The reference rate the Facility interest is based on, for example SOFR. Optional. | [optional] [default to String]
**margin** | **java.math.BigDecimal** | The margin over the reference rate, expressed as a decimal. Must be zero or greater. | [default to java.math.BigDecimal]
**commitmentFeeRate** | **java.math.BigDecimal** | The annual commitment fee rate charged on the undrawn balance, expressed as a decimal. Must be zero or greater. | [default to java.math.BigDecimal]
**dayCountConvention** | **String** | The day count convention used to accrue interest. One of: Act360, Act365, Act365F, Thirty360. | [default to String]
**availableFrom** | [**OffsetDateTime**](OffsetDateTime.md) | The first date the Facility may be drawn, inclusive. A draw dated before it is refused. Required on creation; a Facility stored without one may be drawn on any date. | [default to OffsetDateTime]
**maturityDate** | [**OffsetDateTime**](OffsetDateTime.md) | The last date the Facility may be drawn, inclusive. A draw dated after it is refused; a repayment is not. Optional; omit for a Facility with no maturity. | [optional] [default to OffsetDateTime]
**limitChanges** | [**List&lt;FacilityLimitChange&gt;**](FacilityLimitChange.md) | Changes to the committed limit after the initial limit, each in force from its effective date until the next. Each must take effect after AvailableFrom and, when set, on or before MaturityDate. A draw is held to the limit in force on its date. | [optional] [default to List<FacilityLimitChange>]

```java
import com.finbourne.sdk.services.lusid.model.FacilityRequest;
import java.util.*;
import java.lang.System;
import java.net.URI;

String code = "example code";
String displayName = "example displayName";
@javax.annotation.Nullable String description = "example description";
String lender = "example lender";
java.math.BigDecimal limit = new java.math.BigDecimal("100.00");
String currency = "example currency";
@javax.annotation.Nullable String rateReference = "example rateReference";
java.math.BigDecimal margin = new java.math.BigDecimal("100.00");
java.math.BigDecimal commitmentFeeRate = new java.math.BigDecimal("100.00");
String dayCountConvention = "example dayCountConvention";
OffsetDateTime availableFrom = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime maturityDate = OffsetDateTime.now();
@javax.annotation.Nullable List<FacilityLimitChange> limitChanges = new List<FacilityLimitChange>();


FacilityRequest facilityRequestInstance = new FacilityRequest()
    .code(code)
    .displayName(displayName)
    .description(description)
    .lender(lender)
    .limit(limit)
    .currency(currency)
    .rateReference(rateReference)
    .margin(margin)
    .commitmentFeeRate(commitmentFeeRate)
    .dayCountConvention(dayCountConvention)
    .availableFrom(availableFrom)
    .maturityDate(maturityDate)
    .limitChanges(limitChanges);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)