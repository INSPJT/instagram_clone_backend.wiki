# Backend CI/CD/Github Actions 정리

## Issues and Goals

- 갑자기 이슈가 생겨서 서버가 다운되면 누구든지 다시 배포하기 위해서 정리를 함.

- [CI/CD 관련 글 정리 #128](https://github.com/INSPJT/instagram_clone_backend/issues/128)


## CI/CD 설명

CI/CD는 약어로, 몇 가지의 다른 의미를 가지고 있습니다. CI/CD의 "CI"는 개발자를 위한 자동화 프로세스인 지속적인 통합(Continuous Integration)을 의미합니다. CI를 성공적으로 구현할 경우 애플리케이션에 대한 새로운 코드 변경 사항이 정기적으로 빌드 및 테스트되어 공유 리포지토리에 통합되므로 여러 명의 개발자가 동시에 애플리케이션 개발과 관련된 코드 작업을 할 경우 서로 충돌할 수 있는 문제를 해결할 수 있습니다.

CI/CD의 "CD"는 지속적인 서비스 제공(Continuous Delivery) 및/또는 지속적인 배포(Continuous Deployment)를 의미하며 이 두 용어는 상호 교환적으로 사용됩니다. 두 가지 의미 모두 파이프라인의 추가 단계에 대한 자동화를 뜻하지만 때로는 얼마나 많은 자동화가 이루어지고 있는지를 설명하기 위해 별도로 사용되기도 합니다.

지속적인 제공이란 개발자들이 애플리케이션에 적용한 변경 사항이 버그 테스트를 거쳐 리포지토리(예: GitHub 또는 컨테이너 레지스트리)에 자동으로 업로드되는 것을 뜻하며, 운영팀은 이 리포지토리에서 애플리케이션을 실시간 프로덕션 환경으로 배포할 수 있습니다. 이는 개발팀과 비즈니스팀 간의 가시성과 커뮤니케이션 부족 문제를 해결해 줍니다. 지속적인 제공은 최소한의 노력으로 새로운 코드를 배포하는 것을 목표로 합니다.

지속적인 배포(또 다른 의미의 "CD": Continuous Deployment)란 개발자의 변경 사항을 리포지토리에서 고객이 사용 가능한 프로덕션 환경까지 자동으로 릴리스하는 것을 의미합니다. 이는 애플리케이션 제공 속도를 저해하는 수동 프로세스로 인한 운영팀의 프로세스 과부하 문제를 해결합니다. 지속적인 배포는 파이프라인의 다음 단계를 자동화함으로써 지속적인 제공이 가진 장점을 활용합니다.


## AWS EC2와 Github Actions이랑 설정 과정, Actions xml설정과정

- EC2와 Actions이랑 설정하는 걸 참고하려면 돌파고님 블로그 참조해주세요!
- [Github Actions EC2 CI/CD 설명, 설정 정리(돌파고 블로그)](https://blog.naver.com/adamdoha/222292023136)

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

## Backend Project 3가지 Github Actions 역할 설명

1. CI with Gradle(Spring Boot, Gradle build 동작 테스트 및 Codecov bot 테스트)

2. CI/CD (build and deploy, 도커 형태로 AWS EC2 배포)

3. Tag CI (Matser에 머지되면 릴리즈 Tag 생성)

## Backend Project Actions Workflows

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

- 다음과 같이  Deploy(EC2에 도커 배포)하기 위해 다음과 같은 과정을 체크한다. 중요한 것은 runner가 ec2에 실행되야 동작을 합니다.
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
<img src="https://github.com/heonilp/study/blob/master/instagramside/pic/tagbuild.PNG" width="50%"></img>
</div>

## 참고
- [도커 관련 명령어 블로그 1](https://m.blog.naver.com/PostView.naver?isHttpsRedirect=true&blogId=foxrain93&logNo=220663874441)
- [도커 관련 명령어 블로그 2](https://velog.io/@wlsdud2194/-Docker-%EB%8F%84%EC%BB%A4-%EA%B8%B0%EB%B3%B8-%EB%AA%85%EB%A0%B9%EC%96%B4-%EB%AA%A8%EC%9D%8C)
- [돌파고 블로그](https://blog.naver.com/adamdoha/222243824999)
- [Git Actions EC2 CI/CD 전체 단계 세팅 정리(돌파고 블로그)](https://blog.naver.com/adamdoha/222292023136)