The Console E2E tests use Selenium/WebDriver via Protractor. These tests run against the Console UI by loading it into a Chrome browser and driving the browser as if a user was interacting with the application.

These tests can be run against a development environment and also a deployed Console environment.

> Note that these tests are destructive - they will remove endpoints from the Console and register new ones, in order to test the various user and registration workflows.

You will need the `stratos-ui` git repository cloned on the machine where you want to run the tests. You will need `nodejs` to be installed on this machine as well.

From the tools folder, fetch the required node modules with:

    npm install

The source for the e2e tests is in the `e2e` folder. The supporting files for running the tests are in the `tools` folder.

You will need to modify the test configuration file before you run the tests.

Open the file `tools/protractor.conf.js`. Find the `params` sections under `exports.config = {` and change:

- `host` and `port` to reference your console deployment
- `credentials`
  - change the `admin` credentials to those of a console admin user for your console deployment
  - change the `user` credentials to those of a console developer user for your console deployment
- `cnsi`
  - modify these sections to configure two HCF instances and one HCE instance that can be used by the tests
- `github`
  - update `valid` with the token for a valid GitHub PAT token to use for testing
  - update `invalid` with the token for an invalid GitHub PAT token to use for testing

Save the file with your changes.

To run the tests, from the tools folder, run:

    npm run e2e

This will run the tests and you will see an instance of chrome open and run.

These tests can be integrated into a Concourse pipeline. If you are doing this, then you should use the "headless-e2e" target to run the tests, i.e.

    npm run headless-e2e

Details for the Console CI Concourse pipeline can be found here:

https://github.com/hpcloud/stratos-deploy/tree/master/ci