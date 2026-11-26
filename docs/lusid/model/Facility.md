# com.finbourne.sdk.services.lusid.model.Facility
classname Facility

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**href** | [**URI**](URI.md) | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. | [optional] [default to URI]
**facilityCode** | **String** | The code of the Facility, unique within the Fund. | [optional] [default to String]
**displayName** | **String** | The name of the Facility. | [default to String]
**description** | **String** | A description for the Facility. | [optional] [default to String]
**lender** | **String** | The name of the lender providing the Facility. | [default to String]
**limit** | **java.math.BigDecimal** | The committed limit of the Facility. Must be greater than zero. | [default to java.math.BigDecimal]
**currency** | **String** | The three-letter currency code in which the Facility is denominated. | [default to String]
**rateReference** | **String** | The reference rate the Facility interest is based on, for example SOFR. Optional. | [optional] [default to String]
**margin** | **java.math.BigDecimal** | The margin over the reference rate, expressed as a decimal. Must be zero or greater. | [default to java.math.BigDecimal]
**commitmentFeeRate** | **java.math.BigDecimal** | The annual commitment fee rate charged on the undrawn balance, expressed as a decimal. Must be zero or greater. | [default to java.math.BigDecimal]
**dayCountConvention** | **String** | The day count convention used to accrue interest. One of: Act360, Act365, Act365F, Thirty360. | [default to String]
**availableFrom** | [**OffsetDateTime**](OffsetDateTime.md) | The first date the Facility may be drawn, inclusive. A draw dated before it is refused. Required on creation; a Facility stored without one may be drawn on any date. | [optional] [default to OffsetDateTime]
**maturityDate** | [**OffsetDateTime**](OffsetDateTime.md) | The last date the Facility may be drawn, inclusive. A draw dated after it is refused; a repayment is not. Optional; omit for a Facility with no maturity. | [optional] [default to OffsetDateTime]
**limitChanges** | [**List&lt;FacilityLimitChange&gt;**](FacilityLimitChange.md) | Changes to the committed limit after the initial limit, each in force from its effective date until the next. Each must take effect after AvailableFrom and, when set, on or before MaturityDate. A draw is held to the limit in force on its date. | [optional] [default to List<FacilityLimitChange>]
**warnings** | [**List&lt;Warning&gt;**](Warning.md) | Warnings about the Facility as stored, for example that its limit is now below what is already drawn. Only present on a successful update. | [optional] [default to List<Warning>]
**version** | [**Version**](Version.md) |  | [optional] [default to Version]
**links** | [**List&lt;Link&gt;**](Link.md) |  | [optional] [default to List<Link>]

```java
import com.finbourne.sdk.services.lusid.model.Facility;
import java.util.*;
import java.lang.System;
import java.net.URI;

@javax.annotation.Nullable URI href = URI.create("http://example.com/href");
@javax.annotation.Nullable String facilityCode = "example facilityCode";
String displayName = "example displayName";
@javax.annotation.Nullable String description = "example description";
String lender = "example lender";
java.math.BigDecimal limit = new java.math.BigDecimal("100.00");
String currency = "example currency";
@javax.annotation.Nullable String rateReference = "example rateReference";
java.math.BigDecimal margin = new java.math.BigDecimal("100.00");
java.math.BigDecimal commitmentFeeRate = new java.math.BigDecimal("100.00");
String dayCountConvention = "example dayCountConvention";
@javax.annotation.Nullable OffsetDateTime availableFrom = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime maturityDate = OffsetDateTime.now();
@javax.annotation.Nullable List<FacilityLimitChange> limitChanges = new List<FacilityLimitChange>();
@javax.annotation.Nullable List<Warning> warnings = new List<Warning>();
Version version = new Version();
@javax.annotation.Nullable List<Link> links = new List<Link>();


Facility facilityInstance = new Facility()
    .href(href)
    .facilityCode(facilityCode)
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
    .limitChanges(limitChanges)
    .warnings(warnings)
    .version(version)
    .links(links);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)