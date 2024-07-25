## 목차

1. [개요](#개요)
2. [백엔드 CI 흐름](#백엔드-CI-흐름)
3. [프론트엔드 CI 흐름](#프론트엔드-CI-흐름)
4. [백엔드 CD 흐름](#백엔드-CD-흐름)
5. [프론트엔드 CD 흐름](#프론트엔드-CD-흐름)

<br>

## 개요

<br>

<p align="center"><img src = https://github.com/user-attachments/assets/02edb47f-0945-4fcd-aa97-878fde1789b7 width="70%" height="70%"></p>

<br>

## 백엔드 CI 흐름

`Github Actions`를 사용하여 지속적 통합(CI)을 수행한다.

- 다른 CI 도구들과 달리 깃허브에서 제공하는 자체 서버를 통해 관리 <br>
- 우리의 코드는 깃허브로 형상 관리를 진행하기 때문에 위와 같은 방식에서 접근성의 이점을 취할 수 있다고 생각하여 선택

<br>

### CI 과정

1. `develop` 브랜치 중 `backend` 패키지 하위 경로에 해당하는 pull request 가 열렸을 때 동작한다.

   * 동작하는 pull request 상태
      - `opened`
      - `synchronize`
      - `reopened`
2. 해당 저장소의 코드를 가져온다.
3. 필요한 자바 버전(17)과 gradle 패키지를 설치하고 필요한 권한을 부여한다.
4. gradle 테스트를 수행하고 결과를 게시한다.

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

### CI 과정

1. `develop` 브랜치 중 `frontend` 패키지 하위 경로에 해당하는 pull request 가 열렸을 때 동작한다.

   * 동작하는 pull request 상태
      - `opened`
      - `synchronize`
      - `reopened`
2. 해당 저장소의 코드를 가져온다.
3. 필요한 Node.js 버전(20.x)과 패키지를 설치한다.
4. npm 테스트를 수행한다.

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

### 스토리북 배포 자동화 구성
```
name: Frontend Storybook Deploy
on:
  pull_request:
    branches:
      - 'develop'
    paths: ['frontend/**/*.stories.ts', 'frontend/**/*.stories.tsx']

defaults:
  run:
    working-directory: frontend

jobs:
  chromatic:
    timeout-minutes: 10
    runs-on: ubuntu-latest

    strategy:
      matrix:
        node-version: [20.x]

    steps:
      # 해당 저장소의 코드를 가져온다
      - name: Checkout
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      # 노드 설치
      - name: Install Nodejs
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}

      - name: Install dependencies
        run: npm ci

      # 스토리북 배포
      - name: Run Chromatic
        uses: chromaui/action@latest
        with:
          workingDir: frontend
          projectToken: ${{ secrets.STORY_BOOK_TOKEN }}
```
<br>

storybook 코드 변경 시 자동으로 배포하여 리뷰 시 최신 스토리북을 보며 컴포넌트 단위로 확인

<br>

## 백엔드 CD 흐름

<p align="center"><img src = https://github.com/user-attachments/assets/19cefacd-e324-4e70-b0f2-e1d61eb29feb width="50%" height="50%"></p>

### CD 과정

1. `Main` 브랜치에 push 되었을 때 동작한다.
    * 현재 `be_dev_deploy` 브랜치에서 임시 동작한다.
2. Github 에서 발생한 Hook 을 AWS CodePipeline 이 감지한다.
3. AWS CodeBuild 를 통해 해당 브랜치에 push 된 최신 코드를 빌드한다.
4. 빌드된 파일들을 AWS S3 에 저장한다.
5. AWS CodePipeline 해당 작업을 감지하고 AWS CodeDeploy 를 호출한다.
6. AWS CodeDeploy 에 의해 AWS EC2 로 빌드 파일이 이동하고, 배포된다.

<br>

## 프론트엔드 CD 흐름

### CD 과정

1. `Main` 브랜치에 push 되었을 때 동작한다.
    * 현재 `test_deploy` 브랜치에서 임시 동작한다.
2. Github 에서 발생한 Hook 을 AWS CodePipeline 이 감지한다.
3. AWS CodeBuild 를 통해 해당 브랜치에 push 된 최신 코드를 빌드한다.
4. 빌드된 파일들을 AWS S3 에 저장한다.
5. 빌드된 파일을 cloudfront 에 연결되어 있는 S3 버킷으로 이동시킨다.
6. AWS Lambda 를 호출하여 cloudfront 에 invalid cache 를 적용한다.