# arcusctl 사용자 가이드 개편 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 현재 `develop` 코드와 일치하는 한국어 README 및 ZooKeeper·Arcus cluster 사용자 가이드를 제공한다.

**Architecture:** README는 짧은 진입점으로 유지하고, 실행 환경·설정·ZooKeeper·Arcus cluster·문제 해결을 책임별 Markdown 문서로 분리한다. 명령 구문은 Cobra 정의, topology는 Go validation과 sample YAML, 운영 주의사항은 실제 SSH·로컬 store·ZooKeeper 동작을 단일 진실 공급원으로 삼는다.

**Tech Stack:** Markdown, Go/Cobra CLI help, YAML topology samples, Git

## Global Constraints

- 신규·수정 문서는 한국어를 기본으로 작성한다.
- 제품명은 항상 `Arcus`로 표기한다.
- `docs/command-acl.md`는 수정하지 않으며 신규 핵심 문서 흐름에서 ACL을 다루지 않는다.
- 현재 구현된 동작만 문서화하고 아직 구현되지 않은 기능을 약속하지 않는다.
- 사용자에게 직접 영향을 주는 운영 제약은 경고하되 내부 코드 결함은 사용자 문서에 기록하지 않는다.
- 원격 서버나 ZooKeeper를 변경하는 `deploy`, `start`, `stop`, `delete` 명령을 검증 중 실행하지 않는다.
- 예제 명령은 저장소 root에서 빌드한 `./arcusctl`을 실행하는 형태로 통일한다.

## File Structure

- Modify: `README.md` — 프로젝트 소개, 설치, 핵심 사전 조건, 빠른 시작, 상세 문서 목차
- Create: `docs/getting-started.md` — 실행 환경, SSH 전제, 로컬 상태 저장 방식, 기본 운영 모델
- Modify: `docs/config-file.md` — 설정 파일 탐색, 환경 변수, `home`과 `zookeeper` 사용 범위
- Create: `docs/zk-guide.md` — ZooKeeper topology와 여섯 명령의 전체 수명주기
- Create: `docs/cluster-guide.md` — community/enterprise topology와 여섯 명령의 전체 수명주기
- Create: `docs/troubleshooting.md` — 사용자에게 노출되는 실패 증상과 안전한 확인·복구 절차
- Preserve: `docs/command-acl.md` — 변경 금지

---

### Task 1: README와 시작 안내

**Files:**
- Modify: `README.md`
- Create: `docs/getting-started.md`

**Interfaces:**
- Consumes: `cmd/root.go`, `cmd/zk/*.go`, `cmd/cluster/*.go`, `internal/config.go`, `internal/ssh/ssh.go`, `internal/store/store.go`
- Produces: 모든 상세 가이드가 링크할 공통 설치·사전 조건·상태 저장 설명

- [ ] **Step 1: 현재 CLI 진입점 확인**

Run:

```bash
GOCACHE=/tmp/arcusctl-go-build go run . --help
GOCACHE=/tmp/arcusctl-go-build go run . zk --help
GOCACHE=/tmp/arcusctl-go-build go run . cluster --help
```

Expected: root help에 `zk`, `cluster`가, 각 하위 help에 `deploy`, `start`, `stop`, `delete`, `list`, `status`가 표시된다.

- [ ] **Step 2: README를 저장소 진입점으로 개편**

`README.md`에 다음 순서로 내용을 작성한다.

1. `arcusctl`이 ZooKeeper ensemble과 Arcus cluster를 배포·운영하는 CLI라는 소개
2. release archive, `go install`, Docker의 기존 설치 방법
3. 실제 운영 명령에는 SSH 접속, `~/.ssh/id_rsa`, 동일 사용자 계정, 원격 권한이 필요하다는 짧은 사전 조건
4. `zk deploy → zk start → cluster deploy → cluster start`의 빠른 흐름
5. `getting-started.md`, `config-file.md`, `zk-guide.md`, `cluster-guide.md`, `troubleshooting.md` 링크
6. shell completion 안내

빠른 흐름에는 실제 hostname과 경로 대신 저장소의 `zk-sample-topology.yml`, `cluster-sample-topology.yml`을 사용한다.

- [ ] **Step 3: 시작 안내 작성**

`docs/getting-started.md`에 다음 절을 작성한다.

