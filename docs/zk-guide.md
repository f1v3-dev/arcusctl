# ZooKeeper 운영 가이드

이 문서는 arcusctl로 ZooKeeper ensemble을 설치하고 시작·확인·중지·삭제하는 전체 과정을 설명합니다.

- [시작하기](getting-started.md)
- [설정 가이드](config-file.md)
- [Arcus cluster 운영 가이드](cluster-guide.md)
- [문제 해결](troubleshooting.md)

## 수명주기

ZooKeeper ensemble은 다음 순서로 관리합니다.

```text
topology 작성 → deploy → start → status/list → stop → delete
```

`deploy`와 `start`는 분리되어 있습니다. 배포가 성공해도 ZooKeeper process는 자동으로 실행되지 않습니다.

## Topology 작성

저장소의 [zk-sample-topology.yml](../zk-sample-topology.yml)을 복사해 환경에 맞게 수정할 수 있습니다.

```yaml
name: my-ensemble
path: /home/arcus/zookeeper

servers:
  - myid: 1
    address: zk1:2181:2888:3888
    config:
      data_log_dir: /data/zk1-txlog
  - myid: 2
    address: zk2:2181:2888:3888
  - myid: 3
    address: zk3:2181:2888:3888

global_config:
  tick_time: 2000
  init_limit: 10
  sync_limit: 5
  data_dir: /var/lib/zk/data
  data_log_dir: /var/lib/zk/datalog
  properties:
    maxClientCnxns: "60"
    autopurge.snapRetainCount: "10"
    autopurge.purgeInterval: "24"
```

### 기본 필드

| 필드 | 필수 | 설명 |
| --- | --- | --- |
| `name` | 예 | arcusctl이 ensemble을 식별할 고유 이름입니다. |
| `path` | 예 | 모든 원격 host에서 ZooKeeper archive를 설치할 경로입니다. |
| `servers` | 예 | 하나 이상의 ZooKeeper node 목록입니다. |
| `servers[].myid` | 예 | Ensemble 안에서 중복되지 않는 node ID입니다. 양의 정수 사용을 권장합니다. |
| `servers[].address` | 예 | `<host>:<clientPort>:<quorumPort>:<electionPort>` 형식의 고유 주소입니다. |
| `global_config` | 조건부 | 모든 node에 공통으로 적용할 ZooKeeper 설정입니다. |
| `servers[].config` | 아니요 | 특정 node에서 추가하거나 덮어쓸 설정입니다. |

`path`는 version별 하위 디렉터리가 자동으로 붙지 않습니다. 같은 host에서 여러 ensemble이나 ZooKeeper version이 같은 `path`를 사용하지 않도록 topology를 설계하세요.

### ZooKeeper 설정

| 필드 | 기본값 | 설명 |
| --- | --- | --- |
| `tick_time` | `2000` | ZooKeeper 기본 tick 시간입니다. |
| `init_limit` | `10` | follower가 leader에 연결하고 동기화할 수 있는 tick 수입니다. |
| `sync_limit` | `5` | follower와 leader의 요청·응답 간 허용 tick 수입니다. |
| `data_dir` | 없음 | Snapshot과 `myid`를 저장할 기본 디렉터리입니다. 모든 node의 병합 결과에 값이 있어야 합니다. |
| `data_log_dir` | 해당 node의 `data_dir` | Transaction log 기본 디렉터리입니다. |
| `properties` | 없음 | 그 밖의 `zoo.cfg` property를 문자열 key-value로 지정합니다. |

Node 설정은 `global_config`에 병합됩니다. Node 설정에 값이 있으면 같은 global 값을 덮어쓰고, `properties`는 key 단위로 추가하거나 덮어씁니다.

실제 node별 경로에는 `myid`가 붙습니다.

```text
<data_dir>/zk<myid>
<data_log_dir>/zk<myid>
```

예를 들어 `myid: 2`, `data_dir: /var/lib/zk/data`라면 실제 data 경로는 `/var/lib/zk/data/zk2`입니다.

> [!IMPORTANT]
> `data_log_dir`를 `data_dir`와 다르게 지정했다면 해당 경로와 권한을 배포 전에 준비하고, 삭제할 때 transaction log를 보존할지 별도로 결정해야 합니다.

## Ensemble 배포

```sh
./arcusctl zk deploy <version> <topology.yml>
```

예시:

```sh
./arcusctl zk deploy 3.9.3 zk-sample-topology.yml
```

`deploy`는 다음 작업을 수행합니다.

1. Topology YAML을 읽고 global/node 설정을 병합합니다.
2. 이름, 경로, 서버 수, `myid`, 주소 중복과 `data_dir`를 검증합니다.
3. 같은 이름이 현재 관리 home에 이미 등록되었는지 확인합니다.
4. Host, port와 설치 경로를 출력하고 사용자 확인을 받습니다.
5. Apache archive를 내려받거나 기존 로컬 archive를 재사용합니다.
6. Host별로 archive를 복사하고 `path`에 압축을 해제합니다.
7. Node별 `myid`, `zoo.cfg`, `zoo.cfg.dynamic`을 생성합니다.
8. 사용한 version과 topology 원본을 로컬 관리 home에 저장합니다.

Archive는 다음 위치에 저장됩니다.

```text
<home>/images/zookeeper/apache-zookeeper-<version>-bin.tar.gz
```

원격 host에서 생성하는 주요 경로는 다음과 같습니다.

