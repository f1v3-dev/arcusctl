# 설정 가이드

arcusctl의 전역 설정은 설정 파일, 환경 변수와 전역 flag로 지정할 수 있습니다.

- [시작하기](getting-started.md)
- [ZooKeeper 운영 가이드](zk-guide.md)
- [Arcus cluster 운영 가이드](cluster-guide.md)

## 설정 파일

다음은 `config.yaml` 예시입니다.

```yaml
# 전역 ZooKeeper 연결을 사용하는 명령의 기본 주소
zookeeper: "10.0.0.1:2181,10.0.0.2:2181,10.0.0.3:2181"

# archive와 배포 metadata를 저장할 로컬 경로
home: "/home/operator/.arcusctl"
```

| 설정 | 기본값 | 설명 |
| --- | --- | --- |
| `zookeeper` | 없음 | 전역 ZooKeeper 연결을 사용하는 명령의 주소. 여러 주소는 쉼표로 구분합니다. |
| `home` | 현재 사용자의 `~/.arcusctl` | archive, 배포 metadata와 topology snapshot을 저장할 로컬 관리 home입니다. |

> [!NOTE]
> `zk` 명령은 ZooKeeper topology에 선언한 서버를 SSH로 관리합니다. `cluster` 명령은 cluster topology의 `zookeeper` 값을 사용합니다. 따라서 전역 `zookeeper` 설정은 `zk`·`cluster` topology의 주소를 대신하지 않습니다.

## 설정 파일 탐색 순서

`--config-file`을 지정하면 해당 파일만 사용합니다.

```sh
./arcusctl --config-file /path/to/config.yaml cluster list
```

`--config-file`을 생략하면 arcusctl은 다음 위치에서 `config`라는 이름의 설정 파일을 순서대로 찾습니다.

1. 실행 중인 arcusctl binary가 있는 디렉터리
2. 명령을 실행한 현재 디렉터리

이 가이드의 예제는 YAML 형식의 `config.yaml`을 사용합니다. 자동 탐색 중 설정 파일을 찾지 못하면 기본값으로 계속 실행하며, `--verbose`를 사용한 경우에만 관련 로그를 출력합니다.

설정 파일을 직접 지정했는데 파일을 읽을 수 없거나 형식이 잘못되었다면 명령은 오류로 종료됩니다.

## 환경 변수

설정 key에 `ARCUSCTL_` prefix를 붙인 환경 변수로 값을 지정하거나 설정 파일의 값을 덮어쓸 수 있습니다.

```sh
ARCUSCTL_ZOOKEEPER="localhost:2181" ./arcusctl <command>
ARCUSCTL_HOME="/var/lib/arcusctl" ./arcusctl cluster list
```

환경 변수는 설정 파일보다 우선합니다. 반복 실행하는 운영 환경에서는 동일한 관리 home을 일관되게 사용하세요.

## 관리 home 변경 시 주의사항

`home` 아래에는 다음 정보가 저장됩니다.

```text
<home>/
├── images/
│   ├── zookeeper/
│   ├── arcus-community/
│   └── arcus-enterprise/
└── clusters/
    ├── zk/<ensemble-name>/{meta.yml,topology.yml}
    └── arcus/<servicecode>/{meta.yml,topology.yml}
```

`list`, `start`, `stop`, `status`, `delete`는 이 관리 home에서 배포 metadata와 topology를 읽습니다. 같은 원격 환경을 관리하면서 `home`을 변경하면 기존 ensemble이나 cluster가 목록에 나타나지 않고 후속 명령도 대상을 찾지 못할 수 있습니다.

관리 host를 이전하거나 `home`을 변경해야 한다면 기존 디렉터리를 백업하고 함께 이전하세요.

## 전역 flag

설정 관련 전역 flag는 모든 하위 명령 앞이나 뒤에서 사용할 수 있습니다.

```sh
./arcusctl --config-file /path/to/config.yaml --verbose cluster status my-cluster
```

| Flag | 설명 |
| --- | --- |
| `--config-file <path>` | 사용할 설정 파일을 직접 지정합니다. |
| `-v`, `--verbose` | 설정 탐색과 ZooKeeper 연결의 상세 로그를 활성화합니다. |

명령별 topology 설정은 [ZooKeeper 운영 가이드](zk-guide.md)와 [Arcus cluster 운영 가이드](cluster-guide.md)를 참고하세요.
