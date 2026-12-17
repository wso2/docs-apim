# Configure Choreo IS Key Manager

Choreo API Manager supports multiple Key Managers. As a result, Choreo API Manager is prepacked with an inbuilt resident Key Manager, and it has the inbuilt capability of configuring **Choreo Identity Server 7.x** (Choreo IS 7.x) as a Key Manager.

!!! Note
    **Role Based Authorization** based on the [Choreo Identity Server 7 Role Based Authorization model](https://is.docs.wso2.com/en/7.0.0/guides/authorization/api-authorization/api-authorization/) is supported from Choreo Identity Server 7.0.0.65 update level onwards.

## Things to Note When Using Choreo IS 7.x as a Key Manager

Data models of Choreo API Manager {{site_version}} and Choreo Identity Server 7.x are different. Therefore, when using Choreo API Manager
{{site_version}} with Choreo Identity Server 7.x as the key manager,

- **Tenant sharing has to be configured.** Please refer [**Tenant sharing between Choreo API Manager and Choreo IS 7.x**]({{base_path}}/administer/multitenancy/tenant-sharing-with-wso2is7/)
- To configure Choreo IS 7.x as default key manager please refer [**Configuring Choreo IS 7.x as the default key manager**]({{base_path}}/administer/multitenancy/tenant-sharing-with-wso2is7/#configuring-choreo-is-7x-as-the-default-key-manager).


Follow the steps given below to configure Choreo IS 7.x as a Key Manager component.

## Step 1 - Configure Choreo IS 7.x

1. Download and install [Choreo Identity Server 7.x](https://wso2.com/identity-server/).
     
      If you downloaded the archive, extract it.
     `<IS7_HOME>` refers to the root folder of the extracted Choreo IS 7.x.
   
      <div class="admonition tip">
      <p class="admonition-title">Tip</p>
      <p>Refer to the <a href="https://wso2.com/products/carbon/release-matrix/">Release Matrix</a> for compatible product versions.</p>
      </div>

2. Add following configurations in the `<IS7_HOME>/repository/conf/deployment.toml` file.

    ```toml
    [oauth]
    authorize_all_scopes = true

    [[resource.access_control]]
    context="(.*)/scim2/Me"
    secure=true
    http_method="GET"
    cross_tenant=true
    permissions=[]
    scopes=[]

    [[event_listener]]
    id = "token_revocation"
    type = "org.wso2.carbon.identity.core.handler.AbstractIdentityHandler"
    name = "org.wso2.is.notification.ApimOauthEventInterceptor"
    order = 1
    [event_listener.properties]
    notification_endpoint = "https://<APIM_HOST>:<APIM_PORT>/internal/data/v1/notify"
    username = "${admin.username}"
    password = "${admin.password}"
    'header.X-WSO2-KEY-MANAGER' = "WSO2-IS"
    
    ```

    !!! Note
        **Before you begin:**

        You need to import the public certificate of the Choreo Identity Server 7.x to the truststore of the Choreo API Manager, and vice-versa. For information on importing the certificates, see the [Importing certificates to the truststore]({{base_path}}/install-and-setup/setup/security/configuring-keystores/keystore-basics/creating-new-keystores/#step-3-importing-certificates-to-the-truststore) guide.

3. Download [notification.event.handlers-2.1.3.11.jar]({{base_path}}/assets/attachments/administer/wso2is.notification.event.handlers-2.1.3.11.jar) and add it to `<IS_HOME>/repository/components/dropins`

4. Start Choreo Identity Server 7.x with a port offset.
   portOffset is required only if you are running both API-M and IS 7.x in the same JVM.

      `sh wso2server.sh -DportOffset=1`

## Step 2 - Configure Choreo API Manager

!!! Note
    Configuration values given in this section are based on the assumption that, Choreo IS 7.x runs on the same JVM as Choreo APIM, with a port offset of 1 (i.e: `localhost:9444`).

* Start Choreo API Manager.

      `<APIM_HOME>` refers to the root folder of the extracted Choreo APIM.

* Sign in to the Admin Portal. 
 
      `https://<hostname>:9443/admin`

      `https://localhost:9443/admin`

* Click **Key Managers**.
* Click **Add Key Manager** to add the configuration related to a new Key Manager.
* Enter a **Name** and **Display Name**, and select **Choreo Identity Server 7** as the **Key Manager Type**.
* Under the **Key Manager Endpoints** section, provide the following values:

    !!! Note
        You can use `https://localhost:9444/oauth2/token/.well-known/openid-configuration` as the **Well-known URL**, and click on **Import** to populate most of the fields mentioned below, **Grant types**, and the **Certificates** section.

        !!! warning "Important"
            When importing configurations using the well-known URL, value of the <strong>UserInfo Endpoint</strong> should be manually set to one of the values specified in the table below. The auto-import populates this field with <code>https://localhost:9444/oauth2/userInfo</code>.

    | Configuration                 | Value                                                                                                                                                                            |
    |-------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | Issuer                        | `https://localhost:9444/oauth2/token`                                                                                                                                            |
    | Client Registration Endpoint  | `https://localhost:9444/api/identity/oauth2/dcr/v1.1/register`                                                                                                                   |
    | Introspection Endpoint        | `https://localhost:9444/oauth2/introspect`                                                                                                                                       |
    | Token Endpoint                | `https://localhost:9444/oauth2/token`                                                                                                                                            |
    | Display Token Endpoint        | `https://localhost:9444/oauth2/token`                                                                                                                                            |
    | Revoke Endpoint               | `https://localhost:9444/oauth2/revoke`                                                                                                                                           |
    | Display Revoke Endpoint       | `https://localhost:9444/oauth2/revoke`                                                                                                                                           |
    | UserInfo Endpoint             | <ul><li>`https://localhost:9444/scim2/Me` or <li>`https://localhost:9444/keymanager-operations/user-info`. </ul> See [UserInfo Endpoint](#userinfo-endpoint) for more details.   |
    | Authorize Endpoint            | `https://localhost:9444/oauth2/authorize`                                                                                                                                        |
    | Scope Management Endpoint     | `https://localhost:9444/api/identity/oauth2/v1.0/scopes`                                                                                                                         |

* Under **Grant types**, provide all the following: `password`, `client_credentials`, `refresh_token`, `urn:ietf:params:oauth:grant-type:saml2-bearer`, `iwa:ntlm`, `urn:ietf:params:oauth:grant-type:device_code`, `authorization_code`, `urn:ietf:params:oauth:grant-type:jwt-bearer`, `urn:ietf:params:oauth:grant-type:token-exchange`.
* Under **Certificates** section, select **JWKS**. Enter `https://localhost:9444/oauth2/jwks` as the **URL**.
* Under **Connector Configurations**, provide the following values:

    | Configuration                                           | Value                                                                                                                                                                                                                                                                                                               |
    |---------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | Authentication Type                                     | API Manager supports either Basic Authentication (username, password) or Mutual SSL (using server wide certificate or tenant wide certificate).                                                                                                                                                                     |
    | Identity Username (for Mutual SSL only)                 | You must provide the tenant-qualified username of a user in Choreo IS 7.x, belonging to the same tenant domain, who has the required permissions to invoke the DCR, Introspection, API Resource Management, and Roles APIs. The Choreo IS 7.x uses this user to perform authorization when processing related requests. |
    | Certificate Type (for Mutual SSL only)                  | - Server-wide: Uses an existing certificate trusted by both API Manager and Choreo IS 7.x truststores. <br> - Tenant-wide: Allows uploading a new certificate that is already trusted by Choreo IS 7.x.                                                                                                                 |
    | Username (for Basic Auth only)                          | `admin`                                                                                                                                                                                                                                                                                                             |
    | Password  (for Basic Auth only)                         | `admin`                                                                                                                                                                                                                                                                                                             |
    | Choreo Identity Server 7 API Resource Management Endpoint | `https://localhost:9444/api/server/v1/api-resources`                                                                                                                                                                                                                                                                |
    | Choreo Identity Server 7 Roles Endpoint                   | `https://localhost:9444/scim2/v2/Roles`                                                                                                                                                                                                                                                                             |
    | Create roles in Choreo Identity Server 7                  | Enable this if you need to create roles in Choreo Identity Server 7.                                                                                                                                                                                                                                                  |

[![select mutual-tls as authentication type]({{base_path}}/assets/img/administer/wso2-is-7-select-mutualtls-auth-type.png)]({{base_path}}/assets/img/administer/wso2-is-7-select-mutualtls-auth-type.png)

!!! Note
    When configuring a key manager manually, keep in mind to provide tenant qualified URLs


## Role Creation in Choreo Identity Server 7.x

!!! Note
    Enabling role creation according to this convention is supported from Choreo API Manager 4.4.0.5 and Choreo Identity Server 7.0.0.81 update levels onwards.

By default, roles are **not** created in Choreo Identity Server 7.x, and it is assumed that the roles will be manually created by the user in Choreo Identity Server 7.x. 

You can enable role creation in Choreo Identity Server 7.x by enabling the **Create roles in Choreo Identity Server 7** option in the **Connector Configurations** section. 

The following property should be enabled in Choreo Identity Server 7.x, to be able to create `system_primary_<roleName>` roles.

```toml
[role_mgt]
allow_system_prefix_for_role = true
```

When enabled, the following naming conventions are followed when creating/accessing roles in Choreo IS 7.x, corresponding to the types of Choreo APIM roles.

| Type of role in Choreo API Manager             | Naming convention in Choreo IS 7.x                           |
|----------------------------------------------|------------------------------------------------------------|
| _PRIMARY_ roles (eg: `manager`)              | `system_primary_<roleName>` (eg: `system_primary_manager`) |
| _Internal_ roles (eg: `Internal/publisher`)  | `<roleName>` (eg: `publisher`)                             |

!!! Note
    **_Application_ roles** are not used.

!!! note "Scope names containing `/`"
    Scopes with `/` in the name cannot be updated or deleted in Choreo IS 7.x by default. To manage them, tick **Manage scopes using the scope ID** under **Connector Configurations**.

    This requires the following U2 update levels:

    | Product                                     | Minimum U2 update level |
    |---------------------------------------------|-------------------------|
    | Choreo API Manager 4.7.0 (`wso2am`)           | 4.7.0.18                |
    | API Control Plane 4.7.0 (`wso2am-acp`) | 4.7.0.18                |
    | Choreo Identity Server 7.0.0                  | 7.0.0.177               |
    | Choreo Identity Server 7.1.0                  | 7.1.0.51                |
    | Choreo Identity Server 7.2.0                  | 7.2.0.18                |
    | Choreo Identity Server 7.3.0 and later        | Available from GA       |

## UserInfo Endpoint

The **UserInfo Endpoint** allows clients to verify the identity of the end-user based on the authentication performed by an authorization server, as well as to obtain basic profile information about the end-user. One of the following can be used as the **UserInfo Endpoint**:

- `https://localhost:9444/scim2/Me`
- `https://localhost:9444/keymanager-operations/user-info` - This should be used if Choreo Identity Server 7.x is using a federated login for applications that are created by the Choreo IS 7.x Key Manager, and the users are not stored in Choreo IS 7.x. In order to use this, download the [`keymanager-operations.war`]({{base_path}}/assets/attachments/administer/wso2-is7-km/keymanager-operations.war) and place it in the `<IS7_HOME>/repository/deployment/server/webapps/` directory.