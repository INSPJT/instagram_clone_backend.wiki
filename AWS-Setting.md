# EC2 설정

1) EC2 인스턴스 대여(30GiB)

 현재 CPU 1코어 메모리 1기가로써는 서버가 자꾸 떨어지므로 CPU 2코어 메모리 4기가로 스케일업한 상태
(관련되어서 슬랙이나 문의)

2021-09-27 Update
- 현재 모두 동의 하에 AWS의 EC2 서버를 종료한 상태입니다. 현재 디스크는 남겨놨습니다.

2) 네트워크 보안
0.0.0.0 -> 80(http), 443(https), 22(sh)
localhost(ec2 환경 내) -> 3306(mysql)

3) iam
각 팀별로 username 설정
back, front, ios, aos

pem key 및 비밀번호는 슬랙 [공지] 참조.

# ec2 접속
```
ssh ubuntu@13.209.101.178
```

# mysql 접속
```
mysql -u yuri -p
```

# java 설치
```
sudo apt-get install openjdk-11-jdk
```