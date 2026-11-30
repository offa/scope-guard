# Scope Guard

[![CI](https://github.com/offa/scope-guard/workflows/ci/badge.svg)](https://github.com/offa/scope-guard/actions)
[![GitHub release](https://img.shields.io/github/release/offa/scope-guard.svg)](https://github.com/offa/scope-guard/releases)
[![License](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)
![C++](https://img.shields.io/badge/c++-17-green.svg)

Implementation of *Scope Guards* (`scope_exit`, `scope_success`, `scope_fail`) and `unique_resource` as proposed in [**P0052R10**][1].

- **`scope_exit`:** Executes a callable when the current scope is left
- **`scope_success`:** Executes a callable when the scope exits without an active exception
- **`scope_fail`:** Executes a callable when the scope exits due to an exception
- **`unique_resource`:** RAII wrapper that owns a resource and invokes its deleter on destruction or when reset; `release()` gives up ownership without invoking the deleter
- **`make_unique_resource_checked()`:** Helper that creates a `unique_resource` and releases ownership if the resource equals an invalid value, so the deleter is not called


## Compatibility

This implementation follows the interface of [P0052][1], with the following differences:

###### Namespace
The namespace `sr` is used instead of `std`.

###### Filenames
Headers use a `.h` suffix. Set the CMake option `SCOPEGUARD_ENABLE_COMPAT_HEADER=ON` to generate and install a standard-compatible header named `scope` (without an extension) that includes `scope.h`.


## Standardisation progress

[P0052][1] was adopted in March 2019 and is now part of [*Library Fundamentals v3*][2].


## Documentation

- [*P0052R10 – Generic Scope Guard and RAII Wrapper for the Standard Library*][1] (P. Sommerlad, A. L. Sandoval, E. Niebler, D. Krügler)
- [*N4853 – C++ Extensions for Library Fundamentals, Version 3*][2] (T. Köppe)


## Usage Examples

### scope_exit

```cpp
#include <iostream>
#include "scope_exit.h"

void example() {
    // The lambda is executed when the scope is left (normal or exceptional exit)
    sr::scope_exit guard{[] {
        std::cout << "Cleanup executed when scope exits\n";
    }};

    // Do work ...
}
```

### scope_success

```cpp
#include <iostream>
#include "scope_success.h"

void example() {
    // The lambda is executed only if the scope is left normally (no exception)
    sr::scope_success guard{[] {
        std::cout << "Success: no exception was thrown\n";
    }};

    // Do work that might throw ...
}
```

### scope_fail

```cpp
#include <iostream>
#include "scope_fail.h"

void example() {
    // The lambda is executed only if an exception is thrown within the scope
    sr::scope_fail guard{[] {
        std::cout << "Failure: an exception was thrown\n";
    }};

    // Do work that might throw ...
}
```

### unique_resource

```cpp
#include <iostream>
#include "unique_resource.h"

class Resource {
    // ...
};

void example() {
    // The deleter is called when the unique_resource is destroyed or reset
    sr::unique_resource resource{
        Resource{"Example resource"},
        [](Resource r) {
            std::cout << "Resource deleted\n";
            // Delete r
        }
    };

    auto& res = resource.get();
    // Use resource ...
}
```

### make_unique_resource_checked()

```cpp
#include <iostream>
#include "unique_resource.h"

class Resource {
    // ...
};

void example() {
    // If the resource equals the invalid value, the deleter is never called
    auto resource = sr::make_unique_resource_checked(
        Resource{"Example resource"},
        Resource{"invalid"},  // invalid value
        [](Resource r) {
            std::cout << "Resource deleted\n";
            // Delete r
        });

    auto& res = resource.get();
    // Use resource ...
}
```


## License

**MIT License**

    Copyright (c) 2017-2026 offa

    Permission is hereby granted, free of charge, to any person obtaining a copy
    of this software and associated documentation files (the "Software"), to deal
    in the Software without restriction, including without limitation the rights
    to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
    copies of the Software, and to permit persons to whom the Software is
    furnished to do so, subject to the following conditions:

    The above copyright notice and this permission notice shall be included in all
    copies or substantial portions of the Software.

    THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
    IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
    FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
    AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
    LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
    OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
    SOFTWARE.


[1]: https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p0052r10.pdf
[2]: https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2020/n4853.html
