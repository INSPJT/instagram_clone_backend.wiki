# Backend CI/CD/Git Acions 정리

## Issues and Goals

- Backend가 갑자기 이슈가 생겨서 서버가 다운되면 누구든지 다시 배포하기 위해서 정리를 함.

- [CI/CD 관련 글 정리 #128](https://github.com/INSPJT/instagram_clone_backend/issues/128)

- EC2와 Actions이랑 설정하는 걸 참고하려면 돌파고님 블로그 참조해주세요!

## CI/CD 설명, Git Actions, build and deploy (배포 흐름)

- [Github Actions EC2 CI/CD 전체 단계 정리(돌파고 블로그)](https://blog.naver.com/adamdoha/222292023136)

- Github Actions 만드는 방법

1. new workflow를 누른다.

<div>
<img src="https://github.com/heonilp/study/blob/master/instagramside/pic/actionsmakes.PNG" width="40%"></img>
</div>

2. 빨간색 박스의 글 부분을 누르면 actions의 xml를 작성하는 곳이 생성된다.
<div>
<img src="https://github.com/heonilp/study/blob/master/instagramside/pic/actionsmakes2.PNG" width="40%"></img>
</div>

3. Actions xml 작성을 한다. 
- xml 이름 설정과, 작성, Maketplace, Documentation를 볼수 있다.
<div>
<img src="https://github.com/heonilp/study/blob/master/instagramside/pic/actionsmakes4.PNG" width="100%"></img>
</div>

4. 아래 경로에 저장이된다.
- [Actions xml 경로](https://github.com/INSPJT/instagram_clone_backend/tree/master/.github/workflows)

5. 다음 번 수정시에 pull, 머지하여서 해당 파일을 수정한다.  

## Backend Project에 3가지 Github Actions 존재

1. CI with Gradle(Spring Boot, Gradle build 동작 테스트 및 Codecov bot 테스트)

2. CI/CD (build and deploy, 도커 형태로 AWS EC2 배포)

3. Tag CI (Matser에 머지되면 릴리즈 Tag 생성)

## Actions Workflows

1. [CI with Gradle](https://github.com/INSPJT/instagram_clone_backend/actions/workflows/gradle.yml)

2. [CI/CD 배포](https://github.com/INSPJT/instagram_clone_backend/actions/workflows/cicd.yml)

3. [release-tag](https://github.com/INSPJT/instagram_clone_backend/actions/workflows/mastertag.yml)

## Actions 재배포하는 법, EC2 재시작시 대응

1. actions-runner 폴더 들어가서 run.sh 동작(백그라운드로 실행)

<div>
<img src="https://github.com/heonilp/study/blob/master/instagramside/pic/runner.png" width="100%"></img>
</div>

```
$ cd actions-runner
$ nohup run.sh & 
```

2. 최근 Actions CI/CD Re-run-jobs 실행

- 그림과 같이 Actions의 CI/CD를 클릭하고 최근에 배포된 걸 클릭합니다.
<div>
<img src="https://github.com/heonilp/study/blob/master/instagramside/pic/rerunjob1.PNG" width="100%"></img>
</div>

- CI/CD에 최근 배포된걸 오른쪽 상단의 Re-run-jobs를 실행합니다.
<div>
<img src="https://github.com/heonilp/study/blob/master/instagramside/pic/rerunjob2.PNG" width="100%"></img>
</div>

3. 만약 배포버전과 이미 돌고 있으면 Backend id 확인하고 stop 하고 삭제
```
Actions Backend 에러가 날경우에 다음과 같이 함. vault는 삭제하지말것
$ docker ps -a
$ docker stop [docker id]
$ docker rm [docker id]
```

4. Vault 연결 및 설정

- [Vault 설정 참고](https://github.com/INSPJT/instagram_clone_backend/wiki/Vault)

5. docker backend, vault 상태 확인
```
$ docker ps -a
```
6. 상태가 off 일때 재시작, docker restart [docker id]로 시작
```
$ docker ps -a
$ docker restart [docker id] 
```

## Actions xml 작성파일 및 설명

- 주석 설명 예정

- [workflows xml파일](https://github.com/INSPJT/instagram_clone_backend/tree/master/.github/workflows)

1. CI with Gradle.xml 설명
``` xml
name: CI with Gradle

on:
  push:
    branches: [ master, develop, release/** ]
  pull_request:
    branches: [ master, develop, release/** ]

jobs:
  build:
    name: Gradle Checks
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v2
    - name: Set up JDK 11
      uses: actions/setup-java@v1
      with:
        java-version: 11
    - name: Grant execute permission for gradlew
      run: chmod +x gradlew
    - name: Cache Gradle packages
      uses: actions/cache@v2
      with:
        path: |
          ~/.gradle/caches
          ~/.gradle/wrapper
        key: ${{ runner.os }}-gradle-${{ hashFiles('**/*.gradle*', '**/gradle-wrapper.properties') }}
        restore-keys: |
          ${{ runner.os }}-gradle
    - name: Build with Gradle
      run: ./gradlew build -x test

    - name: Test
      run: ./gradlew test testCoverage

    - name: Codecov
      uses: codecov/codecov-action@v1.2.1
      with:
        token: ${{ secrets.CODECOV_TOKEN }}
        file: ./build/reports/jacoco/test/jacocoTestReport.xml
```

- 다음과 같이 build를 하면서 다음과 같은 과정을 체크한다.
<div>
<img src="https://github.com/heonilp/study/blob/master/instagramside/pic/gradlecheck.PNG" width="50%"></img>
</div>

2. CI/CD 설명- 두가지 과정이 있습니다. 

- Dockerfile로 build부분에서 Docker build를 하고 deploy를 합니다. 관련되서 돌파고님 블로그 참조해주세요.

``` xml
name: CI/CD

on:
  push:
    branches: [ master ]
env:
  DOCKER_IMAGE: ghcr.io/inspjt/instagram_clone_backend
  VERSION: ${{ github.sha }}

jobs:
  build:
    name: DockerBuild
    runs-on: ubuntu-latest
    steps:
      - name: Check out source code
        uses: actions/checkout@v2
      - name: Set up docker buildx
        id: buildx
        uses: docker/setup-buildx-action@v1
      - name: Cache docker layers
        uses: actions/cache@v2
        with:
          path: /tmp/.buildx-cache
          key: ${{ runner.os }}-buildx-${{ env.VERSION }}
          restore-keys: |
            ${{ runner.os }}-buildx-
      - name: Login to ghcr
        uses: docker/login-action@v1
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.CR_PAT }}
      - name: Build and push
        id: docker_build
        uses: docker/build-push-action@v2
        with:
          builder: ${{ steps.buildx.outputs.name }}
          push: ${{ github.event_name != 'pull_request' }}
          tags: ${{ env.DOCKER_IMAGE }}:${{ env.VERSION }}

  deploy:
    needs: build
    name: Deploy
    runs-on: [ self-hosted, label-development ]
    steps:
      - name: Login to ghcr
        uses: docker/login-action@v1
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.CR_PAT }}
      - name: Docker run
        run: |
          docker ps -q --filter "name=insta" | grep -q . && docker stop insta && docker rm -fv insta
          docker run -itd -v /var/log:/var/log -p 8080:8080 --name insta -e profile=real --network host ${{ env.DOCKER_IMAGE }}:${{ env.VERSION }}
```
- 다음과 같이 Dockerbuild를 하면서 다음과 같은 과정을 체크한다.
<div>
<img src="https://github.com/heonilp/study/blob/master/instagramside/pic/DockerBuild.PNG" width="50%"></img>
</div>

- 다음과 같이  Deploy(EC2에 도커 배포)하기 위해 다음과 같은 과정을 체크한다.
<div>
<img src="https://github.com/heonilp/study/blob/master/instagramside/pic/Deploy.PNG" width="50%"></img>
</div>

3. mastertag.yml 설명

- [Tag CI 관련 설명 WIKI](https://github.com/INSPJT/instagram_clone_backend/wiki/Backend-Git-Flow-and-Tag-CI)

``` xml

# This is a basic workflow to help you get started with Actions

name: release-tag

# Controls when the action will run.
on:
  # Triggers the workflow on push or pull request events but only for the master branch
  push:
    branches: [ master ]

  # Allows you to run this workflow manually from the Actions tab
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v2
    - name: Bump version and push tag
      id: tag_version
      uses: mathieudutour/github-tag-action@v5.5
      with:
        github_token: ${{ secrets.GITHUB_TOKEN }}
    - name: Create a GitHub release
      uses: actions/create-release@v1
      env:
        GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
      with:
        tag_name: ${{ steps.tag_version.outputs.new_tag }}
        release_name: Master ${{ steps.tag_version.outputs.new_tag }}
        body: ${{ steps.tag_version.outputs.changelog }}
```

- 다음과 같이 Master에 머지되면 다음과 같은 과정을 체크하고 Tag를 남긴다.

<div>
<img src="https://github.com/heonilp/study/blob/master/instagramside/pic/tagbuild.PNG width="50%"></img>
</div>


## 참고
- [도커 관련 명령어 블로그 1](https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=foxrain93&logNo=220663874441)
- [도커 관련 명령어 블로그 2](https://velog.io/@wlsdud2194/-Docker-%EB%8F%84%EC%BB%A4-%EA%B8%B0%EB%B3%B8-%EB%AA%85%EB%A0%B9%EC%96%B4-%EB%AA%A8%EC%9D%8C)
- [돌파고 블로그](https://blog.naver.com/adamdoha/222243824999)
- [Git Actions EC2 CI/CD 전체 단계 세팅 정리(돌파고 블로그)](https://blog.naver.com/adamdoha/222292023136)