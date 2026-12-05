[![Build Status](https://github.com/pqrs-org/cpp-osx-iokit_hid_value/workflows/CI/badge.svg)](https://github.com/pqrs-org/cpp-osx-iokit_hid_value/actions)
[![License](https://img.shields.io/badge/license-Boost%20Software%20License-blue.svg)](https://github.com/pqrs-org/cpp-osx-iokit_hid_value/blob/main/LICENSE.md)

# cpp-osx-iokit_hid_value

A wrapper of `IOHIDValueRef`.

## Requirements

cpp-osx-iokit_hid_value depends the following classes.

- [pqrs::hid](https://github.com/pqrs-org/cpp-hid)
- [pqrs::osx::chrono](https://github.com/pqrs-org/cpp-osx-chrono)
- [pqrs::osx::iokit_hid_element](https://github.com/pqrs-org/cpp-osx-iokit_hid_element)

## Install

Copy `include/pqrs` and `vendor/vendor/include` directories into your include directory.

## Refreshing vendored dependencies

Run the following command from the repository root.

```shell
make -C vendor update
```
