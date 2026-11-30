# com.finbourne.sdk.services.lusid.model.PortfolioTimeZoneConventions
classname PortfolioTimeZoneConventions

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**primaryTimeZone** | **String** | The IANA time zone identifier (e.g. &#39;America/New_York&#39;, &#39;Asia/Hong_Kong&#39;) used to determine local midnight when extending valuation lookback windows. When set, the lookback floors to midnight in this zone rather than UTC midnight. Accepts any zone in the IANA Time Zone Database (TZDB). Supply &#39;UTC&#39; or &#39;Etc/UTC&#39; to explicitly keep UTC behaviour. | [default to String]
**startOfDay** | **String** | Reserved for future use. The cut label or time-of-day string representing the start of the business day in this portfolio&#39;s time zone. | [optional] [default to String]
**primaryMarketOpen** | **String** | Reserved for future use. The cut label or time-of-day string representing the primary market open for this portfolio&#39;s time zone. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.PortfolioTimeZoneConventions;
import java.util.*;
import java.lang.System;
import java.net.URI;

String primaryTimeZone = "example primaryTimeZone";
@javax.annotation.Nullable String startOfDay = "example startOfDay";
@javax.annotation.Nullable String primaryMarketOpen = "example primaryMarketOpen";


PortfolioTimeZoneConventions portfolioTimeZoneConventionsInstance = new PortfolioTimeZoneConventions()
    .primaryTimeZone(primaryTimeZone)
    .startOfDay(startOfDay)
    .primaryMarketOpen(primaryMarketOpen);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)