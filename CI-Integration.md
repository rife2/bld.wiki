`bld` works just as well on the command line as in CI.

## GitLab Pipeline

Here's an example  [GitLab](https://gitlab.org) pipeline to compile and test a `bld` project:

```yaml
image: openjdk:20

build:
  stage: build
  script: ./bld download compile
  cache:
    key: "$CI_COMMIT_REF_NAME"
    policy: push
    paths:
      - build
      - lib

test:
  stage: test
  script: ./bld test
  cache:
    key: "$CI_COMMIT_REF_NAME"
    policy: pull
    paths:
      - build
      - lib
```

## GitHub Workflow

Here's an example of a [GitHub](https://github.com/) workflow action to compile and test a `bld` project:

```yaml
name: bld-ci

on: [ push, pull_request, workflow_dispatch ]

jobs:
  build-bld-project:
    runs-on: ubuntu-latest

    strategy:
      matrix:
        java-version: [ 17, 20 ]

    steps:
      - name: Checkout source repository
        uses: actions/checkout@v3
        with:
          fetch-depth: 0

      - name: Set up JDK ${{ matrix.java-version }}
        uses: actions/setup-java@v3
        with:
          distribution: 'zulu'
          java-version: ${{ matrix.java-version }}

      - name: Grant execute permission for bld
        run: chmod +x bld

      - name: Download the dependencies
        run: ./bld download

      - name: Run tests with bld
        run: ./bld compile test
```

---

*Next learn more about [Kotlin Support](Kotlin-Support)