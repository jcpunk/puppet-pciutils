# Changelog

All notable changes to this project will be documented in this file.

## Release 2.2.0

**Features**

- add `installed_vendor_svendors_by_class_id` key to fact
- add `installed_drivers_by_class_id` key to fact

## Release 2.1.0

**Features**

- add `installed_svendors_by_class_id` key to fact

## Release 2.0.3

**Bugfixes**

- Generate fact more efficiently

## Release 2.0.2

**Features**

- Note stdlib 10 compat

## Release 2.0.1

**Bugfixes**

- Some call paths could result in '`0x`' as the entire string

## Release 2.0.0

**Breaking Change**

- All hex fact values are now prefixed with `0x` to avoid facter casting to numeric

## Release 1.3.0

**Features**

- Add Vendor and VendorID to by_name hash

## Release 1.2.0

**Features**

- Add more fact keys for class_id hex

## Release 1.1.0

**Features**

- Added hex code list of vendors detected on system

## Release 1.0.0

**Breaking Change**

- The structure of the fact has changed completely.

**Features**

- Cards may now be located by their hex id codes

## Release 0.1.0

**Features**

**Bugfixes**

**Known Issues**
