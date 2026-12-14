# com.finbourne.sdk.services.lusid.model.FinalisedValuationPoint
classname FinalisedValuationPoint

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fundCalendarEntriesType** | **String** | The type of the Calendar Entry. Available values: FinalisedValuationPoint, FundEstimateValuationPoint, FundBookmark. | [default to String]
**code** | **String** | The unique code of the Valuation Point. The Valuation Point Code, together with the Fund Scope and Code, uniquely identifies a Valuation Point. | [default to String]
**finalisedFromVariant** | **String** | The variant of the Estimate Valuation Point that was finalised to create the Finalised Valuation Point. | [optional] [default to String]
**displayName** | **String** | The name of the Fund Calendar entry. | [default to String]
**description** | **String** | A description for the Fund Calendar entry. | [optional] [default to String]
**navTypeCode** | **String** | The navTypeCode of the Fund Calendar Entry. This is the code of the NAV type that this Calendar Entry is associated with. | [default to String]
**timelineId** | [**ResourceId**](ResourceId.md) |  | [optional] [default to ResourceId]
**previousEntry** | [**PreviousFundCalendarEntry**](PreviousFundCalendarEntry.md) |  | [optional] [default to PreviousFundCalendarEntry]
**effectiveAt** | [**OffsetDateTime**](OffsetDateTime.md) | The effective at of the Calendar Entry. | [optional] [default to OffsetDateTime]
**asAt** | [**OffsetDateTime**](OffsetDateTime.md) | The asAt datetime for the Calendar Entry. | [default to OffsetDateTime]
**entryType** | **String** | The type of the Fund Calendar Entry. Available values: FinalisedValuationPoint, FundEstimateValuationPoint, FundBookmark. | [default to String]
**status** | **String** | The status of the Fund Calendar Entry. Can be &#39;Estimate&#39;, &#39;Unofficial&#39;, &#39;Final&#39; or, on a back-filled follower Nav Type&#39;s reporting-from point, &#39;Initialising&#39;. | [optional] [default to String]
**applyClearDown** | **Boolean** | Set to true if that closed period should have the clear down applied. | [default to Boolean]
**holdingsAsAtOverride** | [**OffsetDateTime**](OffsetDateTime.md) | The optional AsAt Override to use for building holdings in the Valuation Point. Defaults to QueryAsAt. | [optional] [default to OffsetDateTime]
**valuationsAsAtOverride** | [**OffsetDateTime**](OffsetDateTime.md) | The optional AsAt Override to use for performing valuations in the Valuation Point. Defaults to QueryAsAt. | [optional] [default to OffsetDateTime]
**applyDeemedDisposals** | [**List&lt;DeemedDisposalSelection&gt;**](DeemedDisposalSelection.md) | The deemed disposal definitions the Valuation Point applies, in the order they run, each with its mode, &#39;Recalculate&#39; or &#39;Fixed&#39;. Empty when it applies none. | [optional] [default to List<DeemedDisposalSelection>]
**properties** | [**Map&lt;String, Property&gt;**](Property.md) | The properties for the Calendar Entry. These will be from the &#39;ClosedPeriod&#39; domain. | [optional] [default to Map<String, Property>]
**version** | [**Version**](Version.md) |  | [default to Version]
**href** | [**URI**](URI.md) | The specific Uniform Resource Identifier (URI) for this resource at the requested asAt datetime. | [optional] [default to URI]
**leaderNavTypeCode** | **String** | The code of the Nav Type that this Nav Type will follow when set. | [optional] [default to String]
**dateOfLastPcaScan** | [**OffsetDateTime**](OffsetDateTime.md) | The last date a PCA scan was conducted for a Valuation Point | [optional] [default to OffsetDateTime]

```java
import com.finbourne.sdk.services.lusid.model.FinalisedValuationPoint;
import java.util.*;
import java.lang.System;
import java.net.URI;

String code = "example code";
@javax.annotation.Nullable String finalisedFromVariant = "example finalisedFromVariant";
String displayName = "example displayName";
@javax.annotation.Nullable String description = "example description";
String navTypeCode = "example navTypeCode";
ResourceId timelineId = new ResourceId();
PreviousFundCalendarEntry previousEntry = new PreviousFundCalendarEntry();
OffsetDateTime effectiveAt = OffsetDateTime.now();
OffsetDateTime asAt = OffsetDateTime.now();
String entryType = "example entryType";
@javax.annotation.Nullable String status = "example status";
Boolean applyClearDown = true;
@javax.annotation.Nullable OffsetDateTime holdingsAsAtOverride = OffsetDateTime.now();
@javax.annotation.Nullable OffsetDateTime valuationsAsAtOverride = OffsetDateTime.now();
@javax.annotation.Nullable List<DeemedDisposalSelection> applyDeemedDisposals = new List<DeemedDisposalSelection>();
@javax.annotation.Nullable Map<String, Property> properties = new Map<String, Property>();
Version version = new Version();
@javax.annotation.Nullable URI href = URI.create("http://example.com/href");
@javax.annotation.Nullable String leaderNavTypeCode = "example leaderNavTypeCode";
@javax.annotation.Nullable OffsetDateTime dateOfLastPcaScan = OffsetDateTime.now();


FinalisedValuationPoint finalisedValuationPointInstance = new FinalisedValuationPoint()
    .code(code)
    .finalisedFromVariant(finalisedFromVariant)
    .displayName(displayName)
    .description(description)
    .navTypeCode(navTypeCode)
    .timelineId(timelineId)
    .previousEntry(previousEntry)
    .effectiveAt(effectiveAt)
    .asAt(asAt)
    .entryType(entryType)
    .status(status)
    .applyClearDown(applyClearDown)
    .holdingsAsAtOverride(holdingsAsAtOverride)
    .valuationsAsAtOverride(valuationsAsAtOverride)
    .applyDeemedDisposals(applyDeemedDisposals)
    .properties(properties)
    .version(version)
    .href(href)
    .leaderNavTypeCode(leaderNavTypeCode)
    .dateOfLastPcaScan(dateOfLastPcaScan);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)