# arcusctl 시작하기

이 문서는 ZooKeeper ensemble과 Arcus cluster를 처음 배포하기 전에 준비해야 할 실행 환경과 arcusctl의 상태 관리 방식을 설명합니다.

- [설정 가이드](config-file.md)
- [ZooKeeper 운영 가이드](zk-guide.md)
- [Arcus cluster 운영 가이드](cluster-guide.md)
- [문제 해결](troubleshooting.md)

## 실행 구조

arcusctl은 별도 agent를 원격 서버에 설치하지 않습니다. 명령을 실행한 host에서 SSH와 SCP를 이용해 topology에 선언된 원격 host를 직접 관리합니다.

```text
arcusctl 실행 host
  ├─ SSH/SCP → ZooKeeper host
  ├─ SSH/SCP → Arcus cache host
  └─ ZooKeeper 연결 → Arcus cluster ZNode 등록·조회·삭제
```

ZooKeeper 관리 명령은 topology와 SSH를 이용합니다. Arcus cluster 관리 명령은 SSH뿐 아니라 cluster topology의 `zookeeper` 주소를 이용해 ZooKeeper에 servicecode와 cache server mapping을 등록합니다.

## 로컬 환경 준비

arcusctl 실행 host에서 다음 항목을 확인합니다.

| 항목 | 용도 |
| --- | --- |
| `~/.ssh/id_rsa` | 원격 host에 접속할 RSA private key |
| `scp` | archive와 생성한 설정 파일 전송 |
| `wget` | community archive 다운로드 |
| 원격 host name 해석 | topology의 `address`에 적은 host에 접속 |
| 로컬 저장 공간 | archive와 배포 metadata 보관 |

arcusctl은 현재 운영체제 사용자의 이름을 SSH 사용자로 사용합니다. 다른 사용자명, 다른 private key 경로, 다른 SSH port는 현재 명령 option이나 설정 파일로 변경할 수 없습니다.

배포 전에 다음과 같이 key와 접속을 직접 확인하는 것을 권장합니다.

```sh
test -r ~/.ssh/id_rsa
ssh <host>
```

## 원격 환경 준비

모든 원격 host에는 arcusctl 실행 사용자와 같은 이름의 계정이 있어야 하며 SSH 22번 port로 접속할 수 있어야 합니다.

공통 요구사항은 다음과 같습니다.

- topology의 설치 경로와 data 경로를 만들고 수정할 권한
- archive를 해제할 `tar`
- 충분한 disk 공간
- topology에 선언한 모든 port를 사용할 수 있는 환경

ZooKeeper host에는 지원되는 Java runtime이 필요합니다. Arcus cache host에는 source archive의 dependency를 설치하고 `configure`, `make`, `make install`을 실행할 수 있는 shell, compiler와 build toolchain이 필요합니다.

운영체제 package와 Java·compiler version은 배포하려는 ZooKeeper 및 Arcus version의 요구사항도 함께 확인하세요.

## SSH 보안 주의사항

현재 arcusctl은 원격 host key를 별도로 검증하지 않고 SSH/SCP 연결을 허용합니다. 신뢰할 수 있는 관리 network에서 실행하고, 명령 실행 전에 host name과 address가 의도한 서버를 가리키는지 확인하세요.

Private key의 접근 권한을 최소화하고 arcusctl 실행 host에 불필요한 사용자가 접근하지 못하도록 관리해야 합니다.

## 로컬 관리 home

arcusctl은 기본적으로 `~/.arcusctl` 아래에 다운로드한 archive와 관리 대상 정보를 저장합니다. `home` 설정이나 `ARCUSCTL_HOME` 환경 변수로 위치를 변경할 수 있습니다.

```text
~/.arcusctl/
├── images/
│   ├── zookeeper/
│   ├── arcus-community/
│   └── arcus-enterprise/
└── clusters/
    ├── zk/<ensemble-name>/
    │   ├── meta.yml
    │   └── topology.yml
    └── arcus/<servicecode>/
        ├── meta.yml
        └── topology.yml
```

- `images/`에는 내려받거나 사용자가 준비한 source archive가 저장됩니다.
- `meta.yml`에는 version과 배포 시간이 저장됩니다.
- `topology.yml`에는 `deploy`에 사용한 topology 원본이 저장됩니다.

> [!IMPORTANT]
> `start`, `stop`, `status`, `list`, `delete`는 배포 시 저장한 metadata와 topology를 기준으로 동작합니다. 원래 topology 파일을 수정해도 이미 등록된 ensemble이나 cluster에는 반영되지 않습니다.

관리 home을 삭제하거나 다른 실행 host로 옮기면 arcusctl이 기존 원격 배포를 관리 대상으로 찾지 못할 수 있습니다. 실행 host를 이전할 때는 관리 home을 함께 보존하세요.

## 기본 운영 순서

ZooKeeper와 Arcus cluster 모두 설치와 process 실행이 분리되어 있습니다.

1. topology YAML을 작성합니다.
2. `deploy`로 archive, 설정과 관리 정보를 배포합니다.
3. `start`로 process를 실행합니다.
4. `status`로 대상별 상태를 확인합니다.
5. 필요하면 `list`로 현재 실행 host가 관리하는 대상 목록을 확인합니다.
6. 삭제하기 전에 `stop`을 실행하고 `status`를 다시 확인합니다.
7. `delete`로 등록 정보와 명령이 지정한 원격 파일을 제거합니다.

각 원격 작업은 topology에 선언된 대상을 순차적으로 처리합니다. 중간 host에서 오류가 발생하면 이미 처리된 대상은 그대로 남고 이후 대상은 실행되지 않을 수 있습니다.

## 운영 전 안전 점검

배포 전에 다음 내용을 확인하세요.

- 같은 host에서 설치 경로와 port가 기존 process와 충돌하지 않는지 확인합니다.
- ZooKeeper의 data 및 transaction log와 Arcus가 사용하는 중요 data를 별도로 백업합니다.
- topology의 host, port, directory와 servicecode가 운영 대상과 일치하는지 검토합니다.
- 원격 host 전체에 SSH 접속과 필요한 경로의 생성 권한이 있는지 확인합니다.
- 작업 중 오류가 발생하면 즉시 같은 명령을 반복하지 말고, 이미 처리된 host와 로컬 metadata·ZooKeeper ZNode를 먼저 확인합니다.

구체적인 topology와 명령 순서는 [ZooKeeper 운영 가이드](zk-guide.md)와 [Arcus cluster 운영 가이드](cluster-guide.md)를 참고하세요. 실패 상황은 [문제 해결](troubleshooting.md)에 정리되어 있습니다.
