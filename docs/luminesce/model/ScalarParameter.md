# com.finbourne.sdk.services.luminesce.model.ScalarParameter
classname ScalarParameter
Describes a scalar parameter as defined in the SQL

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** | Name of the scalar parameter | [default to String]
**type** | [**DataType**](DataType.md) |  | [default to DataType]
**value** | **Object** | the default value of the parameter | [optional] [default to Object]
**valueOptions** | **List&lt;Object&gt;** | Values of the parameter listed as being available for choosing from. | [optional] [default to List<Object>]
**valueOptionsColumns** | **List&lt;String&gt;** | Names of the columns describing each of ValueOptions, where ParameterValueOptionsQuery gave more than the one column of values (otherwise unset). The value is always the first column, these the up to 5 after it. | [optional] [default to List<String>]
**valueOptionsDetails** | [**List&lt;List&lt;Object&gt;&gt;**](List.md) | What describes each of ValueOptions (in the same order), one value per ValueOptionsColumns: e.g. the name of what an id is the id of, for showing as the option rather than (or as well as) the id itself. Unset when ValueOptionsColumns is. | [optional] [default to List<List<Object>>]
**valueMustBeFromOptions** | **Boolean** | Must Value be one of ValueOptions (if any)? | [optional] [default to Boolean]
**allowsMultipleValues** | **Boolean** | May the parameter be given several values (chosen from ValueOptions, if ValueMustBeFromOptions): set only when it may, as &#x60;true&#x60;. They are given as a JSON array, e.g. &#x60;[2, 3, 7]&#x60; or &#x60;[\&quot;a\&quot;, \&quot;b\&quot;]&#x60;; any other value is just the one, and &#x60;[]&#x60; is none. | [optional] [default to Boolean]
**parameterValueOptionsQuery** | **String** | SQL that might have been used for generating the options list | [optional] [default to String]
**parameterValueOptionsQueryError** | **String** | Error generated but executing ParameterValueOptionsQuery, if any | [optional] [default to String]
**dependsOn** | **List&lt;String&gt;** | Names of the other scalar parameters that ParameterValueOptionsQuery refers to (none if it refers to none). Until values for all of them are given, it is not run and ValueOptions remains unset. | [optional] [default to List<String>]

```java
import com.finbourne.sdk.services.luminesce.model.ScalarParameter;
import java.util.*;
import java.lang.System;
import java.net.URI;

String name = "example name";
DataType @javax.annotation.Nullable Object @javax.annotation.Nullable List<Object> valueOptions = new List<Object>();
@javax.annotation.Nullable List<String> valueOptionsColumns = new List<String>();
@javax.annotation.Nullable List<List<Object>> valueOptionsDetails = new List<List<Object>>();
Boolean valueMustBeFromOptions = true;
@javax.annotation.Nullable Boolean allowsMultipleValues = true;
@javax.annotation.Nullable String parameterValueOptionsQuery = "example parameterValueOptionsQuery";
@javax.annotation.Nullable String parameterValueOptionsQueryError = "example parameterValueOptionsQueryError";
@javax.annotation.Nullable List<String> dependsOn = new List<String>();


ScalarParameter scalarParameterInstance = new ScalarParameter()
    .name(name)
    .type(type)
    .value(value)
    .valueOptions(valueOptions)
    .valueOptionsColumns(valueOptionsColumns)
    .valueOptionsDetails(valueOptionsDetails)
    .valueMustBeFromOptions(valueMustBeFromOptions)
    .allowsMultipleValues(allowsMultipleValues)
    .parameterValueOptionsQuery(parameterValueOptionsQuery)
    .parameterValueOptionsQueryError(parameterValueOptionsQueryError)
    .dependsOn(dependsOn);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)