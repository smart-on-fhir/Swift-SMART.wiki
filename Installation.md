Currently the best way to obtain the framework is via `git`.
It is also [available as CocoaPod](https://cocoapods.org/pods/SMART).

### Via git

Using Terminal.app, navigate to your project directory and execute:

```sh
$ git clone --recursive https://github.com/smart-on-fhir/Swift-SMART.git
```

This will download the latest codebase and all dependencies of the _master_ branch.
To use a different branch, e.g. the _develop_ branch, add `-b develop` to the clone command or checkout the appropriate branch after cloning.
Once this process completes open your app project in Xcode and add `SwiftSMART.xcodeproj`:

![Adding to Xcode](assets/step-adding.png)

Now link the framework to your app:

![Linking](assets/step-linking.png)

1. Make your App also build the framework
2. Link it
3. Embed the framework in your app (as of Xcode 6.2, this step happens in the "General" tab)

