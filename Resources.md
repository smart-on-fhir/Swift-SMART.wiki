The embedded [Swift-FHIR](https://github.com/smart-on-fhir/Swift-FHIR) library contains classes for all base FHIR profiles.
All classes are documented in the [technical documentation](http://docs.smarthealthit.org/Swift-SMART/), their inheritance graph usually is:

- [FHIRElement](http://docs.smarthealthit.org/Swift-SMART/Classes/FHIRElement.html)
    - [FHIRResource](http://docs.smarthealthit.org/Swift-SMART/Classes/FHIRResource.html)
        + [Resource](http://docs.smarthealthit.org/Swift-SMART/Classes/Resource.html), generated from the base resource profile
            * [DomainResource](http://docs.smarthealthit.org/Swift-SMART/Classes/DomainResource.html), generated from the domain resource profile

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
let encounter = Encounter(...)
encounter.create(server: smart.server) { error in
    // check error
}
```

#### delete

TBD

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
