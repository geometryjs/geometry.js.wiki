As the library is in an interpreted language (JavaScript), we need to consider requirements on the system, that runs code using the library.

## Software requirements

The library is compiled into JavaScript version ES2015. This means that the library can be used in any browser that supports ES2015. This includes all modern browsers, such as Chrome, Firefox, Edge, and Safari. It also includes all modern mobile browsers, such as Chrome for Android, Firefox for Android, and Safari for iOS.  
Upgrading the target version of the library is possible, but should be considered a breaking change. Downgrading the target version of the library is not possible with the current configuration. If a refactor enables the library to be compiled into a lower version of JavaScript, then the target version can be downgraded. Downgrading the target version of the library is not considered a breaking change.

## Hardware requirements

Currently the library has no hardware requirements.

## Web API requirements

Using advance web APIs (such as WebWorkers or WebGPU) is not recommended. If features are implemented using these APIs, then they should be optional and should have a fallback implementation. The fallback should trigger automatically without action from the user. The fallback should be as close to the original implementation as possible (performance loss is acceptable, but features should be equivalent).
