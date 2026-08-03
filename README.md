
# Getting Started with CellPoint API

## Introduction

Service for interacting with CellPoint Digital's Payment Orchestration Platform (POP).

## Building

Supported Java version is **8+**.

The generated code uses a few Maven dependencies e.g., Jackson, OkHttp,
and Apache HttpClient. The reference to these dependencies is already
added in the pom.xml file will be installed automatically. Therefore,
you will need internet access for a successful build.

* In order to open the client library in Eclipse click on `File -> Import`.

![Importing SDK into Eclipse - Step 1](https://apidocs.io/illustration/java?workspaceFolder=CellPoint%20API-Java&workspaceName=CellPointApi&projectName=CellPointApiLib&rootNamespace=app.cellpoint.us.api.payments&groupId=CellPointApiLib&artifactId=cell-point-api-lib&version=1.17.1&step=import0)

* In the import dialog, select `Existing Java Project` and click `Next`.

![Importing SDK into Eclipse - Step 2](https://apidocs.io/illustration/java?workspaceFolder=CellPoint%20API-Java&workspaceName=CellPointApi&projectName=CellPointApiLib&rootNamespace=app.cellpoint.us.api.payments&groupId=CellPointApiLib&artifactId=cell-point-api-lib&version=1.17.1&step=import1)

* Browse to locate the folder containing the source code. Select the detected location of the project and click `Finish`.

![Importing SDK into Eclipse - Step 3](https://apidocs.io/illustration/java?workspaceFolder=CellPoint%20API-Java&workspaceName=CellPointApi&projectName=CellPointApiLib&rootNamespace=app.cellpoint.us.api.payments&groupId=CellPointApiLib&artifactId=cell-point-api-lib&version=1.17.1&step=import2)

* Upon successful import, the project will be automatically built by Eclipse after automatically resolving the dependencies.

![Importing SDK into Eclipse - Step 4](https://apidocs.io/illustration/java?workspaceFolder=CellPoint%20API-Java&workspaceName=CellPointApi&projectName=CellPointApiLib&rootNamespace=app.cellpoint.us.api.payments&groupId=CellPointApiLib&artifactId=cell-point-api-lib&version=1.17.1&step=import3)

* After successfully building the project, the client library needs to be installed as a Maven package in your local cache. Right-click on the project, select `Show in Local Terminal -> Terminal` or use `Ctrl + Alt + T` to open Terminal.

![Importing SDK into Eclipse - Step 5](https://apidocs.io/illustration/java?workspaceFolder=CellPoint%20API-Java&workspaceName=CellPointApi&projectName=CellPointApiLib&rootNamespace=app.cellpoint.us.api.payments&groupId=CellPointApiLib&artifactId=cell-point-api-lib&version=1.17.1&step=openTerminal)

* In the terminal dialog, run the following command to install client library.

```
mvn install -Dmaven.test.skip=true -Dmaven.javadoc.skip=true
```

![Importing SDK into Eclipse - Step 6](https://apidocs.io/illustration/java?workspaceFolder=CellPoint%20API-Java&workspaceName=CellPointApi&projectName=CellPointApiLib&rootNamespace=app.cellpoint.us.api.payments&groupId=CellPointApiLib&artifactId=cell-point-api-lib&version=1.17.1&step=installCommand)

## Installation

The following section explains how to use the CellPointApiLib library in a new project.

### 1. Starting a new project

For starting a new project, click the menu command `File > New > Project`.

![Add a new project in Eclipse](https://apidocs.io/illustration/java?workspaceFolder=CellPoint%20API-Java&workspaceName=CellPointApi&projectName=CellPointApiLib&rootNamespace=app.cellpoint.us.api.payments&groupId=CellPointApiLib&artifactId=cell-point-api-lib&version=1.17.1&step=createNewProject0)

Next, choose `Maven > Maven Project` and click `Next`.

![Create a new Maven Project - Step 1](https://apidocs.io/illustration/java?workspaceFolder=CellPoint%20API-Java&workspaceName=CellPointApi&projectName=CellPointApiLib&rootNamespace=app.cellpoint.us.api.payments&groupId=CellPointApiLib&artifactId=cell-point-api-lib&version=1.17.1&step=createNewProject1)

Here, make sure to use the current workspace by choosing `Use default Workspace location`, as shown in the picture below and click `Next`.

![Create a new Maven Project - Step 2](https://apidocs.io/illustration/java?workspaceFolder=CellPoint%20API-Java&workspaceName=CellPointApi&projectName=CellPointApiLib&rootNamespace=app.cellpoint.us.api.payments&groupId=CellPointApiLib&artifactId=cell-point-api-lib&version=1.17.1&step=createNewProject2)

Following this, select the *quick start* project type to create a simple project with an existing class and a `main` method. To do this, choose `maven-archetype-quickstart` item from the list and click `Next`.

![Create a new Maven Project - Step 3](https://apidocs.io/illustration/java?workspaceFolder=CellPoint%20API-Java&workspaceName=CellPointApi&projectName=CellPointApiLib&rootNamespace=app.cellpoint.us.api.payments&groupId=CellPointApiLib&artifactId=cell-point-api-lib&version=1.17.1&step=createNewProject3)

In the last step, provide a `Group Id` and `Artifact Id` as shown in the picture below and click `Finish`.

![Create a new Maven Project - Step 4](https://apidocs.io/illustration/java?workspaceFolder=CellPoint%20API-Java&workspaceName=CellPointApi&projectName=CellPointApiLib&rootNamespace=app.cellpoint.us.api.payments&groupId=CellPointApiLib&artifactId=cell-point-api-lib&version=1.17.1&step=createNewProject4)

### 2. Add reference of the library project

The created Maven project manages its dependencies using its `pom.xml` file. In order to add a dependency on the *CellPointApiLib* client library, double click on the `pom.xml` file in the `Package Explorer`. Opening the `pom.xml` file will render a graphical view on the canvas. Here, switch to the `Dependencies` tab and click the `Add` button as shown in the picture below.

![Adding dependency to the client library - Step 1](https://apidocs.io/illustration/java?workspaceFolder=CellPoint%20API-Java&workspaceName=CellPointApi&projectName=CellPointApiLib&rootNamespace=app.cellpoint.us.api.payments&groupId=CellPointApiLib&artifactId=cell-point-api-lib&version=1.17.1&step=testProject0)

Clicking the `Add` button will open a dialog where you need to specify CellPointApiLib in `Group Id`, cell-point-api-lib in `Artifact Id` and 1.17.1 in the `Version` fields. Once added click `OK`. Save the `pom.xml` file.

![Adding dependency to the client library - Step 2](https://apidocs.io/illustration/java?workspaceFolder=CellPoint%20API-Java&workspaceName=CellPointApi&projectName=CellPointApiLib&rootNamespace=app.cellpoint.us.api.payments&groupId=CellPointApiLib&artifactId=cell-point-api-lib&version=1.17.1&step=testProject1)

![Adding sample code](https://apidocs.io/illustration/java?workspaceFolder=CellPoint%20API-Java&workspaceName=CellPointApi&projectName=CellPointApiLib&rootNamespace=app.cellpoint.us.api.payments&groupId=CellPointApiLib&artifactId=cell-point-api-lib&version=1.17.1&step=testProject2)

### 3. Write sample code

Once the `SimpleConsoleApp` is created, a file named `App.java` will be visible in the *Package Explorer* with a `main` method. This is the entry point for the execution of the created project.
Here, you can add code to initialize the client library and instantiate a *Controller* class. Sample code to initialize the client library and using controller methods is given in the subsequent sections.

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| loggingConfig | [`Consumer<ApiLoggingConfiguration.Builder>`](doc/api-logging-configuration-builder.md) | Set up Logging Configuration instance. |
| cpdIssuedJwtCredentials | [`CpdIssuedJwtCredentials`](doc/auth/oauth-2-client-credentials-grant.md) | The Credentials Setter for OAuth 2 Client Credentials Grant |
| merchantIssuedJwtCredentials | [`MerchantIssuedJwtCredentials`](doc/auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

The API client can be initialized as follows:

```java
import app.cellpoint.us.api.payments.CellPointApiClient;
import app.cellpoint.us.api.payments.Environment;
import app.cellpoint.us.api.payments.authentication.CpdIssuedJwtModel;
import app.cellpoint.us.api.payments.authentication.MerchantIssuedJwtModel;
import app.cellpoint.us.api.payments.exceptions.ApiException;
import app.cellpoint.us.api.payments.http.response.ApiResponse;
import app.cellpoint.us.api.payments.models.OauthScopeCpdIssuedJwt;
import app.cellpoint.us.api.payments.models.OauthToken;
import java.io.IOException;
import java.util.Arrays;
import org.slf4j.event.Level;

public class Program {
    public static void main(String[] args) {
        CellPointApiClient client = new CellPointApiClient.Builder()
            .loggingConfig(builder -> builder
                    .level(Level.DEBUG)
                    .requestConfig(logConfigBuilder -> logConfigBuilder.body(true))
                    .responseConfig(logConfigBuilder -> logConfigBuilder.headers(true)))
            .httpClientConfig(configBuilder -> configBuilder
                    .timeout(0))
            .cpdIssuedJwtCredentials(new CpdIssuedJwtModel.Builder(
                    "OAuthClientId",
                    "OAuthClientSecret"
                )
                .oauthScopes(Arrays.asList(
                        OauthScopeCpdIssuedJwt.BUYER,
                        OauthScopeCpdIssuedJwt.DASHBOARDSVIEW
                    ))
                .build())
            .merchantIssuedJwtCredentials(new MerchantIssuedJwtModel.Builder(
                    "AccessToken"
                )
                .build())
            .environment(Environment.PRODUCTION)
            .build();

    }
}
```

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| PRODUCTION | **Default** |

## Authorization

This API uses the following authentication schemes.

* [`cpdIssuedJWT (OAuth 2 Client Credentials Grant)`](doc/auth/oauth-2-client-credentials-grant.md)
* [`merchantIssuedJWT (OAuth 2 Bearer token)`](doc/auth/oauth-2-bearer-token.md)

## List of APIs

* [Apple Pay](doc/controllers/apple-pay.md)
* [Payment Methods](doc/controllers/payment-methods.md)
* [Authentication](doc/controllers/authentication.md)
* [Bulk](doc/controllers/bulk.md)
* [Cards](doc/controllers/cards.md)
* [Notes](doc/controllers/notes.md)
* [Orders](doc/controllers/orders.md)
* [Proxy](doc/controllers/proxy.md)
* [Transactions](doc/controllers/transactions.md)
* [Wallet](doc/controllers/wallet.md)

## SDK Infrastructure

### Configuration

* [ApiLoggingConfiguration](doc/api-logging-configuration.md)
* [ApiLoggingConfiguration.Builder](doc/api-logging-configuration-builder.md)
* [ApiRequestLoggingConfiguration.Builder](doc/api-request-logging-configuration-builder.md)
* [ApiResponseLoggingConfiguration.Builder](doc/api-response-logging-configuration-builder.md)
* [Configuration Interface](doc/configuration-interface.md)
* [HttpClientConfiguration](doc/http-client-configuration.md)
* [HttpClientConfiguration.Builder](doc/http-client-configuration-builder.md)
* [HttpProxyConfiguration](doc/http-proxy-configuration.md)
* [HttpProxyConfiguration.Builder](doc/http-proxy-configuration-builder.md)

### HTTP

* [Headers](doc/headers.md)
* [HttpCallback Interface](doc/http-callback-interface.md)
* [HttpContext](doc/http-context.md)
* [HttpBodyRequest](doc/http-body-request.md)
* [HttpRequest](doc/http-request.md)
* [HttpResponse](doc/http-response.md)
* [HttpStringResponse](doc/http-string-response.md)

### Utilities

* [ApiException](doc/api-exception.md)
* [ApiResponse](doc/api-response.md)
* [ApiHelper](doc/api-helper.md)
* [FileWrapper](doc/file-wrapper.md)
* [DateTimeHelper](doc/date-time-helper.md)

