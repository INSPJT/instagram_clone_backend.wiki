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
