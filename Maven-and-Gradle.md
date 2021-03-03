### Maven과 Gradle공통점

- Open Source Software

- Spring Boot 개발 시의 라이브러리 관리해주는 도구

- 네트워크를 통해 연관된 모든 라이브러리의 자동 최신화 가능

  

### Maven

> #### Life Cycle
>
> - Clean : 이전 빌드에서 생성된 파일들을 삭제하는 단계
> - Validate : 프로젝트가 올바른지 확인학고 필요한 모든 정보를 사용할 수 있는 지 확인하는 단계
> - Compile : 프로젝트의 소스코드를 컴파일하는 단계
> - Test : 유닛(단위) 테스트를 수행하는 단계(테스트 실패시 빌드 실패로 처리, 스킵 가능)
> - Package : 실제 컴파일된 소스 코드와 리소스들을 jar등의 배포를 위한 패키지로 만드는 단계
> - Verify : 통합테스트 결과에 대한 검사를 실행하여 품질 기준을 충족하는지 확인하는 단계
> - Install : 패키지를 로컬 저장소에 설치하는 단계
> - Site : 프로젝트 문서를 생성하는 단계
> - Deploy : 만들어진 Package를 원격 저장소에 release하는 단계



- Apache사에서 Ant의 대안으로 개발
- pom.xml을 통해 진행된다.(Project Object Model)
- 프로젝트정보, 빌드 설정, 빌드 환경 등으로 이루어져있다.

### Gradle

- Groovy script언어 기반 but Java도 사용 가능
- Android Studio 공식 빌드 시스템
- 스크립트언어라 조건문 등의 로직 구현 가능
- Maven과 마찬가지로 라이브러리, 프로젝트 관리를 할 수 있다.



### Maven과 Gradle차별점

> Gradle이 더 좋은 평가를 받는 기준하에 작성

1. #### Maven의 xml문은 설정 내용이 길어지고 가독성이 떨어짐.

2. 의존관계가 복잡해지면 더더욱 Maven이 복잡해짐

3. Maven은 상속관계가 상당히 얽혀있음

4. Gradle은 동적인 빌드의 경우 직접 코드를 작성하거나 플러그인 호출함

5. #### Gradle이 Maven보다 속도가 훨씬 빠르다.