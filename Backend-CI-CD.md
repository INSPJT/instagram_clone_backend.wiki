# Backend CI/CD/Git Acions 정리

## Issues and Goals

- [CI/CD 관련 글 정리 #128](https://github.com/INSPJT/instagram_clone_backend/issues/128)

## Git Actions 관련


## Backend Project에 3가지 Github Actions 존재

1. CI with Gradle(Spring Boot, Gradle build 동작 테스트 및 Codecov bot 테스트)

2. CI/CD (build and deploy, 도커 형태로 AWS EC2 배포)

3. Tag CI (Matser에 머지되면 릴리즈 Tag 생성)

## CI/CD build and deploy (배포 흐름)

## Actions Workflows

1. [CI with Gradle](https://github.com/INSPJT/instagram_clone_backend/actions/workflows/gradle.yml)

2. [CI/CD 배포](https://github.com/INSPJT/instagram_clone_backend/actions/workflows/cicd.yml)

3. [release-tag](https://github.com/INSPJT/instagram_clone_backend/actions/workflows/mastertag.yml)

## Actions 재배포하는 법, EC2 재시작시


- [Vault 설정 참고](https://github.com/INSPJT/instagram_clone_backend/wiki/Vault)

## Actions xml 작성파일 및 설명

- [workflows xml파일](https://github.com/INSPJT/instagram_clone_backend/tree/master/.github/workflows)



## 참고