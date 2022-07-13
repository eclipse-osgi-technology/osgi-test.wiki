Release Notes 1.2.1

Fixes since [1.2.0](https://github.com/osgi/osgi-test/wiki/Release-Notes-1.2.0)

* The `org.osgi.test.bom` pom file was incorrect and unusable. It was the unflattened pom due to a configuration change to the flatten plugin.

Updates since [1.1.0](https://github.com/osgi/osgi-test/wiki/Release-Notes-1.1.0):

* Fixes to how the `BundleContext` for a `Class` is computed. There is now a `ContextHelper` class which provide a common implementation and exceptions when no `BundleContext` is available.
* `org.osgi.test.junit5` now exports the `org.osgi.test.common.annotation` package without substitution. The means that if both the `org.osgi.test.junit4` and `org.osgi.test.junit5` bundles are installed, then the `org.osgi.test.common.annotation` package from `org.osgi.test.junit5` will be used since its annotations are decorated with `ExtendWith` annotations. 
* `ServiceExtension` is updated to better handle generic wildcard use.

Dependency updates:
* `assertj-core`: 3.23.1

