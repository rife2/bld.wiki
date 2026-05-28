`bld` works just as well on the command line as in CI.

## GitLab Pipeline

Here's an example [GitLab](https://gitlab.org) pipeline to compile and test a `bld` project:

```yaml
image: openjdk:17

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

To cache dependencies, use:

```yml
      - name: Cache bld dependencies
        id: cache-bld
        uses: actions/cache@v5
        with:
          path: lib
          key: ${{ runner.os }}-bld-${{ hashFiles('lib/bld/bld-wrapper.properties') }}
          restore-keys: |
            ${{ runner.os }}-bld-

      - name: Check for bld cache
        id: check-cache
        shell: bash
        run: |
          if [ -f "lib/bld/bld.cache" ]; then
            echo "cache_exists=true" >> $GITHUB_OUTPUT
          else
            echo "cache_exists=false" >> $GITHUB_OUTPUT
          fi

      - name: Download dependencies
        if: steps.check-cache.outputs.cache_exists == 'false'
        run: ./bld download purge

      - name: Update dependencies  
        if: steps.check-cache.outputs.cache_exists == 'true'
        run: ./bld updates
```

## CircleCI Pipeline

Here's an example [CircleCI](https://circleci.com/) pipeline to compile and test a bld project:

```yaml
version: 2
defaults: &defaults
  working_directory: ~/repo
  environment:
    TERM: dumb

defaults_bld: &defaults_bld
  steps:
    - checkout
    - run:
        name: Download the dependencies
        command: ./bld download
    - run:
        name: Run tests with bld
        command: ./bld compile test

jobs:
  bld_jdk25:
    <<: *defaults

    docker:
      - image: cimg/openjdk:25.0

    <<: *defaults_bld

  bld_jdk17:
    <<: *defaults

    docker:
      - image: cimg/openjdk:17.0

    <<: *defaults_bld

workflows:
  version: 2
  bld:
    jobs:
      - bld_jdk17
      - bld_jdk25
```

To catch dependencies, use:

```yml
      - restore_cache:
          name: Restore bld dependencies
          keys:
            - bld-deps-{{ arch }}-{{ checksum "lib/bld/bld-wrapper.properties" }}
            - bld-deps-{{ arch }}-
      - run:
          name: Download dependencies
          command: |
            if [ ! -f "lib/bld/bld.cache" ]; then
              echo "No cache found - downloading dependencies"
              ./bld download purge
            else
              echo "Cache found -> skipping download"
            fi
      - run:
          name: Update dependencies
          command: |
            if [ -f "lib/bld/bld.cache" ]; then
              echo "Cache found - running updates"
              ./bld updates
            else
              echo "No cache -> skipping updates"
            fi
      - save_cache:
          name: Save bld dependencies
          key: bld-deps-{{ arch }}-{{ checksum "lib/bld/bld-wrapper.properties" }}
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
          - ./bld compile
          - ./bld test
```

---

*Next learn more about [Publishing](Publishing)*