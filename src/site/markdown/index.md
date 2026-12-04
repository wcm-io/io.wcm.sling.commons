## About Sling Commons

Common Sling utility and helper functions.

[![Maven Central](https://img.shields.io/maven-central/v/io.wcm/io.wcm.sling.commons)](https://repo1.maven.org/maven2/io/wcm/io.wcm.sling.commons/)
[![Maven Downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fdevops.wcm.io%2Fmaven-download-data%2Fartifact-download-data.json&query=%24%5B'io.wcm%3Aio.wcm.sling.commons'%5D.downloads&label=downloads)](https://repo1.maven.org/maven2/io/wcm/io.wcm.sling.commons/)


### Documentation

* [Context-Aware Services][caservice]
* [API documentation][apidocs]
* [Changelog][changelog]


### Overview

The Sling Commons library contains:

* [Context-Aware Services][caservice] which pick the best-matching OSGi service implementation based on resource context.
* `RequestContext` interface which supports getting the current request via a ThreadLocal
* Helper `AdaptTo` class for adapting with non-null check
* Helper classes for accessing typed request parameters and selectors from the current request
* An `ImmutableValueMap` implementation with similar interface like Google Guava's `ImmutableMap`
* Other useful helper classes, see [API documentation][apidocs]


### AEM Version Support Matrix

|wcm.io Sling Commons version |AEM version supported
|-----------------------------|----------------------
|1.7.0 or higher              |AEM 6.5.24+, AEM 6.6.2+, AEMaaCS
|1.5.0 - 1.6.x                |AEM 6.5.7+, AEM 6.6.0+, AEMaaCS
|1.4.x                        |AEM 6.4+, AEMaaCS
|1.3.x                        |AEM 6.3+
|1.0.x - 1.2.x                |AEM 6.1+
|0.x                          |AEM 6.0+


### GitHub Repository

Sources: https://github.com/wcm-io/io.wcm.sling.commons


[apidocs]: apidocs/
[changelog]: changes.html
[caservice]: context-aware-services.html
