![](wiki/assets/banner.png)

Swift-SMART is a full client implementation of the [🔥**FHIR**](http://www.hl7.org/fhir/) specification written in Swift.

It contains classes representing all default **profiles** (i.e. data models) and provides an implementation of _Client_ and _Server_ objects to communicate with a FHIR server.
Authorization with servers protected by **OAuth2** is supported out of the box.

- [Installation & Xcode Setup](Installation)
- [Client Setup & Authorization](Client)
- [Resource Usage](Resources)
- [Search](Search)
- [Operations](Operations)


Other Resources
---------------

- [Technical Documentation][docs] of classes, properties and methods
- [Medication List][sample] sample app
- [SMART on FHIR][smart] API documentation
- [FHIR][] `DSTU 2` ballot version

[docs]: http://docs.smarthealthit.org/Swift-SMART/
[sample]: https://github.com/smart-on-fhir/SoF-MedList
[smart]: http://docs.smarthealthit.org
[fhir]: http://hl7.org/fhir/2015May/index.html


QuickStart
----------

To get you off the ground quickly, here's how you instantiate a _Client_ handle, have the user login and select a patient, then fetch that patient's _MedicationPrescription_ resources:

```swift
import SMART

// create the client
let smart = Client(
    baseURL: "https://fhir-api-dstu2.smarthealthit.org",
    settings: [
        "client_id": "my_mobile_app",
        "redirect": "smartapp://callback",    // must be registered
    ]
)

// authorize, then search for prescriptions
smart.authorize() { patient, error in
    if nil != error || nil == patient {
        // report error
    }
    else {
        MedicationPrescription.search(["patient": patient.id])
        .perform(smart.server) { bundle, error in
            if nil != error {
                // report error
            }
            else {
                var meds = [MedicationPrescription]()
                if let entries = bundle?.entry {
                    for entry in entries {
                        if let med = entry.resource as? MedicationPrescription {
                            meds.append(med)
                        }
                    }
                }
                
                // now `meds` holds all known patient prescriptions
            }
        }
    }
}
```