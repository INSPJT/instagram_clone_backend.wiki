# Vault(볼트)란?
소스코드상의 민감한 정보를 노출시키지 않기 위해 사용하는 스택

# 우리의 프로젝트에 왜 이용하는지?
앱이 클라우드 접근값을 가지고 있는데 보통의 경우 xml 등에 텍스트로 표시되게 된다. 이 정보가 외부로 노출될 경우 앱이 접근하는 것과 같은 권한을 외부 공격자가 취득 가능하게 되고 이러한 상황을 방지하고자 앱에는 볼트에 접근하는 토큰을 주고, 볼트에 해당 토큰을 사용해 클라우드 접근에 필요한 데이터를 얻도록 하는 것이다. 이렇게 설정한 경우 볼트 접근 토큰자체는 외부로 노출 가능하나, 우리의 볼트 셋팅에 따라 EC2 내부의 볼트 컨테이너에 접근할 방법이 없다면 외부 공격자가 클라우드 접근 데이터를 얻을 수 없게 된다.

# 목표
![image](https://user-images.githubusercontent.com/36031420/124374439-1c3ffe00-dcd6-11eb-9cd3-e07bf3f4aabf.png)

EC2 내부에 볼트 컨테이너를 만들고, EC2 내부에서만 해당 컨테이너와 통신하여 K/V를 얻을 수 있도록 (EC2 밖에서는 접근 불가능하게)

# 셋팅 과정
## 0) Vault Docker Container 목표
container name = 'vault-server'

ports = '8199:8199'
## 1) docker 명령어 입력
```
docker run -itd --name vault-server -p 8199:8199 --cap-add=IPC_LOCK -e 'VAULT_LOCAL_CONFIG={
        "ui":true,
        "listener": [{
                 "tcp": {
                         "address": "0.0.0.0:8199",
                          "tls_disable" : 1
                }
        }],
         "storage" :{
                "file" : {
                         "path" : "/vault/data"
                 }
        },
         "max_lease_ttl": "720h",
         "default_lease_ttl": "168h"
}' vault server
```
## 2) 환경변수 설정, vault status
EC2에 vault cli가 깔려있다. vault 라고 쳐보면 동작하는 것이 그것. 이 cli가 server를 찾아보는 기본 주소가 'https://127.0.0.1:8200' 으로 되어있다.

![image](https://user-images.githubusercontent.com/36031420/124374663-40044380-dcd8-11eb-9354-29e77d1495c6.png)

(환경변수 설정을 해주지 않을 경우 cli는 적절한 클러스터를 찾지 못함)

우리는 내부 컨테이너이므로 ssl도 필요없고, EC2에서 볼트 클러스터(서버 혹은 데몬 정도로 인식하면 됨) 바로 돌리는게 아니라 컨테이너에서 돌리는 것이므로, 볼트 클러스터의 리스너(8199)에 요청을 하도록 환경변수를 잡아주면 된다.
```
export VAULT_ADDR='http://127.0.0.1:8199'
```
![image](https://user-images.githubusercontent.com/36031420/124374683-6cb85b00-dcd8-11eb-9549-24f54356a7c7.png)

(환경변수 설정을 잘 해준다면 적절한 클러스터를 찾아 cli로 잘 동작한다)

vault status는 cli를 통해 볼트 클러스터에게 현재 볼트가 어떤 상태인지 물어보는 명령어이다.

## 3) vault init
![image](https://user-images.githubusercontent.com/36031420/124374973-56ab9a00-dcda-11eb-94d8-8173aac58656.png)

볼트 컨테이너를 잘 만들어다가 cli에게 적절한 환경변수까지 맵핑해준 이후 처음 vault status를 찍어보면, init은 false, sealed는 true로 나온다. 우리는 이걸 쓰기위해 init을 하고 seal을 풀어야 한다.
```
vault operator init
```
![image](https://user-images.githubusercontent.com/36031420/124375040-dcc7e080-dcda-11eb-8734-f3afe9df0c84.png)
```
Unseal Key 1: MrVuuNBEnJApL43zMvZVccbMKr/ZGPq2BkSqhHDxIA5Y
Unseal Key 2: ZEEeZb3HyQ7cGV80UGrZttPJpyNAb6BoILdc0xx920Kh
Unseal Key 3: iVf9xIYMk1/xJMiyOGmjU/D7VLun9oNNcZmfDsr/rllP
Unseal Key 4: olqeFFc5UVK/1y93e/ibWYlJN+8qLjs8X6U0y/bNTLBV
Unseal Key 5: s8J9bxTv09DEpw+d/ElgPcR5RXLUhb7ZiYHpgCmUmNQS

Initial Root Token: s.cmYTkoPLzw3Fc2PRC77NoJJc
```

위 키와 토큰은 테스트용 발급이다. 우리 내부에 셋팅 되어 있는 건 다른값임
init시 다른 옵션을 주지않으면 언씰키 5개에 3개가 통과되어야 언씰된다. 우리는 이제 발급받은 키로 언씰하자.

## 4) vault operator unseal
![image](https://user-images.githubusercontent.com/36031420/124375162-a9d21c80-dcdb-11eb-8c7f-41a88a2117e5.png)
```
vault operator unseal
```
입력시 언씰키 입력란이 뜨며, 위에 있는 언씰키 5개중 아무거나 입력하면 된다.

Total Shares = 총 발급된 언씰키

Threshold = 언씰되기 위해 필요한 언씰키 갯수

Unseal Progress = 현재 언씰 진행단계

여기 나와있는대로 3번 처리해주자. vault operator init 시에 파람을 잘 주면 1개발급 1개로만 통과 등등도 가능함.(아마도)

![image](https://user-images.githubusercontent.com/36031420/124375234-26fd9180-dcdc-11eb-8639-9083a8ad7aca.png)

이제 vault가 unseal 됐으며, 우리가 원하는 셋팅값을 넣어 사용가능해졌다.

## 5) vault login
```
vault login
```
![image](https://user-images.githubusercontent.com/36031420/124375305-86f43800-dcdc-11eb-9fd1-944b364c0194.png)

아까 언씰키와 함께 발급해준 root token을 이용해 login 하자. 이제 루트 토큰이 할 수 있는 권한만큼 Vault의 기능이나 특정 패스 접근이 가능해졌다.

## 6) vault에 k/v넣기
남은 목표 : 우리가 사용할 key, vaule를 입력하고, 앱에서 접근할수 있도록 토큰 발급해줘서 앱에 해당 값 넣기

```
vault secrets enable -path=aws/ kv
```
이 명령어는 vault밑의 aws/ 라는 패스에 kv라는 시크릿 엔진을 만들겠다는 의미입니다 대충뭐
우리가 넣을 kv값 위치가 aws/insta니까요.

![image](https://user-images.githubusercontent.com/36031420/124375660-56150280-dcde-11eb-88bf-b2ff041c2813.png)

이제 요따가 우리가 볼트에서 관리하고 싶은 데이터를 넣어줍시다.

```
vault kv put aws/insta accessKey={accessKey} secretKey={secretKey}
```
![image](https://user-images.githubusercontent.com/36031420/124375918-68437080-dcdf-11eb-8a21-2a8278817d10.png)

잘 들어갔네요.

이상태로도 boot app에 root token을 주면 사용 가능합니다. 루트는 거진 대부분 다된다보심 되니까요
아래는 이제 위 aws/insta에만 접근 가능한 토큰을 줘서 부트앱에서는 이 토큰으로 접근하게 하는 부분입니다.

## 7) 특정 정책을 가진 토큰을 발급하기
my_policy.hcl
```
path "aws/insta" {
    capabilities = ["read"]
}
```
이런 파일을 작성하시구
```
vault policy write mp my_policy.hcl
```
mp라는 이름의 정책을 my_policy.hcl을 참고해서 만든다 라는 의미입니다. (아마 이 작업할때 루트 토큰으로 로그인되어 있어야 할거에요.)

![image](https://user-images.githubusercontent.com/36031420/124376071-223adc80-dce0-11eb-8009-1493e0152548.png)

이제 위 policy가 적용된 토큰을 만들어 봅시다.

```
vault write auth/token/create policies="mp"
```
![image](https://user-images.githubusercontent.com/36031420/124376208-cc1a6900-dce0-11eb-897b-286ba439a71b.png)

```
s.6qAJChqy6Z7Xry6gBI1MPMQw
```
이 토큰이 이제 mp라는 정책이 적용된 토큰입니다. 얘로 우리 아까 그 키밸류 꺼내지나 확인해 볼까요?
```
vault login s.6qAJChqy6Z7Xry6gBI1MPMQw
vault kv get aws/insta
```
![image](https://user-images.githubusercontent.com/36031420/124376713-477d1a00-dce3-11eb-90ad-89b13b5ecf03.png)

네 잘되네요. 이 토큰을 부트앱에 쥐어줘서 쓰게 하도록 합시다.

## 8) app에 token설정

[이 파일에 쓰면 됨](https://github.com/INSPJT/instagram_clone_backend/blob/master/src/main/resources/application-real.yml)

![image](https://user-images.githubusercontent.com/36031420/124376745-71ced780-dce3-11eb-80e3-9b0d6bc67d22.png)

위 자리에 기록하면 됩니다.

![vault boy](https://w7.pngwing.com/pngs/830/640/png-transparent-vault-boy-logo-fallout-new-vegas-fallout-3-fallout-4-vault-tec-workshop-the-vault-video-game-vault-boy-thumbnail.png)