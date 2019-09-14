# Wrap up before October:

- #66
- #60 
- #32

# Ideas:

- Support for Java 13
  - As no production language features were introduced, most likely we don't need to touch the ASM dependency, and the goal is to simply try Scott with Java 13 and update the documentation and the existing Java 11 based test suite to work with Java 13.
  - Tasks:
    - Test Scott on Java 13 by updating the following modules to work with Java 13:
      - Java 11 + JUnit 5 test project
      - Java 11 + JUnit 5 example project
    - Update the Docs
    - In case it's needed, update ASM dependencies
  - Related: [commit for Java 11 support](https://github.com/dodie/scott/commit/722d2ca18e3d26b0b9d25285e8c6eaea0af0bfac)
- Support Text Blocks preview feature
  - Depends on the Support for Java 13
  - Update the JUnit 5 based projects with tests for the [Text Blocks](https://openjdk.java.net/jeps/355) feature
- Support Switch Expressions preview feature
  - Depends on the Support for Java 13
  - Update the JUnit 5 based projects with tests for the [Switch Expressions](https://openjdk.java.net/jeps/354) feature
- Docker-based test projects
  - The core Scott test suite, based on JUnit4 is designed to work with Java 8+. However, the JUnit5 based test suites test integration against the latest Java versions, thus a bit pain to work with. Would be good to introduce a Docker-based integration test environment.
  - Might be interesting: https://github.com/GoogleContainerTools/jib
- Rebrand #55 for Kotlin, maybe create a few more with Scala, Clojure, Groovy...
- #21
- #43
- #78