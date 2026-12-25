`bld` works just as well on the command line as in CI.

In CI you'll want to keep the `lib` directory between runs. Set
`autoDownloadPurge = true;` in your build file, and `bld` then downloads and
purges only when the dependencies you declare have changed, so a restored `lib`
directory is used as it is on every other run.

## GitLab Pipeline

Here's an example [GitLab](https://gitlab.org) pipeline to compile and test a `bld` project:

```yaml
image: eclipse-temurin:17

stages:
  - test

cache:
  key: "$CI_JOB_IMAGE-lib"
  paths:
    - lib/

test:
  stage: test
  script:
    - ./bld clean compile test
```

The cache key names the image rather than the commit, so that the `lib`
directory is restored on the next commit instead of being downloaded again.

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
        java-version: [ 17, 25 ]

    steps:
      - name: Checkout source repository
        uses: actions/checkout@v6
        with:
          fetch-depth: 0

      - name: Set up JDK ${{ matrix.java-version }}
        uses: actions/setup-java@v5
        with:
          distribution: 'zulu'
          java-version: ${{ matrix.java-version }}

      - name: Grant execute permission for bld
        run: chmod +x bld

      - name: Cache bld dependencies
        uses: actions/cache@v5
        with:
          path: lib
          key: ${{ runner.os }}-bld-java${{ matrix.java-version }}-lib
          key: ${{ runner.os }}-bld-java${{ matrix.java-version }}-lib-${{ hashFiles('lib/bld/bld-wrapper.properties') }}

      - name: Run tests with bld
        run: ./bld compile test
```

## CircleCI Pipeline

Here's an example [CircleCI](https://circleci.com/) pipeline to compile and test a bld project:

```yaml
version: 2.1

defaults: &defaults
  working_directory: ~/repo
  environment:
    TERM: dumb
  steps:
    - checkout
    - restore_cache:
        key: bld-lib-{{ arch }}-{{ .Environment.CIRCLE_JOB }}-{{ checksum "lib/bld/bld-wrapper.properties" }}
    - run:
        name: Compile with bld
        command: ./bld clean compile
    - save_cache:
        key: bld-lib-{{ arch }}-{{ .Environment.CIRCLE_JOB }}-{{ checksum "lib/bld/bld-wrapper.properties" }}
        paths:
          - lib
    - run:
        name: Run tests with bld
        command: ./bld test

jobs:
  bld_jdk25:
    <<: *defaults
    docker:
      - image: cimg/openjdk:25.0

  bld_jdk17:
    <<: *defaults
    docker:
      - image: cimg/openjdk:17.0

workflows:
  version: 2.1
  bld:
    jobs:
      - bld_jdk17
      - bld_jdk25
```

## Bitbucket Pipeline

Here's an example [Bitbucket](https://bitbucket.org/) pipeline to compile and test a bld project:

```yaml
image: eclipse-temurin:17

pipelines:
  default:
    - step:
        name: Test with bld
        script:
          - ./bld download
          - ./bld clean compile
          - ./bld test
```

---

*Next learn more about [Publishing](Publishing)*