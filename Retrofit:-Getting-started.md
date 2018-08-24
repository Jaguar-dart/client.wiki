Adding the dependencies:

Retrofit uses `build_runner` to generate API implementation for Retrofit specification. To add Retrofit generation support to your project add the following dependencies to your `dev_dependencies` sections of your `pubspec.yaml`:

**pubspec.yaml**:
```yaml
...

dependencies:
  jaguar_retrofit:

dev_dependencies:
  jaguar_retrofit_gen:
  build_runner:

...
```