1. `실행 구조`: arcusctl 실행 호스트 → SSH/SCP → 원격 ZooKeeper/Arcus 호스트, cluster topology → ZooKeeper
2. `로컬 요구사항`: `ssh`, `scp`, `wget`, 읽을 수 있는 `~/.ssh/id_rsa`
3. `원격 요구사항`: 같은 사용자로 22번 포트 접속, topology 경로 생성 권한, `tar`, ZooKeeper용 Java, Arcus build용 shell/build toolchain
4. `SSH 동작`: 현재 사용자명과 RSA key를 사용하고 host key를 별도 검증하지 않는 현재 동작에 대한 보안 주의
5. `로컬 관리 홈`: 기본 `~/.arcusctl`, `images/`, `clusters/zk/`, `clusters/arcus/`
6. `상태 모델`: 배포 시 저장한 `meta.yml`과 `topology.yml`이 이후 명령 기준이며 원본 YAML 수정은 반영되지 않음
7. `운영 순서`: deploy는 설치·등록만 수행하고 start가 별도이며, 삭제 전 stop과 status 확인 필요
8. `안전 원칙`: topology path·port 충돌 확인, 배포 전 백업, 운영 명령의 순차·중단 가능성

- [ ] **Step 4: README 링크와 표기 확인**

Run:

```bash
test -f docs/getting-started.md
rg -n "docs/(getting-started|config-file|zk-guide|cluster-guide|troubleshooting)\.md" README.md
rg -n '\bARCUS\b' README.md docs/getting-started.md
git diff --check
```

Expected: 파일 확인과 링크 검색은 성공하고, 잘못된 대문자 제품명 검색은 출력이 없으며, whitespace 오류가 없다.

- [ ] **Step 5: README와 시작 안내 커밋**

```bash
git add README.md docs/getting-started.md
git commit -m "docs: add arcusctl getting started guide"
```

---

### Task 2: 설정 가이드 보완

**Files:**
- Modify: `docs/config-file.md`

**Interfaces:**
- Consumes: `internal/config.go`, root persistent flags, Viper `ARCUSCTL_` environment mapping
- Produces: 다른 가이드가 링크할 설정 탐색 순서와 관리 홈 변경 방법

- [ ] **Step 1: 실제 설정 입력 확인**

Inspect:

```bash
sed -n '1,120p' internal/config.go
sed -n '1,100p' cmd/root.go
```

Expected: `--config-file`, `zookeeper`, `home`, 기본 `~/.arcusctl`, `ARCUSCTL_` prefix를 확인한다.

- [ ] **Step 2: 설정 문서 재구성**

`docs/config-file.md`를 다음 내용으로 보완한다.

1. YAML 예제에 `zookeeper`와 `home`을 함께 표시
2. 설정 키 표에 기본값과 사용처 표시
3. `--config-file` 지정 파일 → 실행 파일 디렉터리의 `config.yaml` → 현재 디렉터리의 `config.yaml` 탐색 설명
4. `ARCUSCTL_ZOOKEEPER`, `ARCUSCTL_HOME` 예제와 환경 변수 우선 적용 설명
5. ZooKeeper/cluster 관리에서 `home`이 로컬 image와 topology snapshot 위치를 결정한다는 설명
6. cluster 배포·시작은 전역 `zookeeper`가 아니라 cluster topology의 `zookeeper` 값을 사용한다는 주의
7. `--verbose`가 상세 로그를 활성화한다는 짧은 안내

- [ ] **Step 3: 설정 예제와 코드 일치 확인**

Run:

```bash
rg -n "ARCUSCTL_(ZOOKEEPER|HOME)|--config-file|--verbose|~/.arcusctl" docs/config-file.md
rg -n '\bARCUS\b' docs/config-file.md
git diff --check
```

Expected: 모든 설정 입력이 검색되고, 잘못된 제품명 검색은 출력이 없으며, whitespace 오류가 없다.

- [ ] **Step 4: 설정 가이드 커밋**

```bash
git add docs/config-file.md
git commit -m "docs: expand arcusctl configuration guide"
```

---

### Task 3: ZooKeeper 사용자 가이드

**Files:**
- Create: `docs/zk-guide.md`

