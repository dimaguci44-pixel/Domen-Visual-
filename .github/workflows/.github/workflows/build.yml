name: build
on: [push, workflow_dispatch]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 21
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: 8.10.2
      - run: unzip -q 'DOMEN-VISUALS-github (1).zip' -d project
      - run: gradle -p project build --stacktrace
      - uses: actions/upload-artifact@v4
        with:
          name: DOMEN-VISUALS
          path: project/build/libs/DOMEN-VISUALS.jar
          if-no-files-found: error
