# Appcircle Android Unit Tests

This step runs the unit tests of the project. Test results will be included in the artifacts archive.

Required Input Variables
- `$AC_REPOSITORY_DIR`: Specifies the cloned repository path
- `$AC_MODULE`: Specifies the project module for build
- `$AC_VARIANTS`: Specifies build variants

Optional Input Variables
- `$AC_PROJECT_PATH`: Specifies the project path. Defaults to `./`

Output Variables
- `$AC_TEST_RESULT_PATH`: The directory where your Junit XML report will be written to

## Running tests

Unit tests use RSpec and the Ruby standard library only (no Gemfile or Bundler).

```bash
gem install rspec
ruby test/test_main.rb
```

The run prints one line per test and a line coverage report for `main.rb` at the end. Tests never run Gradle, never use the network, and only write inside a temporary directory.
