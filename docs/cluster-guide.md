# Arcus cluster 운영 가이드

이 문서는 arcusctl로 community 또는 enterprise Arcus cluster를 설치하고 시작·확인·중지·삭제하는 전체 과정을 설명합니다.

- [시작하기](getting-started.md)
- [설정 가이드](config-file.md)
- [ZooKeeper 운영 가이드](zk-guide.md)
- [문제 해결](troubleshooting.md)

## 수명주기

Arcus cluster는 다음 순서로 관리합니다.

```text
ZooKeeper 준비 → topology 작성 → deploy → start → status/list → stop → delete
```

Cluster topology에는 실행 중인 ZooKeeper ensemble 주소가 필요합니다. arcusctl은 배포 중 ZooKeeper에 servicecode와 cache server mapping을 등록합니다.

`deploy`와 `start`는 분리되어 있으므로 배포가 성공해도 Arcus process는 자동으로 실행되지 않습니다.

## Topology 작성

저장소의 [cluster-sample-topology.yml](../cluster-sample-topology.yml)을 복사해 환경에 맞게 수정할 수 있습니다.

### Community 예시

```yaml
servicecode: my-cluster
path: /home/arcus/arcus-memcached
zookeeper: zk1:2181,zk2:2181,zk3:2181

servers:
  - address: cache1:11211
  - address: cache2:11211
  - address: cache3:11211
    config:
      options: "-l 192.168.1.3"

global_config:
  options: "-t 4 -c 1024 -b 1024 -B auto -m 64"
```

### 기본 필드

| 필드 | 필수 | 설명 |
| --- | --- | --- |
| `servicecode` | 예 | Arcus client와 arcusctl이 cluster를 식별하는 고유 이름입니다. |
| `path` | 예 | 원격 host에서 Arcus version 디렉터리를 둘 기본 경로입니다. |
| `zookeeper` | 예 | 쉼표로 구분한 ZooKeeper ensemble 주소입니다. |
| `servers` | 예 | 하나 이상의 cache server 목록입니다. |
| `servers[].address` | 예 | `<host>:<port>` 형식의 고유 cache server 주소입니다. |
| `global_config.options` | 아니요 | 모든 cache server에 공통으로 전달할 memcached option 문자열입니다. |
| `servers[].config.options` | 아니요 | 특정 cache server에 추가로 전달할 option 문자열입니다. |

Node의 `options`는 global option 뒤에 추가됩니다.

```text
<global options> <node options>
```

> [!WARNING]
> `-p`, `-P`, `-z`, `-d`는 arcusctl이 address, PID file, ZooKeeper 주소와 daemon 실행을 위해 직접 구성합니다. Topology의 `options`에 이 option들을 지정하지 마세요.

## Community와 enterprise 구분

arcusctl은 `servers[].group` 존재 여부로 edition을 결정합니다.

- 모든 server에 `group`이 없으면 community입니다.
- 모든 server에 `group`이 있으면 enterprise입니다.
- 한 cluster에서 grouped server와 ungrouped server를 혼합할 수 없습니다.

### Enterprise 예시

```yaml
servicecode: my-repl-cluster
path: /home/arcus/arcus-memcached
zookeeper: zk1:2181,zk2:2181,zk3:2181

servers:
  - address: cache1:11211
    group:
      name: g1
      role: master
      port: 33533
  - address: cache2:11211
    group:
      name: g1
      role: slave
      port: 33533

global_config:
  options: "-t 4 -c 1024 -b 1024 -B auto -m 64"
```

| Group 필드 | 설명 |
| --- | --- |
| `name` | Replication group 이름입니다. 비어 있지 않은 고유한 이름을 사용하세요. |
| `role` | `master` 또는 `slave`입니다. |
| `port` | Replication에 사용할 `1`부터 `65535` 사이의 port입니다. |

Enterprise topology에는 다음 규칙이 적용됩니다.

- Group마다 master가 정확히 1개 있어야 합니다.
- Group마다 slave는 최대 1개까지 둘 수 있습니다.
- 한 group의 master와 slave에는 같은 replication port를 지정하는 것을 권장합니다.

## Cluster 배포

```sh
./arcusctl cluster deploy <version> <topology.yml>
```

Community 예시:

```sh
./arcusctl cluster deploy 1.15.0 cluster-sample-topology.yml
```

`deploy`는 다음 작업을 수행합니다.

