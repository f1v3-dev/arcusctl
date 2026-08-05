# 문제 해결

이 문서는 ZooKeeper ensemble과 Arcus cluster를 관리할 때 자주 확인해야 할 실패 원인과 안전한 대응 순서를 설명합니다.

- [시작하기](getting-started.md)
- [설정 가이드](config-file.md)
- [ZooKeeper 운영 가이드](zk-guide.md)
- [Arcus cluster 운영 가이드](cluster-guide.md)

## 먼저 확인할 정보

문제를 조사하기 전에 다음 정보를 기록하세요.

- 실행한 전체 명령과 입력한 version
- 사용한 topology 파일
- 현재 `home` 또는 `ARCUSCTL_HOME`
- 오류가 발생하기 전에 성공한 host나 node
- 원격 설치 경로와 data 경로
- ZooKeeper ensemble 주소와 servicecode

상세 로그가 필요하면 같은 조회 명령에 `--verbose`를 사용할 수 있습니다. 상태를 확인하기 전에는 배포나 삭제 명령을 바로 반복하지 마세요.

## SSH 연결 또는 key 읽기 실패

다음과 같은 원인을 순서대로 확인합니다.

1. arcusctl 실행 사용자의 `~/.ssh/id_rsa`가 존재하고 읽을 수 있는지 확인합니다.
2. Topology address의 host name이 실행 host에서 올바르게 해석되는지 확인합니다.
3. 현재 사용자와 같은 이름의 계정으로 원격 host의 SSH 22번 port에 접속할 수 있는지 확인합니다.
4. 원격 계정이 topology의 설치·data 경로를 만들고 수정할 수 있는지 확인합니다.
5. 방화벽과 관리 network가 SSH 연결을 허용하는지 확인합니다.

arcusctl은 SSH 사용자명, private key 경로와 port를 명령 option으로 변경할 수 없습니다. 다른 접속 구성이 필요하면 실행 환경의 사용자와 key를 먼저 맞춰야 합니다.

## Archive 다운로드 실패

ZooKeeper와 community Arcus archive 다운로드가 실패하면 다음을 확인합니다.

- 실행 host에 `wget`이 설치되어 있는지
- 외부 archive URL에 접근할 수 있는지
- 입력한 version이 실제 release에 존재하는지
- 관리 home의 `images/` 경로를 만들고 쓸 수 있는지
- 이전 실패로 크기가 불완전한 archive가 남아 있지 않은지

다운로드가 실패하면 arcusctl은 생성 중인 로컬 파일의 제거를 시도합니다. 같은 오류가 반복되면 `<home>/images/zookeeper/` 또는 `<home>/images/arcus-community/`의 대상 파일을 확인하고, 정확한 version과 파일 이름을 다시 검토하세요.

## Enterprise archive를 찾을 수 없음

Enterprise Arcus archive는 자동으로 다운로드하지 않습니다. 다음 형식의 파일을 미리 준비해야 합니다.

```text
<home>/images/arcus-enterprise/arcus-memcached-<version>.tar.gz
```

다음을 확인하세요.

- `<version>`이 `cluster deploy`의 첫 번째 인자와 정확히 같은지
- `home` 설정이나 `ARCUSCTL_HOME`이 예상한 경로를 가리키는지
- 파일을 arcusctl 실행 사용자가 읽을 수 있는지

## `already exists` 오류

동일한 이름이나 servicecode는 여러 위치에서 중복으로 판단될 수 있습니다.

### ZooKeeper ensemble

ZooKeeper ensemble 이름은 로컬 관리 home에서 확인합니다.

```text
<home>/clusters/zk/<ensemble-name>/meta.yml
```

`zk list`에 이름이 나타나면 기존 배포의 `status`와 topology를 먼저 확인하세요.

### Arcus cluster

Arcus servicecode는 다음 두 위치에서 확인합니다.

- 로컬 `<home>/clusters/arcus/<servicecode>/meta.yml`
- Community `/arcus/cache_list/<servicecode>` 또는 enterprise `/arcus_repl/cache_list/<servicecode>`

`cluster list`와 `cluster status`로 로컬 등록과 ZooKeeper mapping을 구분해 확인하세요. 기존 대상인지 부분 배포의 잔여 상태인지 판단하기 전에는 metadata나 ZNode를 삭제하지 마세요.

## 부분 배포

원격 작업은 server를 순차적으로 처리합니다. 중간 오류가 발생하면 앞선 server에는 파일이나 설정이 생성되고 이후 server는 처리되지 않았을 수 있습니다.

### ZooKeeper deploy 실패

명령이 출력한 설치 완료 host와 `myid`를 기준으로 다음을 확인합니다.

- 원격 `<topology.path>`와 `conf_myid_<myid>`
- `<data_dir>/zk<myid>`와 별도 `<data_log_dir>/zk<myid>`
- 로컬 `<home>/clusters/zk/<ensemble-name>` 존재 여부

로컬 metadata는 모든 server 설치가 끝난 뒤 저장됩니다. 로컬 등록이 없다고 해서 원격 파일도 없다고 판단하면 안 됩니다.

