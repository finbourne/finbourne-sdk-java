# com.finbourne.sdk.services.lusid.model.RecTimeOfDay
classname RecTimeOfDay
A local time of day to the minute, read in the time zone of the side that names it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hours** | **Integer** | The hour of the day, 0 to 23. | [default to Integer]
**minutes** | **Integer** | The minute of the hour, 0 to 59. | [default to Integer]

```java
import com.finbourne.sdk.services.lusid.model.RecTimeOfDay;
import java.util.*;
import java.lang.System;
import java.net.URI;

Integer hours = new Integer("100.00");
Integer minutes = new Integer("100.00");


RecTimeOfDay recTimeOfDayInstance = new RecTimeOfDay()
    .hours(hours)
    .minutes(minutes);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)