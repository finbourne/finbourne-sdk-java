# com.finbourne.sdk.services.identity.model.ProvisioningRoles
classname ProvisioningRoles
How users signing in through the identity provider are assigned roles

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**action** | **String** | How roles are assigned. One of \&quot;None\&quot; (roles are not assigned on sign in), \&quot;FromSamlAttribute\&quot; (roles are taken from the SAML attribute named by sourceAttribute) or \&quot;FixedAssignment\&quot; (every user is assigned the roles in assignments) | [default to String]
**sourceAttribute** | **String** | The name of the SAML attribute containing the roles to assign. Only used when the action is \&quot;FromSamlAttribute\&quot; | [optional] [default to String]
**assignments** | **List&lt;String&gt;** | The ids of the roles assigned to every user. Required when the action is \&quot;FixedAssignment\&quot; and not allowed otherwise | [optional] [default to List<String>]

```java
import com.finbourne.sdk.services.identity.model.ProvisioningRoles;
import java.util.*;
import java.lang.System;
import java.net.URI;

String action = "example action";
@javax.annotation.Nullable String sourceAttribute = "example sourceAttribute";
@javax.annotation.Nullable List<String> assignments = new List<String>();


ProvisioningRoles provisioningRolesInstance = new ProvisioningRoles()
    .action(action)
    .sourceAttribute(sourceAttribute)
    .assignments(assignments);
```


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)