```text
<path>/bin/zkServer.sh
<path>/conf_myid_<myid>/zoo.cfg
<path>/conf_myid_<myid>/zoo.cfg.dynamic
<data_dir>/zk<myid>/myid
```

같은 host에 여러 node가 있으면 archive는 한 번만 설치하지만 node별 설정과 data 디렉터리는 각각 생성합니다.

> [!IMPORTANT]
> 배포 계획에 표시된 host, 세 port와 디렉터리를 반드시 확인하세요. `deploy`는 기존 원격 경로의 충돌 여부를 완전히 검사하지 않습니다.

배포가 중간에 실패하면 이미 처리한 host의 archive, 설정과 data 디렉터리가 남을 수 있습니다. 자동 rollback을 전제하지 말고 오류 출력에 표시된 host를 먼저 확인하세요.

## Ensemble 시작

전체 node를 topology 순서대로 시작합니다.

```sh
./arcusctl zk start <ensemble-name>
```

예시:

```sh
./arcusctl zk start my-ensemble
```

특정 node만 시작하려면 topology의 `myid`를 지정합니다.

```sh
./arcusctl zk start my-ensemble --node 2
```

각 host에서 다음 설정을 이용해 `zkServer.sh start`를 실행합니다.

```text
<path>/conf_myid_<myid>/zoo.cfg
```

전체 시작 중 한 node에서 오류가 발생하면 명령은 그 지점에서 중단됩니다. 앞선 node는 이미 실행 중일 수 있으므로 `status`로 전체 상태를 확인하세요.

## Ensemble 상태 확인

```sh
./arcusctl zk status <ensemble-name>
```

예시:

```sh
./arcusctl zk status my-ensemble
```

저장된 topology의 모든 node에서 `zkServer.sh status`를 실행해 ZooKeeper mode와 상태를 출력합니다. 특정 node에 연결할 수 없거나 상태 확인이 실패하면 해당 node의 오류를 출력하고 다음 node를 계속 확인합니다.

Ensemble quorum이 정상인지 판단할 때는 모든 node의 결과와 leader/follower 구성을 함께 확인하세요.

## 관리 대상 목록

```sh
./arcusctl zk list
```

현재 관리 home에 저장된 ensemble 이름, version과 배포 시간을 표시합니다.

> [!NOTE]
> `list`는 원격 host나 실행 중인 ZooKeeper에서 실시간 목록을 조회하지 않습니다. 현재 arcusctl 실행 환경에 저장된 로컬 metadata 목록입니다.

원격 process 상태는 각 ensemble에 `status`를 실행해 확인하세요.

## Ensemble 중지

전체 node를 topology 순서대로 중지합니다.

```sh
./arcusctl zk stop <ensemble-name>
```

특정 node만 중지할 수도 있습니다.

```sh
./arcusctl zk stop my-ensemble --node 2
```

각 host에서 node 설정을 이용해 `zkServer.sh stop`을 실행합니다. 전체 중지 중 오류가 발생하면 이후 node는 처리되지 않을 수 있습니다.

삭제가 목적이라면 전체 중지 후 `status`를 다시 실행해 모든 node가 종료되었는지 확인하세요.

## Ensemble 삭제

```sh
./arcusctl zk delete <ensemble-name>
```

예시:

```sh
./arcusctl zk delete my-ensemble
```

`delete`는 다음 조건과 작업을 포함합니다.

1. 저장된 topology를 읽습니다.
2. 각 host에 `<path>/conf_myid_<myid>`가 있는지 확인합니다.
3. 모든 ZooKeeper node가 중지되었는지 확인합니다.
4. 삭제 대상을 출력하고 사용자 확인을 받습니다.
5. Host에서 설치 경로와 node별 data 경로를 제거합니다.
6. 로컬 관리 home의 ensemble metadata와 topology를 제거합니다.

> [!WARNING]
> ZooKeeper `delete`는 원격 host의 `topology.path` 전체와 각 `<data_dir>/zk<myid>`를 재귀적으로 제거합니다. 같은 경로를 다른 ensemble이나 다른 용도로 공유하지 마세요. 필요한 snapshot과 설정을 먼저 백업하세요.

`data_log_dir`가 `data_dir`와 다르면 transaction log 경로는 별도로 남을 수 있습니다. 삭제 후 해당 경로를 직접 확인하고 보존 정책에 따라 처리하세요.

Topology와 원격 디렉터리가 일치하지 않거나 process가 실행 중이면 삭제를 진행하지 않습니다. 원인을 확인하지 않은 상태에서 metadata를 수동으로 지우면 arcusctl이 원격 배포를 더 이상 관리하지 못할 수 있습니다.

## 명령 요약

| 명령 | 대상 | 주요 동작 |
| --- | --- | --- |
| `zk deploy <version> <topology.yml>` | 새 ensemble | Archive, 설정과 로컬 metadata를 배포합니다. |
| `zk start <name> [--node <myid>]` | 전체 또는 node | ZooKeeper process를 시작합니다. |
| `zk status <name>` | 전체 | 각 node의 `zkServer.sh status`를 출력합니다. |
| `zk list` | 로컬 관리 home | 등록된 ensemble 목록을 표시합니다. |
| `zk stop <name> [--node <myid>]` | 전체 또는 node | ZooKeeper process를 중지합니다. |
| `zk delete <name>` | 전체 ensemble | 원격 파일과 로컬 관리 정보를 제거합니다. |

오류가 발생했다면 같은 명령을 반복하기 전에 [문제 해결](troubleshooting.md)의 부분 배포와 상태 확인 절차를 참고하세요.
