# arcusctl

`arcusctl`은 ZooKeeper ensemble과 [Arcus](https://github.com/naver/arcus) cluster를 배포하고 운영하는 CLI 도구입니다.

Topology YAML에 서버와 운영 설정을 선언한 뒤 `deploy`, `start`, `status`, `list`, `stop`, `delete` 명령으로 전체 수명주기를 관리할 수 있습니다.

## 설치

### Release archive

[Release Page](https://github.com/jam2in/arcusctl/releases)에서 운영체제와 CPU architecture에 맞는 archive를 내려받습니다.

```sh
curl -LO https://github.com/jam2in/arcusctl/releases/download/v<VERSION>/arcusctl-<VERSION>.<OS>-<ARCH>.tar.gz
tar zxvf arcusctl-<VERSION>.<OS>-<ARCH>.tar.gz
cd arcusctl-<VERSION>.<OS>-<ARCH>
./arcusctl version
```

### Go

Go toolchain이 설치되어 있다면 다음과 같이 설치할 수 있습니다.

```sh
go install github.com/jam2in/arcusctl@latest
arcusctl version
```

### Docker

다음 명령으로 Docker image의 arcusctl 실행을 확인할 수 있습니다.

```sh
docker run --rm jam2in/arcusctl:latest version
```

원격 운영 명령을 container에서 실행하려면 SSH key, arcusctl 관리 home, topology 파일을 mount하고 원격 서버에 접근할 수 있는 network를 구성해야 합니다.

## 실행 전 확인

arcusctl은 실행 중인 사용자의 이름과 `~/.ssh/id_rsa`를 사용해 topology에 선언된 서버의 SSH 22번 port에 접속합니다. 원격 설치와 운영을 시작하기 전에 다음 조건을 확인하세요.

- 실행 host에 `scp`와 `wget`이 설치되어 있어야 합니다.
- 실행 사용자와 같은 이름의 계정으로 각 원격 host에 접속할 수 있어야 합니다.
- 원격 계정에 topology의 설치·data 경로를 만들고 수정할 권한이 있어야 합니다.
- ZooKeeper host에는 Java와 `tar`가 필요합니다.
- Arcus host에는 source archive를 build할 수 있는 shell과 build toolchain이 필요합니다.

전체 준비 사항과 상태 저장 방식은 [시작하기](docs/getting-started.md)를 먼저 확인하세요.

## 빠른 시작

저장소의 sample topology를 환경에 맞게 수정합니다.

- [ZooKeeper sample topology](zk-sample-topology.yml)
- [Arcus cluster sample topology](cluster-sample-topology.yml)

ZooKeeper ensemble을 설치하고 시작합니다.

```sh
./arcusctl zk deploy 3.9.3 zk-sample-topology.yml
./arcusctl zk start my-ensemble
./arcusctl zk status my-ensemble
```

실행 중인 ZooKeeper 주소를 `cluster-sample-topology.yml`의 `zookeeper`에 지정한 뒤 Arcus cluster를 설치하고 시작합니다.

```sh
./arcusctl cluster deploy 1.15.0 cluster-sample-topology.yml
./arcusctl cluster start my-cluster
./arcusctl cluster status my-cluster
```

> [!IMPORTANT]
> `deploy`는 설치와 관리 정보 등록만 수행합니다. ZooKeeper와 Arcus process를 실행하려면 각각 `start` 명령을 별도로 실행해야 합니다.

## 사용자 가이드

- [시작하기](docs/getting-started.md): 실행 환경, SSH 전제 조건, 로컬 상태 저장 방식
- [설정 가이드](docs/config-file.md): 설정 파일, 환경 변수, 관리 home
- [ZooKeeper 운영 가이드](docs/zk-guide.md): topology와 ensemble 수명주기
- [Arcus cluster 운영 가이드](docs/cluster-guide.md): community·enterprise topology와 cluster 수명주기
- [문제 해결](docs/troubleshooting.md): 접속, 다운로드, 부분 실패, 상태 불일치 대응

## 도움말과 shell completion

전체 명령은 help에서 확인할 수 있습니다.

```sh
./arcusctl --help
./arcusctl zk --help
./arcusctl cluster --help
```

Bash에서는 다음과 같이 completion을 적용할 수 있습니다.

```sh
source <(./arcusctl completion bash)
```
