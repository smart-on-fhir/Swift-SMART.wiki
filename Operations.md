FHIR supports [extended operations](https://hl7-fhir.github.io/operations.html) on the RESTful API.
The Swift framework supports these with the [FHIROperation](http://docs.smarthealthit.org/Swift-SMART/Classes/FHIROperation.html) class, which has a typealias to `$` for neat semantics.


Usage
-----

To simply perform the `$everything` operation on an existing Patient resource you would do:

```swift
patient.perform($("everything")) { resource, error in
    // check error
    // `resource` is an instance of the expected profile
}
```

On success `resource` in this case will contain a [Bundle](http://docs.smarthealthit.org/Swift-SMART/Classes/Bundle.html) with everything the server holds pertaining to the patient.
More complex operations with input parameters to come.


Details
-------

Our [Server](http://docs.smarthealthit.org/Swift-SMART/Classes/Server.html) class has an implementation to support operations by validating them against the server's conformance statement first.
The `$everything` example shown above cascades into.
Each step that might fail will result in the callback being called with the respective error message and a _nil_ resource.

1. Instantiate _FHIROperation_ with the correct operation name: `$("everything")`
2. Calling `patient.perform(operation:callback:)`:
    1. Sets the operation's `instance` property to the resource
    2. Sets the operation's `context` property to be _.Instance_
    3. Calls the resource's server `perform(operation:callback:)` method, which – assuming the server's conformance statement has been grabbed – then:
        1. Retrieves the [OperationDefinition](http://docs.smarthealthit.org/Swift-SMART/Classes/OperationDefinition.html) resource from the server (unless it has been cached before)
        2. Calls the operation's `validateWith(definition:error:)` method and on success
        3. Calls the operation's `perform(server:callback:)` method which:
            1. Creates the correct REST path relative to the server
            2. TODO: Adds input parameters to the request
            3. Calls the server's `getJSON(path:callback:)` which on success returns a resource in its [FHIRServerJSONResponse](http://docs.smarthealthit.org/Swift-SMART/Classes/FHIRServerJSONResponse.html) response.
            4. Instantiates the correct resource class to return with the callback
