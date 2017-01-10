Validating a set of possible values for a key, rather than just the Data type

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
    - shell:
        accepted_types:
          - String
        values:
          - '*' # any value is acceptable
    - rvm:
        values: ['1.9.3', '2.0.0']
```