# Whereabouts

Whereabouts is an android library which leverages Kotlin concurrency to streamline location fetching

## Topics
* [Features](#features)
* [Installation](#Installation)
* [Usage](#Usage)

## Features

* Written in Kotlin
* Single-line request
* Location permission management
* Returns optimised location

## Installation

### Gradle Dependency

* Add the JitPack repository to your **project level build.gradle** file.

```
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```

* Add the library dependency in your **app level build.gradle** file.

```
dependencies {
    implementation 'com.github.smokelaboratory:whereabouts:1.0.3'
}
```

## Usage

### Initialisation

```kotlin
CoroutineScope(Dispatchers.IO).launch {
    try {
        val location = WhereAbouts(context).fetchLocation()
    } catch (e: WhereAbouts.LocationPermissionException) {
        e.printStackTrace()
    } catch (e: WhereAbouts.AccuracyPermissionException) {
        e.printStackTrace()
    } catch (e: WhereAbouts.FlightModeException) {
        e.printStackTrace()
    } catch (e: WhereAbouts.PrecisionException) {
        e.printStackTrace()
    }
}
```
* This one line of code will ask for location permission & accuracy permission. In case of success, it will return Location object and in case of error, it will throw respective exception

## License

```
   Copyright © 2021 smokelaboratory

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
```