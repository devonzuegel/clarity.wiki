This page outlines the purpose of major tools in our stack and explains those choices.

**Table of Contents**

- [Testing](#testing)
  - [Jest](#jest) – test framework & runner
  - [Nightmare](#nightmare) – functional test utility

# Testing

## Jest

**Description**
- Runs our unit and functional tests
- [More info](https://facebook.github.io/jest/docs/getting-started.html)

**Usage**
- `yarn test` (single run)
- `yarn test:ci` (test, with CI set as environment)
- `yarn test:watch` (in-development testing, useful for TDD)

**Pros**
- great for TDD – fast interactive watch mode that automatically runs test files related to a change
- snapshot testing
- supported by Facebook and the React core team, so it will continue to improve
- assertion libraries and so on are "all in one package"
    - easy installation, setup, and configuration
    - by comparison, Mocha needs separate libraries for this stuff
    - but also allows for independent tooling, so not stuck in the Jest universe

**Cons**
- more opinionated than Mocha, but doesn't really hem you in

**Alternatives considered**

Mocha [(more info)](https://mochajs.org/)
- no support for Screenshot testing
- not great for TDD
- the switching cost is low – if we ever wanted to switch, it'd be fairly simple, as the syntax for Jest and Mocha are very similar

## Nightmare

**Description**
- Utility for performing functional tests in a headless browser
- [More info](nightmarejs.org)
- [Docs](https://github.com/segmentio/nightmare#api)

**Pros**

- minimal dependencies because it is Electron-based
- can treat the same as any other Jest tests
- tests can be written in Typescript
- support for screen-diff testing with its Snapshot utility
    - NOTE: this is different from Jest's Snapshot Testing tool

**Cons**

- the Electron browser renders things differently from more popular browsers
- no support for cross-browser testing
     - This would be a problem if Clarity had users, but right now it's just a hobby project so my happiness as a developer is more important

**Alternative considered: Nightwatch**

- initially used Nightwatch but later found Nightmare, which integrated much more nicely into the stack
- more dependencies (including running a mock browser as a background process) because Selenium-based
    - longer CI because [needed to download and start Selenium](https://github.com/devonzuegel/clarity/commit/f46ff4d465d37fba0d71980835da479e9c576923#diff-29944324a3cbf9f4bd0162dfe3975d88L12)
- written in JS rather than TS
- had to [run separately](https://github.com/devonzuegel/clarity/commit/f46ff4d465d37fba0d71980835da479e9c576923#diff-89164ac61537263ece9b2b8d85813edcL40) from the rest of the tests
- the major advantage of this over Nightmare was that it supports cross-browser testing