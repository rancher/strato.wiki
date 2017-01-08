strato.yml is an optional configuration file to go along with the Dockerfile for a package. It is used to define subpackages, dependencies, and other metadata.

The `include` key decides what files will be added to the subpackage. If a file is in a subpackage it will _not_ be in the main package.

```
subpackages:
  subpackage1:
    include:
    - ...
```

```
dependencies:
- ...
```

The `exclude` key filters out files from the main package.

```
exclude:
- ...
```