**Interfaces:**
- Consumes: `zk-sample-topology.yml`, `internal/topology/zk.go`, `internal/zk/*.go`, `cmd/zk/*.go`
- Produces: ZooKeeper ensemble의 topology reference와 운영 수명주기

- [ ] **Step 1: 명령 구문과 topology 필드 확인**

Run:

```bash
for command in deploy start stop delete list status; do GOCACHE=/tmp/arcusctl-go-build go run . zk "$command" --help; done
sed -n '1,180p' zk-sample-topology.yml
```

Expected: 두 positional argument를 받는 `deploy`, `--node`를 받는 start/stop, 이름만 받는 delete/status, 인자가 없는 list를 확인한다.

- [ ] **Step 2: topology reference 작성**

`docs/zk-guide.md`에 `name`, `path`, `servers[].myid`, `servers[].address`, `global_config`, node `config`를 표로 설명한다. Address 형식은 `<host>:<clientPort>:<quorumPort>:<electionPort>`로 표시한다.

설정 병합은 global 값을 기본으로 node 값이 덮어쓰며 다음 기본값을 명시한다.

- `tick_time`: `2000`
- `init_limit`: `10`
- `sync_limit`: `5`
- `data_log_dir`: 생략하면 `data_dir`

실제 데이터 경로는 각 node에 대해 `<data_dir>/zk<myid>`와 `<data_log_dir>/zk<myid>`가 된다고 설명한다.

- [ ] **Step 3: 여섯 명령의 수명주기 작성**

다음 구문과 동작을 순서대로 작성한다.

```bash
./arcusctl zk deploy <version> <topology.yml>
./arcusctl zk start <ensemble-name>
./arcusctl zk start <ensemble-name> --node <myid>
./arcusctl zk status <ensemble-name>
./arcusctl zk list
./arcusctl zk stop <ensemble-name>
./arcusctl zk stop <ensemble-name> --node <myid>
./arcusctl zk delete <ensemble-name>
```

각 명령에는 입력, 실제 수행 작업, 성공 후 상태를 설명한다. 특히 다음을 인접한 경고로 둔다.

- deploy는 archive 설치와 설정 생성 후 로컬 metadata만 저장하고 process를 시작하지 않음
- 전체 start/stop은 topology 순서로 실행하며 중간 오류에서 중단됨
- status는 서버별 `zkServer.sh status` 결과이고 list는 로컬 관리 목록임
- delete는 모든 node 중지를 요구하며 `topology.path` 전체와 각 `<data_dir>/zk<myid>`를 제거함
- 별도 `data_log_dir` 사용 시 transaction log 경로의 보존·정리 여부를 운영자가 확인해야 함
- 배포·삭제 전에 같은 host의 path와 port 충돌, 데이터 백업을 확인해야 함

- [ ] **Step 4: 코드 및 sample과 대조**

Run:

```bash
rg -n "zk (deploy|start|status|list|stop|delete)|--node" docs/zk-guide.md
rg -n "tick_time|init_limit|sync_limit|data_dir|data_log_dir|properties" docs/zk-guide.md
rg -n '\bARCUS\b' docs/zk-guide.md
git diff --check
```

Expected: 모든 명령과 topology 설정이 검색되고, 잘못된 제품명 검색은 출력이 없으며, whitespace 오류가 없다.

- [ ] **Step 5: ZooKeeper 가이드 커밋**

```bash
git add docs/zk-guide.md
git commit -m "docs: add ZooKeeper lifecycle guide"
```

---

### Task 4: Arcus cluster 사용자 가이드

**Files:**
- Create: `docs/cluster-guide.md`

**Interfaces:**
- Consumes: `cluster-sample-topology.yml`, `internal/topology/cluster.go`, `internal/cluster/*.go`, `cmd/cluster/*.go`
- Produces: community/enterprise Arcus cluster topology reference와 운영 수명주기

- [ ] **Step 1: 명령 구문과 topology 필드 확인**

Run:

```bash
for command in deploy start stop delete list status; do GOCACHE=/tmp/arcusctl-go-build go run . cluster "$command" --help; done
sed -n '1,180p' cluster-sample-topology.yml
```

Expected: start/stop의 상호 배타적인 `--node`와 `--group`, delete의 `--purge`, topology의 community/enterprise 예제를 확인한다.

- [ ] **Step 2: topology 및 edition reference 작성**

