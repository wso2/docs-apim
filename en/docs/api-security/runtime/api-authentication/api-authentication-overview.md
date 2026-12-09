# Overview

API authentication is a way of protecting API access from unidentified or anonymous access. It ensures that the API is secured and accessible only by the consumers who proves their identity and whose identities are found within the API Management Platform. 

Choreo API Manager offers the following authentication mechanisms to secure your API from unauthenticated access.

- [Securing APIs using OAuth2 Access Tokens]({{base_path}}/api-security/runtime/api-authentication/secure-apis-using-oauth2-tokens)

    - [JWT (Self Contained) Access Tokens]({{base_path}}/api-security/key-management/tokens/jwt-tokens)
    
- [Secure APIs Using API Keys]({{base_path}}/api-security/runtime/api-authentication/secure-apis-using-api-keys)

- [Secure APIs Using Mutual SSL]({{base_path}}/api-security/runtime/api-authentication/secure-apis-using-mutual-ssl)

- [Secure APIs Using Basic Authentication]({{base_path}}/api-security/runtime/api-authentication/secure-apis-using-basic-authentication)


Choreo API Manager allows you to enable multiple Key Managers for authentication.

- The tenant admin can configure preferred Key Managers via the Admin Portal console. For more information, see
[Configuring Key Managers]({{base_path}}/api-security/key-management/third-party-key-managers/overview).

- The enabled Key Managers can be disabled for a given API via the Publisher by navigating to
**Develop -> API Configurations -> Runtime -> Application Level Security -> Key Manager Configuration**

    [![Disable Key Managers]({{base_path}}/assets/img/learn/multiple-km-publisher.png)]({{base_path}}/assets/img/learn/multiple-km-publisher.png)

- Application users are able to generate keys for an application using a preferred Key Manager as shown below.

    [![Disable Key Managers]({{base_path}}/assets/img/learn/multiple-km-devportal.png)]({{base_path}}/assets/img/learn/multiple-km-devportal.png)
