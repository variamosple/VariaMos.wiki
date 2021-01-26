VariaMos uses vue-test-utils, vue-jest, Cypress, and OWASP ZAP for testing.

- **vue-test-utils:** VariaMos uses vue-test-utils v2. It is the official testing utility library for Vue.js. The official documentation can be found: [here](https://vue-test-utils.vuejs.org/v2/guide/introduction.html).
- **Jest:** VariaMos also uses vue-jest v5. Jest is a JavaScript testing framework designed to ensure correctness of any JavaScript codebase. The official documentation can be found: [here](https://jestjs.io/).
- **Cypress:** VariaMos uses Cypress v6.1 for end-to-end testing. Cypress is a JavaScript-based end-to-end testing framework. The official documentation can be found: [here](https://www.cypress.io/).
- **OWASP ZAP:** VariaMos uses OWASP ZAP for security testing. OWASP ZAP is a free, open-source penetration testing tool being maintained under the umbrella of the Open Web Application Security Project (OWASP). OWASP ZAP is designed specifically for testing web applications and is both flexible and extensible. The official documentation can be found: [here](https://github.com/marketplace/actions/owasp-zap-full-scan).

## Unit Tests

- Unit tests are located in _tests/unit/_ directory.
- To create a new unit test, you just need to create a file inside the _tests/unit/_ directory. More info about how to create a new test can be found [here](https://vue-test-utils.vuejs.org/v2/guide/introduction.html).
- An example of a unit test can be found in the next file _tests/unit/config.spec.ts_.

### Running Unit Tests

Running unit tests is a very easy task. You just need to execute the `npm run test:unit` command from the command line.

## End-to-end Tests

- End-to-end tests are located in _cypress/integration/_ directory.
- To create a new end-to-end test, you just need to create a file inside the _cypress/integration/_ directory. More info about how to create a new test can be found [here](https://docs.cypress.io/guides/getting-started/writing-your-first-test.html).
- An example of a end-to-end test can be found in the next file _cypress/integration/feature_model_spec.ts_.

### Running end-to-end Tests

Running end-to-end tests requires to execute the `npm run cypress:open` command from the command line. Then, you should make a click in the end-to-end test that you want to execute.

## Additional Tests

VariaMos also defines security tests. In this case, VariaMos uses [OWASP ZAP Full Scan - GitHub action](https://github.com/marketplace/actions/owasp-zap-full-scan), in order to execute a set of Dynamic Application Security Tests (DAST).

These tests are currently disabled ([check source file](https://github.com/VariaMosORG/VariaMos/blob/main/.github/workflows/security_tests.yml.disabled)), but once we define a continuous delivery and deployment process, we will active them.