1. Topology 필드, server 중복과 enterprise group 구성을 검증합니다.
2. 같은 servicecode가 로컬 관리 home과 ZooKeeper에 이미 있는지 확인합니다.
3. Edition, version, address와 원격 설치 경로를 출력하고 사용자 확인을 받습니다.
4. Arcus source archive를 확보합니다.
5. 원격 host별로 dependency를 설치하고 Arcus를 build·install합니다.
6. ZooKeeper에 servicecode와 cache server mapping ZNode를 만듭니다.
7. 사용한 version과 topology 원본을 로컬 관리 home에 저장합니다.

### Archive 준비

Community archive는 다음 위치에 내려받거나 기존 파일을 재사용합니다.

```text
<home>/images/arcus-community/arcus-memcached-<version>.tar.gz
```

Enterprise archive는 자동으로 내려받지 않습니다. 배포 전에 다음 경로에 직접 준비하세요.

```text
<home>/images/arcus-enterprise/arcus-memcached-<version>.tar.gz
```

파일 이름의 `<version>`은 `cluster deploy`의 첫 번째 인자와 정확히 일치해야 합니다.

### 원격 설치

Arcus는 원격 host의 다음 경로에 version별로 설치됩니다.

```text
<topology.path>/<version>/
├── bin/memcached
├── lib/
├── src/
└── arcus-memcached-<version>.tar.gz
```

같은 topology에 동일 host의 server가 여러 개 있으면 build는 host마다 한 번 수행합니다. 대상 경로에 `bin/memcached`가 이미 있으면 기존 설치를 재사용합니다.

동일한 `path`와 version을 여러 cluster가 공유할 수 있으므로 기존 binary의 edition과 build option이 배포할 topology에 맞는지 사전에 확인하세요.

### ZooKeeper 등록

Community cluster는 `/arcus`, enterprise cluster는 `/arcus_repl`을 root로 사용합니다.

```text
<root>/cache_list/<servicecode>
<root>/client_list/<servicecode>
<root>/cache_server_mapping/<server-address>/<mapping>
```

Enterprise cluster에는 group 정보도 등록합니다.

```text
/arcus_repl/group_list/<servicecode>/<group-name>
```

> [!IMPORTANT]
> `deploy` 완료는 설치와 ZooKeeper mapping 등록이 끝났다는 뜻입니다. Cache process를 실행하려면 `cluster start`를 별도로 실행해야 합니다.

설치, ZooKeeper 등록 또는 로컬 metadata 저장 중 오류가 발생하면 자동 rollback을 전제하지 마세요. 명령이 표시한 host의 설치 경로, ZooKeeper ZNode와 `<home>/clusters/arcus/<servicecode>`를 각각 확인한 뒤 복구 또는 재시도해야 합니다.

## Cluster 시작

### Community

전체 server를 topology 순서대로 시작합니다.

```sh
./arcusctl cluster start <servicecode>
```

특정 server만 시작하려면 topology에 적은 전체 address를 지정합니다.

```sh
./arcusctl cluster start my-cluster --node cache2:11211
```

Community cluster에서는 `--group`을 사용할 수 없습니다.

### Enterprise

전체 cluster를 시작하면 각 group의 master가 먼저 시작되고 slave가 뒤에 시작됩니다.

```sh
./arcusctl cluster start <servicecode>
```

특정 group만 같은 순서로 시작할 수 있습니다.

```sh
./arcusctl cluster start my-repl-cluster --group g1
```

Enterprise cluster에서는 `--node`를 사용할 수 없습니다. `--node`와 `--group`은 하나의 명령에서 함께 사용할 수도 없습니다.

### 실행 명령 구성

arcusctl은 설치한 `bin/memcached`에 engine과 extension, cache port, PID file, ZooKeeper 주소와 topology option을 전달하고 daemon으로 실행합니다.

PID file은 다음 위치를 사용합니다.

```text
<path>/<version>/memcached-<cache-port>.pid
```

여러 server를 시작하다가 중간에 오류가 발생하면 이후 server는 시작되지 않습니다. `cluster status`로 전체 server를 확인하세요.

## Cluster 상태 확인

```sh
./arcusctl cluster status <servicecode>
```

예시:

```sh
./arcusctl cluster status my-cluster
```

Community는 server별로, enterprise는 group과 role별로 다음 두 상태를 표시합니다.

| 상태 | 의미 |
| --- | --- |
| `PROCESS_STATUS` | 원격 host에서 해당 server의 PID file 경로를 포함한 process가 확인되면 `running`, 그렇지 않으면 `stopped`입니다. |
| `ZK_REGISTERED` | ZooKeeper `cache_server_mapping`에 해당 servicecode mapping이 있으면 `yes`, 없으면 `no`입니다. |

