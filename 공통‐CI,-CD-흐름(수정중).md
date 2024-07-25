## 목차

1. [개요](#개요)
2. [백엔드 CI 흐름](#백엔드-CI-흐름)
3. [프론트엔드 CI 흐름](#프론트엔드-CI-흐름)
4. [백엔드 CD 흐름](#백엔드-CD-흐름)
5. [프론트엔드 CD 흐름](#프론트엔드-CD-흐름)

<br>

## 개요

<p align="center"><img src = https://github.com/user-attachments/assets/02edb47f-0945-4fcd-aa97-878fde1789b7></p>

<br>

## 백엔드 CI 흐름

Github Actions 를 사용하여 지속적 통합을 수행한다.

다른 CI 도구들과 달리 깃허브에서 제공하는 서버를 통해 관리되고, 깃허브를 이용하여 형상 관리를 하기 때문에 접근성이 용이하여 선택했다.

<br>

### CI 과정

1. `develop` 브랜치에서 `backend` 및 하위 경로에 대한 pull request 가 열렸을 때 동작한다.
   * 해당 pull request 의 상태가 `opened`, `synchronize`, `reopened` 일 때 동작한다.
2. 최신 상태의 코드를 가져온다.
3. 필요한 자바 버전과 gradle 패키지를 가져온다.
4. gradle 테스트를 수행하고 결과를 반환한다.

<br>

### CI 설정

```yml
# .github/workflows/backend-ci.yml

name: Backend CI

on:
  pull_request:
    branches:
      - 'develop'
    paths: ['backend/**']
    types:
      - opened
      - synchronize
      - reopened

defaults:
  run:
    working-directory: backend

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Repository checkout
        uses: actions/checkout@v4

      - name: Setup java 17
        uses: actions/setup-java@v3
        with:
          java-version: 17
          distribution: 'zulu'

      - name: Cache gradle packages
        uses: actions/cache@v3
        with:
          path: |
            ~/.gradle/caches
            ~/.gradle/wrapper
          key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}
          restore-keys: |
            ${{ runner.os }}-gradle-

      - name: Assign grant gradlew
        run: chmod +x gradlew

      - name: Test with gradle
        run: ./gradlew --info test

      - name: Publish test results
        uses: EnricoMi/publish-unit-test-result-action@v2
        if: always()
        with:
          files: '**/build/test-results/test/TEST-*.xml'

      - name: Publish test report
        uses: mikepenz/action-junit-report@v4
        if: always()
        with:
          report_paths: '**/build/test-results/test/TEST-*.xml'
```

<br>

## 프론트엔드 CI 흐름

<br>

### CI 과정

1. `develop` 브랜치에서 `frontend` 및 하위 경로에 대한 pull request 가 열렸을 때 동작한다.
   * 해당 pull request 의 상태가 `opened`, `synchronize`, `reopened` 일 때 동작한다.
2. 최신 상태의 코드를 가져온다.
3. 필요한 Node.js 버전과 패키지를 가져온다.
4. npm 테스트를 수행하고 결과를 반환한다.

<br>

### CI 설정

```
name: Frontend CI

on:
  pull_request:
    branches:
      - 'develop'
    paths: ['frontend/**']
    types:
      - opened
      - synchronize
      - reopened

defaults:
  run:
    working-directory: frontend

jobs:
  build:
    timeout-minutes: 10
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [20.x]

    steps:
      # 해당 저장소의 코드를 가져온다
      - name: Checkout
        uses: actions/checkout@v4

      # 노드 설치
      - name: Install Nodejs
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}

      # 패키지 설치
      - name: Install dependencies
        run: npm ci

      # 테스트
      - name: Run tests
        run: npm test
```
<br>

## 백엔드 CD 흐름

<br>

### CD 과정

1. `Main` 브랜치에 push 되었을 때 동작한다.
    * 현재 `be_deploy` 브랜치에서 임시 동작한다.
2. Github 에서 발생한 Hook 을 AWS CodePipeline 이 감지한다.
3. AWS CodeBuild 를 통해 해당 브랜치에 push 된 최신 코드를 빌드한다.
4. 빌드된 파일들을 AWS S3 에 보관한다.
5. AWS CodePipeline 이 이를 감지해 AWS CodeDeploy 를 호출한다.
6. AWS CodeDeploy 에 의해 AWS EC2 로 빌드된 파일이 옮겨 배포된다.

<br>

## 프론트엔드 CD 흐름

### CD 과정

1. `Main` 브랜치에 push 되었을 때 동작한다.
    * 현재 `test_deploy` 브랜치에서 임시 동작한다.
2. Github 에서 발생한 Hook 을 AWS CodePipeline 이 감지한다.
3. AWS CodeBuild 를 통해 해당 브랜치에 push 된 최신 코드를 빌드한다.
4. 빌드된 파일들을 AWS S3 에 보관한다.
5. 빌드된 파일을 cloudfront 에 연결되어 있는 S3 버킷으로 옮겨준다.
6. AWS Lambda 를 통해 cloudfront 에 invalid cache 를 적용한다.