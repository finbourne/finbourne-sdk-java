# com.finbourne.sdk.services.luminesce.model.ExportColumnFormatting
classname ExportColumnFormatting

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | [**ExportColumnFormattingType**](ExportColumnFormattingType.md) |  | [default to ExportColumnFormattingType]
**colId** | **String** |  | [default to String]
**format** | [**ExportColumnFormattingFormat**](ExportColumnFormattingFormat.md) |  | [optional] [default to ExportColumnFormattingFormat]
**minDigits** | **Integer** |  | [optional] [default to Integer]
**maxDigits** | **Integer** |  | [optional] [default to Integer]
**enabled** | **Boolean** |  | [optional] [default to Boolean]

```java
import com.finbourne.sdk.services.luminesce.model.ExportColumnFormatting;
import java.util.*;
import java.lang.System;
import java.net.URI;

ExportColumnFormattingType String colId = "example colId";
@javax.annotation.Nullable ExportColumnFormattingFormat format = new ExportColumnFormattingFormat();
@javax.annotation.Nullable Integer minDigits = new Integer("100.00");
@javax.annotation.Nullable Integer maxDigits = new Integer("100.00");
@javax.annotation.Nullable Boolean enabled = true;


ExportColumnFormatting exportColumnFormattingInstance = new ExportColumnFormatting()
    .type(type)
    .colId(colId)
    .format(format)
    .minDigits(minDigits)
    .maxDigits(maxDigits)
    .enabled(enabled);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)