> [!NOTE]
> `ZK_REGISTERED=yes`는 `deploy`가 만든 mapping이 존재한다는 뜻이며 cache process가 현재 살아 있다는 의미가 아닙니다. Process 실행 여부는 `PROCESS_STATUS`와 server log를 함께 확인하세요.

Status가 원격 host에 접속하고 ZooKeeper mapping을 읽어야 하므로 네트워크 또는 SSH 오류가 의심되면 실제 server 상태를 별도로 확인하세요.

## 관리 대상 목록

```sh
./arcusctl cluster list
```

현재 관리 home에 저장된 servicecode, version, edition, server 수와 배포 시간을 표시합니다.

> [!NOTE]
> `list`는 ZooKeeper나 원격 host에서 실시간 cluster 목록을 조회하지 않습니다. 현재 arcusctl 실행 환경의 로컬 metadata 목록입니다.

실제 process와 ZooKeeper mapping은 각 servicecode에 `status`를 실행해 확인하세요.

## Cluster 중지

### Community

전체 또는 특정 server를 중지합니다.

```sh
./arcusctl cluster stop <servicecode>
./arcusctl cluster stop my-cluster --node cache2:11211
```

### Enterprise

전체 또는 특정 group을 중지합니다. Slave를 먼저 중지하고 master를 나중에 중지합니다.

```sh
./arcusctl cluster stop <servicecode>
./arcusctl cluster stop my-repl-cluster --group g1
```

arcusctl은 server의 PID file에서 process ID를 읽어 종료 신호를 보냅니다. 여러 server를 처리하다 오류가 발생하면 이후 대상은 중지되지 않을 수 있습니다.

삭제가 목적이라면 `stop` 직후 `status`를 실행하고 모든 `PROCESS_STATUS`가 `stopped`인지 확인하세요.

## Cluster 삭제

원격 설치 binary를 보존하면서 ZooKeeper 등록과 로컬 관리 정보만 제거합니다.

```sh
./arcusctl cluster delete <servicecode>
```

원격 설치 디렉터리까지 제거하려면 `--purge`를 사용합니다.

```sh
./arcusctl cluster delete <servicecode> --purge
```

`delete`는 다음 작업을 수행합니다.

1. 모든 cache server가 중지되었는지 확인합니다.
2. 삭제 대상을 출력하고 사용자 확인을 받습니다.
3. ZooKeeper의 servicecode, client, mapping과 enterprise group ZNode를 제거합니다.
4. `--purge`를 지정했다면 host별 `<path>/<version>`을 제거합니다.
5. 로컬 관리 home의 cluster metadata와 topology를 제거합니다.

`--purge` 중 같은 host·path·version을 다른 로컬 관리 cluster가 사용하고 있으면 해당 host의 설치 디렉터리는 제거하지 않습니다.

> [!WARNING]
> `delete` 전에 모든 server를 중지하고 `status`로 확인하세요. `--purge`는 원격 설치 경로를 재귀적으로 제거하므로 topology의 `path`, version과 공유 여부를 다시 확인해야 합니다.

`--purge` 없이 삭제한 설치는 다른 cluster가 같은 path와 version에서 재사용할 수 있습니다. 삭제 후에는 로컬 metadata가 사라지므로 topology와 version 정보를 별도로 보관하세요.

## 명령 요약

| 명령 | 대상 | 주요 동작 |
| --- | --- | --- |
| `cluster deploy <version> <topology.yml>` | 새 cluster | Binary build, ZNode와 로컬 metadata를 배포합니다. |
| `cluster start <servicecode> [--node|--group]` | 전체, node 또는 group | Cache process를 시작합니다. |
| `cluster status <servicecode>` | 전체 | Process와 ZooKeeper mapping 상태를 표시합니다. |
| `cluster list` | 로컬 관리 home | 등록된 cluster 목록을 표시합니다. |
| `cluster stop <servicecode> [--node|--group]` | 전체, node 또는 group | Cache process를 중지합니다. |
| `cluster delete <servicecode> [--purge]` | 전체 cluster | ZNode와 metadata를 제거하고 선택적으로 설치를 삭제합니다. |

오류가 발생했다면 같은 명령을 반복하기 전에 [문제 해결](troubleshooting.md)의 부분 배포와 상태 확인 절차를 참고하세요.
