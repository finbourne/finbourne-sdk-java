# com.finbourne.sdk.services.lusid.model.NavTypeFallback
classname NavTypeFallback
What a fund list's NAV type codes hint resolves to for a fund that defines none of the hinted codes:  the fund's primary NAV type (the default), or nothing, leaving the fund out of the list's members.  Only applies when the hint is non-empty.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**NavTypeFallback** | [**String**](.md) | **What a fund list&#39;s NAV type codes hint resolves to for a fund that defines none of the hinted codes:  the fund&#39;s primary NAV type (the default), or nothing, leaving the fund out of the list&#39;s members.  Only applies when the hint is non-empty.** | [default to String]

```java
import com.finbourne.sdk.services.lusid.model.NavTypeFallback;
import java.util.*;
import java.lang.System;
import java.net.URI;

// Example usage of NavTypeFallback:
NavTypeFallback method = NavTypeFallback.PRIMARY;
NavTypeFallback method = NavTypeFallback.EXCLUDE;
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)