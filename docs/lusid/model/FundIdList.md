# com.finbourne.sdk.services.lusid.model.FundIdList
classname FundIdList

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**referenceListType** | **String** | The reference list values. Available values: PortfolioGroupIdList, PortfolioIdList, AddressKeyList, StringList, InstrumentList, DecimalList, PropertyList, FundIdList, FilteredFundIdList, FilteredPortfolioIdList, StringMapList. | [default to String]
**values** | [**List&lt;ResourceId&gt;**](ResourceId.md) |  | [default to List<ResourceId>]
**navTypeCodesHint** | **List&lt;String&gt;** | The NAV type codes this list nominates, in priority order; entries may contain &#39;*&#39; wildcards.  For each entry that names no NAV type of its own, the first matching code the fund defines is  picked. An empty hint picks the fund&#39;s primary (official) NAV type; when nothing matches,  NavTypeFallback decides. Optional. | [optional] [default to List<String>]
**entryNavTypeCodes** | **List&lt;String&gt;** | The NAV type code each entry of Values runs on, by position, so the same fund can appear more than  once with different NAV types. An empty string leaves that entry to NavTypeCodesHint. Each other  code must be one the fund defines. Optional; when given it must have one element per entry of Values. | [optional] [default to List<String>]
**navTypeFallback** | **String** | Available values: Primary, Exclude. | [optional] [default to String]

```java
import com.finbourne.sdk.services.lusid.model.FundIdList;
import java.util.*;
import java.lang.System;
import java.net.URI;

List<ResourceId> values = new List<ResourceId>();
@javax.annotation.Nullable List<String> navTypeCodesHint = new List<String>();
@javax.annotation.Nullable List<String> entryNavTypeCodes = new List<String>();
String navTypeFallback = "example navTypeFallback";


FundIdList fundIdListInstance = new FundIdList()
    .values(values)
    .navTypeCodesHint(navTypeCodesHint)
    .entryNavTypeCodes(entryNavTypeCodes)
    .navTypeFallback(navTypeFallback);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)