`docs/cluster-guide.md`에 `servicecode`, `path`, `zookeeper`, `servers[].address`, global/node `options`를 표로 설명한다. 모든 서버에 `group`이 없으면 community, 모든 서버에 있으면 enterprise이고 혼합할 수 없음을 명시한다.

Enterprise `group.name`, `group.role`, `group.port` 표와 다음 검증 규칙을 포함한다.

- group마다 master 정확히 1개
- group마다 slave 최대 1개
- role은 `master` 또는 `slave`
- group port는 `1`부터 `65535`

`-p`, `-P`, `-z`, `-d`는 arcusctl이 구성하므로 topology `options`에서 지정하지 않도록 경고한다.

- [ ] **Step 3: deploy와 ZooKeeper 등록 설명 작성**

다음을 문서화한다.

- community archive는 release URL에서 내려받아 `<home>/images/arcus-community/`에 보관
- enterprise archive는 `<home>/images/arcus-enterprise/arcus-memcached-<version>.tar.gz`에 미리 배치
- 원격 설치 경로는 `<path>/<version>`이며 host마다 한 번 빌드
- community는 `/arcus`, enterprise는 `/arcus_repl` 아래 cache/client/mapping/group ZNode를 구성
- deploy 완료 후 별도 start 필요
- 설치나 ZNode 등록 중 실패하면 자동 rollback을 전제하지 않고 원격 경로, ZNode, 로컬 metadata를 각각 확인

- [ ] **Step 4: start·status·list·stop·delete 설명 작성**

다음 구문과 선택 규칙을 작성한다.

```bash
./arcusctl cluster start <servicecode>
./arcusctl cluster start <servicecode> --node <address>
./arcusctl cluster start <servicecode> --group <group-name>
./arcusctl cluster status <servicecode>
./arcusctl cluster list
./arcusctl cluster stop <servicecode>
./arcusctl cluster stop <servicecode> --node <address>
./arcusctl cluster stop <servicecode> --group <group-name>
./arcusctl cluster delete <servicecode>
./arcusctl cluster delete <servicecode> --purge
```

Community는 `--node`, enterprise는 `--group`만 허용하고 두 flag는 함께 쓸 수 없음을 명시한다. Enterprise 전체/group 시작은 master 우선, 중지는 slave 우선임을 설명한다.

Status는 PID file path 기반 `PROCESS_STATUS`와 deploy가 만든 mapping 기반 `ZK_REGISTERED`를 구분한다. List는 로컬 metadata만 표시한다. Delete는 모든 node 중지 후 ZNode와 로컬 metadata를 제거하며, `--purge`만 원격 `<path>/<version>`을 지우고 같은 host·path·version을 다른 관리 cluster가 쓰면 건너뛴다고 설명한다.

- [ ] **Step 5: 코드 및 sample과 대조**

Run:

```bash
rg -n "cluster (deploy|start|status|list|stop|delete)|--node|--group|--purge" docs/cluster-guide.md
rg -n "servicecode|zookeeper|global_config|options|master|slave|PROCESS_STATUS|ZK_REGISTERED" docs/cluster-guide.md
rg -n '\bARCUS\b' docs/cluster-guide.md
git diff --check
```

Expected: 모든 명령, flag, topology 및 status 항목이 검색되고, 잘못된 제품명 검색은 출력이 없으며, whitespace 오류가 없다.

- [ ] **Step 6: Arcus cluster 가이드 커밋**

```bash
git add docs/cluster-guide.md
git commit -m "docs: add Arcus cluster lifecycle guide"
```

---

### Task 5: 문제 해결과 전체 검증

**Files:**
- Create: `docs/troubleshooting.md`
- Modify: `README.md`
- Modify if needed for cross-links only: `docs/getting-started.md`, `docs/config-file.md`, `docs/zk-guide.md`, `docs/cluster-guide.md`
- Preserve: `docs/command-acl.md`

**Interfaces:**
- Consumes: 앞선 네 작업의 문서, 명령 오류 문자열, recovery guide 출력, 로컬 store 경로
- Produces: 증상별 안전한 진단 흐름과 상호 연결된 최종 문서 세트

- [ ] **Step 1: 문제 해결 문서 작성**

`docs/troubleshooting.md`를 다음 증상 중심 절로 작성한다.