### Cluster deploy 실패

다음 상태를 각각 확인합니다.

- 원격 `<topology.path>/<version>`과 `bin/memcached`
- Community `/arcus` 또는 enterprise `/arcus_repl` 아래 servicecode와 mapping ZNode
- 로컬 `<home>/clusters/arcus/<servicecode>`

Cluster 배포는 원격 설치, ZooKeeper 등록, 로컬 metadata 저장 순서로 진행됩니다. 실패 시 세 상태가 서로 다를 수 있습니다.

명령이 출력한 recovery guide를 우선 따르고, 각 상태를 기록한 뒤 재시도 또는 수동 복구 범위를 정하세요.

## `status`, `list`와 실제 상태가 다름

각 명령이 보여 주는 정보의 출처가 다릅니다.

| 정보 | 출처 | 의미 |
| --- | --- | --- |
| `zk list` | 로컬 관리 home | 현재 실행 환경이 관리하는 ensemble 목록 |
| `zk status` | 원격 `zkServer.sh status` | 각 ZooKeeper node의 응답 |
| `cluster list` | 로컬 관리 home | 현재 실행 환경이 관리하는 cluster 목록 |
| `PROCESS_STATUS` | 원격 process 조회 | Cache process가 확인되는지 여부 |
| `ZK_REGISTERED` | ZooKeeper mapping | 배포 시 등록한 servicecode mapping 존재 여부 |

`ZK_REGISTERED=yes`여도 cache process는 중지되어 있을 수 있습니다. 반대로 다른 `home`을 사용하면 원격 process가 실행 중이어도 `list`에서 대상을 찾지 못할 수 있습니다.

네트워크나 SSH 연결 오류가 있으면 상태 확인 결과만으로 process 종료를 단정하지 말고 원격 host의 process와 log를 직접 확인하세요.

## `start` 또는 `stop` 중간 실패

전체 또는 group 명령은 여러 server를 순차적으로 처리합니다.

1. 오류 메시지 직전에 성공했다고 출력된 server를 기록합니다.
2. 오류가 발생한 server의 SSH 접속, 설치 binary, 설정 또는 PID file을 확인합니다.
3. `status`와 원격 process를 이용해 이미 처리된 server와 아직 처리되지 않은 server를 구분합니다.
4. 범위가 확인된 뒤 community의 `--node` 또는 enterprise의 `--group`을 이용할지 결정합니다.

Enterprise 시작은 master가 먼저이고 중지는 slave가 먼저입니다. 일부만 성공한 상태에서 명령을 반복하면 의도하지 않은 순서가 될 수 있으므로 각 group 상태를 먼저 확인하세요.

## `delete`가 진행되지 않음

삭제 명령은 실행 중인 process가 확인되면 진행하지 않습니다. ZooKeeper 삭제는 저장된 topology와 원격 설정 디렉터리가 일치하지 않을 때도 중단됩니다.

### ZooKeeper

- 모든 node에 저장된 `conf_myid_<myid>` 디렉터리가 있는지 확인합니다.
- `zk stop` 후 `zk status`와 원격 process를 확인합니다.
- Topology의 `path`, `data_dir`, `data_log_dir`가 실제 배포와 일치하는지 확인합니다.

### Arcus cluster

- `cluster stop` 후 모든 server의 `PROCESS_STATUS`와 원격 process를 확인합니다.
- PID file과 topology에 저장된 version·cache port가 실제 실행 command와 일치하는지 확인합니다.
- `--purge`를 사용한다면 같은 host·path·version을 공유하는 다른 cluster가 있는지 확인합니다.

연결할 수 없는 host를 중지된 것으로 간주하지 마세요. 삭제 전에 모든 원격 host에 직접 접속할 수 있는 상태인지 확인해야 합니다.

## 안전한 수동 복구 원칙

자동 명령이 실패한 뒤 원격 파일이나 ZooKeeper ZNode를 수동으로 정리해야 한다면 다음 원칙을 지키세요.

1. Topology 원본과 관리 home의 snapshot을 비교합니다.
2. 삭제할 host, servicecode, `myid`, path와 version을 목록으로 작성합니다.
3. 실행 중인 process가 없는지 원격 host에서 다시 확인합니다.
4. Snapshot, transaction log와 필요한 설정을 백업합니다.
5. 다른 ensemble이나 cluster가 path 또는 ZooKeeper mapping을 공유하는지 확인합니다.
6. arcusctl이 출력한 recovery guide의 범위보다 넓은 경로를 한 번에 삭제하지 않습니다.
7. 정리 후 원격 파일, ZooKeeper ZNode와 로컬 metadata를 다시 대조합니다.

Topology path나 관리 home 전체를 추측으로 삭제하면 다른 관리 대상까지 손상되거나 arcusctl이 원격 배포를 찾지 못할 수 있습니다.

명령의 정상 동작과 삭제 범위는 [ZooKeeper 운영 가이드](zk-guide.md)와 [Arcus cluster 운영 가이드](cluster-guide.md)를 다시 확인하세요.
