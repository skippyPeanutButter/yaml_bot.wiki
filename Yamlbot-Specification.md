# Yamlbot Specification

This document outlines the proper format when specifying rules within a
`.yamlbot.yml` file.

You can see a list of [examples](#examples) below.

```yaml
root_keys:
  required:
    - key1:
        subkeys:
          required:
            - subkey1:
                accepted_types:
                  - String
                  - Array
            - subkey2:
                accepted_types:
                  - Fixnum
          optional:
            - subkey3:
                values:
                  - ruby
                  - 13
                  - true
    - key2:
        accepted_types:
          - String
        values:
          - foo
          - bar
    - key3:
        accepted_types:
          - TrueClass

  optional:
    - key4:
        accepted_types:
          - Fixnum
        values:
          - 42
    - key5:
        subkeys:
          required:
            key6:
              accepted_types:
                - Fixnum

```

### root keys

`root_keys` - The yaml keys that are specified as being at the top-most level of the yaml file.<br><br>
This key is required in a rules file.

```yaml
root_keys:
  required:
    ...
  optional:
    ...
```

Not having the `root_keys` key leads to a ValidationError.

### required

* `required` - Keys nested directly below a required key are marked as
necessary for a properly formatted yaml file.

```yaml
root_keys:
  required:
```

The `required` key may be
listed below the `root_keys` key and the `subkeys` key.

```yaml
...
  - key1:
      subkeys:
        required:
          ...
```

Any required keys that are defined in a .yamlbot.yml file that are not
found within the yaml file being validated will generate a violation.
`required` subkeys may be listed under `optional` keys, in this instance it
would mean that if an optional key is defined in a yaml file then the
required subkeys must also be defined.

```yaml
...
  optional:
    - key5:
        subkeys:
          required:
            ...
```

This key is required in a rules file if `optional` keys are not specified.

### optional

* `optional` - Keys nested directly below an optional key may be missing
from a properly formatted yaml file. The purpose of listing optional keys
are to validate they contain the values the keys are given if they are
included. The `optional` key may be listed below the `root_keys` key and
the `subkeys` key. 

```yaml
root_keys:
  optional:
    - key1:
        subkeys:
          optional:
             ...
```

An `optional` key denotes that it may be missing from
a yaml file and the yamlbot validator will not generate a violation.<br><br>

This key is required in a rules file if `required` keys are not specified.

### subkeys

* `subkeys` - Keys below the `subkeys` key mark keys that are allowed to
be below a particular key. `subkeys` take a map of `required` and
`optional` keys.

```yaml
...
  - key1:
      subkeys:
        required:
          ...
        optional:
          ...
```

This key is optional in a rules file.

### accepted types

* `accepted_types` - Key that is nested below a user defined key. It
determines the types of data accepted for a particular key.

> Validating key `important_key` contains a value of a `Fixnum`
type.

```yaml
  ...
  important_key:
    accepted_types:
      - Fixnum
      - ...
```

The types are defined [types](#Types). To see what ruby objects yaml types are
converted to see [yaml for ruby](http://yaml.org/YAML_for_ruby.html).<br><br>
This key is required, if the parent key does not have a `subkeys` key, or if
the parent key does not have a `values` key.

### values

* `values` - Key that is nested below a user defined key. It determines a list
of possible that a particular key is allowed to have. Having value that is 
not part of that list causes a violation.

> Validating key `important_key` contains one of the 3 allowed values `foo`,
`bar`, or `baz`.

```yaml
  ...
  important_key:
    values:
      - foo
      - bar
      - baz
```

This key is required, if the parent key does not have a `subkeys` key, or if
the parent key does not have an `accepted_types` key.

### Examples

Validating that the `language` key contains a value that is a `String` and 
contains a value of `android`, `osx`, `ruby`, or `go`.

```yaml
root_keys:
  required:
    - language:
        accepted_types:
          - String
        values:
          - android
          - osx
          - ruby
          - go
```

Validating that the `shell` key contains a value that is a `String` and
contains any value. It can thought of as validating the `shell` key
contains any string.

```yaml
root_keys:
  optional:
    - shell:
        accepted_types:
          - String
        values:
          - '*' # any value is acceptable
```

Validate `version` contains any floating point number.

```yaml
root_keys:
  optional:
    - version:
        accepted_types:
          - Float
        values:
          - '*' # any value is acceptable
```

Validating `rvm` contains the value '1.9.3', or '2.0.0'.

```yaml
root_keys:
  optional:
    - rvm:
        values: ['1.9.3', '2.0.0']
```

### Accepted Types

- Array
- Hash
- String
- Float
- Fixnum
- TrueClass
- FalseClass