1. `SSH 연결 또는 key 읽기 실패`: 현재 사용자, `~/.ssh/id_rsa`, 22번 포트, 원격 권한을 확인
2. `archive 다운로드 실패`: 로컬 `wget`, 네트워크, version, `<home>/images/`의 불완전 파일을 확인
3. `enterprise archive not found`: 정확한 filename과 `arcus-enterprise` 디렉터리 확인
4. `already exists`: 로컬 `clusters/` metadata와 ZooKeeper servicecode path를 구분해 확인
5. `부분 배포`: 명령이 출력한 설치 host, 원격 install path, ZNode, 로컬 `meta.yml` 존재 여부를 각각 확인하고 무조건 재실행하지 않음
6. `status와 실제 상태 불일치`: list/local metadata, mapping 등록, process 상태가 서로 다른 신호임을 설명
7. `start/stop 중간 실패`: 순차 실행이므로 앞선 node와 이후 node를 나눠 확인
8. `delete 거부`: 모든 process 중지와 topology 경로 존재 확인
9. `안전한 수동 정리`: 정확한 대상 path와 backup을 확인하고 arcusctl 출력의 recovery guide를 우선 사용

원격 삭제 command를 일반화해 복사하도록 제공하지 말고, 사용자가 topology와 현재 상태를 먼저 확인하도록 안내한다.

- [ ] **Step 2: 문서 상호 링크 정리**

README와 각 상세 가이드의 상단 또는 하단에 다음 관련 링크를 추가한다.

- 시작 안내 ↔ 설정 가이드
- 시작 안내 → ZooKeeper 가이드 → Arcus cluster 가이드
- ZooKeeper/cluster 가이드 → 문제 해결
- 문제 해결 → 설정·ZooKeeper·cluster 가이드

ACL 가이드는 수정하지 않는다.

- [ ] **Step 3: 전체 CLI help 대조**

Run:

```bash
GOCACHE=/tmp/arcusctl-go-build go run . --help
for scope in zk cluster; do
  GOCACHE=/tmp/arcusctl-go-build go run . "$scope" --help
  for command in deploy start stop delete list status; do
    GOCACHE=/tmp/arcusctl-go-build go run . "$scope" "$command" --help
  done
done
```

Expected: 모든 help가 성공하고 문서에 적은 positional argument와 flag가 일치한다.

- [ ] **Step 4: 링크·표기·ACL 비변경 검증**

Run:

```bash
test -f docs/getting-started.md
test -f docs/config-file.md
test -f docs/zk-guide.md
test -f docs/cluster-guide.md
test -f docs/troubleshooting.md
rg -n '\]\([^)]*\.md(#[^)]*)?\)' README.md docs/getting-started.md docs/config-file.md docs/zk-guide.md docs/cluster-guide.md docs/troubleshooting.md
rg -n '\bARCUS\b' README.md docs/getting-started.md docs/config-file.md docs/zk-guide.md docs/cluster-guide.md docs/troubleshooting.md
git diff develop -- docs/command-acl.md
git diff --check
```

Expected: 모든 파일이 존재하고 Markdown 링크가 확인 가능하다. 잘못된 제품명 검색과 ACL diff는 출력이 없고 whitespace 오류가 없다.

- [ ] **Step 5: 프로젝트 검증 실행**

Run:

```bash
GOCACHE=/tmp/arcusctl-go-build go test ./...
```

Expected: 모든 package가 통과한다. `internal/zk`, `internal/cluster`, `cmd/zk`, `cmd/cluster`에는 test file이 없으므로 help와 code 대조 결과도 완료 조건에 포함한다.

- [ ] **Step 6: 최종 문서 커밋**

```bash
git add README.md docs/getting-started.md docs/config-file.md docs/zk-guide.md docs/cluster-guide.md docs/troubleshooting.md
git commit -m "docs: complete zk and cluster operations guide"
```

- [ ] **Step 7: PR 직전 변경 범위 확인**

Run:

```bash
git status --short --branch
git diff --stat develop...HEAD
git log --oneline develop..HEAD
```

Expected: 작업 tree가 깨끗하고 변경 파일은 설계·계획 문서, README, 신규 사용자 가이드, 설정 가이드뿐이며 ACL 문서 변경은 없다.
