The embedded [Swift-FHIR](https://github.com/smart-on-fhir/Swift-FHIR) library contains classes for all base FHIR profiles.
All classes are documented in the [technical documentation](http://docs.smarthealthit.org/Swift-SMART/), their inheritance graph usually is:

- [FHIRElement](http://docs.smarthealthit.org/Swift-SMART/Classes/FHIRElement.html)
    - [FHIRResource](http://docs.smarthealthit.org/Swift-SMART/Classes/FHIRResource.html)
        + [Resource](http://docs.smarthealthit.org/Swift-SMART/Classes/Resource.html), generated from the base resource profile
            * [DomainResource](http://docs.smarthealthit.org/Swift-SMART/Classes/DomainResource.html), generated from the domain resource profile


Instantiation
-------------

You have several options to instantiate FHIR elements and resources.
For now only JSON serialization is supported.

These code examples assume a valid JSON file named `Contract.json` to be present in the App bundle.
Error checking is omitted for readability purposes.

#### Hardcoded

```swift
let url = NSBundle.mainBundle().URLForResource("contract", withExtension: "json")!
let data = NSData(contentsOfURL: url)!
let json = NSJSONSerialization.JSONObjectWithData(data, options: nil, error: nil) as! FHIRJSON

let contract = Contract(json: json)
```

Equivalent to:

```swift
let path = NSBundle.mainBundle().pathForResource("contract", ofType: "json")!
let contract = Contract.instantiateFromPath(path, error: nil)     // may be nil
```

#### Factory

```swift
let url = NSBundle.mainBundle().URLForResource("Contract", withExtension: "json")!
let data = NSData(contentsOfURL: url)!
let json = NSJSONSerialization.JSONObjectWithData(data, options: nil, error: nil) as! FHIRJSON

let contract = FHIRElement.instantiateFrom(json, owner: nil) as? Contract
// equal to
let type = json["resourceType"] as! String
let contract = FHIRElement.factory(type, json: json, owner: nil)
```

#### NSBundle Extension

This uses the factory methods shown above.

```swift
let contract = NSBundle.mainBundle().fhir_bundledResource("Contract") as? Contract
```

#### REST API

See the `read` interaction below.


Usage
-----

The [FHIR REST API](http://hl7-fhir.github.io/http.html) defines a set of logical interactions.
These are all (to be) implemented as a class extension on [Resource](http://docs.smarthealthit.org/Swift-SMART/Extensions/Resource.html), at instance- or class-level, or are handled by the [Server](http://docs.smarthealthit.org/Swift-SMART/Classes/Server.html) instance the client is hanging on to.

Currently, all server interactions use the JSON format.
These interactions will all use the [Server's](http://docs.smarthealthit.org/Swift-SMART/Classes/Server.html) JSON methods:

- `getJSON(path:callback:)`
- `putJSON(path:body:callback:)`
- `postJSON(path:body:callback:)`

### Instance Level

#### read

```swift
Patient.read({patient-id}, server: smart.server) { resource, error in
    // check error
    // `resource` is a "Patient" instance on success
}
```

#### vread

TBD

#### update

```swift
let encounter = Encounter(...)      // must have _server assigned
encounter.update() { error in
    // check error
}
```

#### delete

```swift
let encounter = Encounter(...)      // must have _server assigned
encounter.delete() { error in
    // check error
}
```


#### history

TBD


### Type Level

#### create

```swift
let prescription = MedicationPrescription(...)
prescription.create(server: smart.server) { error in
    // check error
}
```

#### search

See the [search page](Search) for detailed instructions.
A basic example:

```swift
MedicationPrescription.search(["patient": id])
.perform(smart.server) { bundle, error in
    // check error
    // `bundle` is a Bundle instance
}
```

#### history

TBD

### System Level

#### conformance

The [Server](http://docs.smarthealthit.org/Swift-SMART/Classes/Server.html#/Server%20Conformance) instance handles working with the conformance statement.
You don't usually need to work with conformance yourself, but you still can if you desire to do so.
Take a look at the _Server_ and [_Conformance_](http://docs.smarthealthit.org/Swift-SMART/Classes/Conformance.html) class documentation for details.

#### transaction

TBD

#### history

TBD

#### search

See the [search page](Search).
