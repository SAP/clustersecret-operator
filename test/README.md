Notes:
- The directories `./framework` and `./testing` are copied from internal GitHub.
- The file `zz_environment.go` can be generated like this:
  ```bash
  gotpl test/templates/environment.tpl -f test/generate.json > test/zz_environment.go
  ```

