# Backend Git Flow and Tag CI

## Issues and Goals

- [배포 시 Master 태그 관리 #95](https://github.com/INSPJT/instagram_clone_backend/issues/95)
- [Backend CI/CD 참고(xml작성)](https://github.com/INSPJT/instagram_clone_backend/wiki/Backend-CI-CD)
## Tag CI(자동화)
- Tag 자동화는 Git Actions 이용해서 가능합니다. Actions -> New workflow 클릭하고 yml 파일 작성
- [mastertag xml 작성](https://github.com/INSPJT/instagram_clone_backend/blob/master/.github/workflows/mastertag.yml)
- [관련 Actions 보기](https://github.com/INSPJT/instagram_clone_backend/actions/workflows/mastertag.yml)

## Backend team - 커밋 메시지 관련 Backend Message Role
- [Backend Message Role](https://github.com/INSPJT/instagram_clone_backend/wiki/Commit-Message-Rule)

## 릴리즈 태그 버전 올리는 문서, 테스트 및 관련 Backend 패치노트
- [how-does-it-work 문서 자료](https://semantic-release.gitbook.io/semantic-release/#how-does-it-work)
- [커밋 메세지로 feat: 추가하니까 마이너 버전 올라간거 확인](https://github.com/INSPJT/instagram_clone_backend/releases/tag/v0.1.0)
- [해당 커밋메시지만 맞으면 정리됨, 추가 확인 패치노트](https://github.com/INSPJT/instagram_clone_backend/releases/tag/v0.2.0)

## 개발 단계

1)알파 디벨롭

2)베타 릴리즈

3)프로덕트(배포) 마스터


![image](https://github.com/heonilp/study/blob/master/instagramside/pic/gitflow_inst_01.png?raw=true)

그림 깨질시 링크
https://github.com/heonilp/study/blob/master/instagramside/pic/gitflow_inst_01.png

## 대략적 git flow 순서
1. 개발 :  develop branch를 base로 작업별로 feature branch를 생성하고, 해당 branch에서 관련 작업을 진행 
2. 작업 완료 후 이를 develop branch에 PR merge, 그다음 또다시 develop branch를 base로 하여 release branch를 생성하고 이 branch에서 배포에 필요한 문서 작업 혹은 버그 수정.
3. 핫픽스 있을 때 master와 develop branch는 싱크를 맞춰야되니 수동으로 함
4. release 준비가 완료된 뒤에 해당 branch를 각각 master와 develop branch에 merge.
5.  release branch를 마스터에 merge되면 (마스터 코드가 변경되면 ) 자동으로 master branch로 태그(버전)남김(CI 이용)
6.  release branch 삭제(CI 이용?)
7.  tag 남긴 master 버전으로 도커 배포(CI/CD)

- merge 시에는 모두 Pull Request를 통해서 code review를 받고 진행


## 참고
-1단계 Production 버전 관리 방법 실습
github action 배포할때 tag 참고

1. github action 태그 ci 날짜로 남기는 법 예제

https://stackoverflow.com/questions/60963759/use-github-actions-to-create-a-tag-but-not-a-release

https://github.com/tvdias/github-tagger

2. github action 태그 ci 버전으로 남기는 법 예제

https://github.com/marketplace/actions/github-tag

3. 제대로 남겨지나 github action ci 실습 - tag 성공시 버전으로 남겨짐 

https://colorscripter.com/s/E0cHmIt

4. 하지만, build실패시 tag가 따로 돌아서 실패해도 tag가 남겨지기 때문에 build에 넣어야함 

5. 어차피 생각해보니까 따라 ci하는거라서 master 코드가 머지될시(코드가 변경)되니까 그냥 따로 tag ci를 두면되니까 3번로직으로하면 가능하겠네요.. 

https://colorscripter.com/s/3xWVm1D

5. PR해서 머지된 브랜치 삭제 참고자료(CI 이용)

https://bitlog.tistory.com/94

https://github.com/marketplace/actions/close-pull

https://github.com/marketplace/actions/delete-multiple-branches


2단계 깃플로우 전략 참고자료

참고자료(뱅크샐러드) : https://blog.banksalad.com/tech/become-an-organization-that-deploys-1000-times-a-day/

참고자료(goodgid) : https://goodgid.github.io/Git-Flow/
