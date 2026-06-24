`bld` works just as well on the command line as in CI.

## GitLab Pipeline

Here's an example [GitLab](https://gitlab.org) pipeline to compile and test a `bld` project:

```yaml
image: openjdk:17

stages:
    - test

cache:
  key: "$CI_COMMIT_SHA"  # unique per commit
  paths:
        - lib/
  policy: pull-push

test:
  stage: test
  script:
        - |
          if [ -d "lib" ] && [ "$(ls -A lib 2>/dev/null)" ]; then
            echo "lib restored from cache, skipping download"
          else
            ./bld download
          fi
        - ./bld clean compile
        - ./bld test
```

To implement dependencies caching, make sure that:

* The cache key is changed to: `"${CI_JOB_IMAGE}-lib"`
* `autoDownloadPurge=true` is set in the project's build file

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

      - name: Download the dependencies
        run: ./bld download

      - name: Run tests with bld
        run: ./bld compile test
```

To implement dependencies caching, make sure that `autoDownloadPurge=true` is set in the project's build file,
and replace the workflow download step with:

```yaml
      - name: Cache bld dependencies
        id: cache-bld
        uses: actions/cache@v5
        with:
          path: lib
          key: ${{ runner.os }}-bld-java${{ matrix.java-version}}-lib
          restore-keys: ${{ runner.os }}-bld-java${{ matrix.java-version}}-lib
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
    - run:
        name: Download the dependencies
        command: ./bld download
    - run:
        name: Compile with bld
        command: ./bld clean compile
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
To implement dependencies caching, make sure that `autoDownloadPurge=true` is set in the project's build file,
and replace the workflow download and compile steps with:


```yaml
    - restore_cache:
        key: bld-deps-{{ arch }}-{{ .Environment.CIRCLE_JOB }}
    - run:
        name: Compile with bld
        command: ./bld clean compile
    - save_cache:
        key: bld-deps-{{ arch }}-{{ .Environment.CIRCLE_JOB }}
        paths:
          - lib
```

## Bitbucket Pipeline

Here's an example [Bitbucket](https://bitbucket.org/) pipeline to compile and test a bld project:

```yaml
image: openjdk:17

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