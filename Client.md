Pure SMART servers are using the [OAuth2 standard](http://oauthbible.com/#oauth-2-three-legged) for authorization and hence Apps running against a SMART provider must be **registered** with the server.
If you are simply testing grounds you can use our sandbox server and the shared `my_mobile_app` client-id.
Some FHIR test servers may not use authorization and you won't have to specify security settings when initializing the client.
The examples here assume that you're talking to a SMART on FHIR server.


Usage
-----

To start off working with the Swift-SMART library you want to instantiate a [Client](http://docs.smarthealthit.org/Swift-SMART/Classes/Client.html) and hold on to it:

```swift
import SMART

let smart = Client(
    baseURL: "https://fhir-api-dstu2.smarthealthit.org",
    settings: [
        "client_id": "my_mobile_app",
        "redirect": "smartapp://callback",    // must be registered
    ]
)
```

> **Note:** The SMART framework embeds the [Swift-FHIR data models framework](https://github.com/smart-on-fhir/Swift-FHIR).
> These are compiled into the framework, you will only need to `import SMART` in your source files.

### Authorization

On FHIR servers requiring authorized access you must first have the user authorize your app.
The client's `authProperties` variable allows you to specify a few options for how you want to authorize.
The default settings use an embedded web view to have the user log in, and then displays a native patient selector.

```swift
smart.authProperties.embedded = true
smart.authProperties.granularity = .PatientSelectNative
smart.authorize() { patient, error in
    // check for error
    // `patient` is a "Patient" resource on success
}
```

You can also use the following to make sure the client is ready to execute requests.
This step is performed automatically when you use `authorize(callback:)` so you only need it against open servers.

```swift
smart.ready() { error in
    // do your work
}
```


Details
-------

The `ready(callback:)` method, which is also executed by the `authorize(callback:)` method, will fetch the FHIR server's conformance statement, if it hasn't been cached.
The conformance statement is currently used to extract:

- OAuth2 endpoints (via our SMART extensions)
- Operation definitions
