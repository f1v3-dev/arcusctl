# arcusctl 사용자 가이드 개편 설계

## 목적

`develop` 브랜치에 구현된 ZooKeeper ensemble 및 Arcus cluster 관리 기능을 실제 코드 동작에 맞춰 문서화한다. JaM2in의 Arcus 개발·운영팀이 명령 참조와 운영 가이드로 사용할 수 있어야 하며, arcusctl을 처음 접하는 오픈소스 사용자도 설치부터 배포와 삭제까지 순서대로 따라갈 수 있어야 한다.

제품명은 모든 신규·수정 문서에서 `Arcus`로 표기한다.

## 대상 독자

- Arcus와 arcusctl을 개발하거나 운영하는 JaM2in 구성원
- ZooKeeper와 Arcus cluster를 처음 배포하는 오픈소스 사용자
- 장애나 부분 실패 상황에서 arcusctl의 동작 범위를 확인하려는 운영자

문서는 한국어를 기본으로 작성한다. 명령어, 옵션, 파일명, 설정 키, 코드 식별자는 실제 입력 형태를 유지한다.

## 범위

다음 기능을 문서화한다.

- arcusctl 설치 및 실행 환경
- 전역 설정 파일과 환경 변수
- ZooKeeper topology 작성과 `deploy`, `start`, `stop`, `delete`, `list`, `status`
- Arcus cluster topology 작성과 `deploy`, `start`, `stop`, `delete`, `list`, `status`
- community 및 enterprise edition의 동작 차이
- SSH, 다운로드, 원격 설치, 로컬 메타데이터, ZooKeeper 연동에서 발생할 수 있는 사용자 관점의 문제 해결

다음은 범위에서 제외한다.

- ACL 기능의 신규 문서화 또는 기존 `docs/command-acl.md` 수정
- 구현 변경이나 결함 수정
- 코드 내부 결함의 사용자 문서 공개
- 아직 구현되지 않은 명령이나 향후 동작에 대한 약속

코드 검토 중 발견되는 내부 결함은 사용자 가이드와 분리하여 작업 완료 보고에서 저장소 관리자에게 전달한다. 현재 구현이 사용자에게 직접 부과하는 제약과 운영 위험은 문서에 명확히 경고한다.

## 정보 구조

### `README.md`

저장소의 진입점으로 간결하게 유지한다.

- arcusctl 소개와 지원 범위
- 설치 방법
- 실행 전 핵심 사전 조건
- ZooKeeper ensemble과 Arcus cluster를 관리하는 전체 순서
- 빠른 시작 및 상세 가이드 링크
- 기존 ACL 문서는 삭제하거나 수정하지 않지만 신규 핵심 흐름에는 포함하지 않음

### `docs/getting-started.md`

첫 실행 전 필요한 환경과 arcusctl의 상태 관리 방식을 설명한다.

- 로컬 및 원격 호스트 요구사항
- 현재 사용자와 SSH 키를 이용한 접속 방식
- SSH/SCP, 다운로드 도구, 원격 shell과 압축 해제·빌드 환경
- 기본 관리 홈과 image/cluster 메타데이터 디렉터리
- 배포 시 저장된 topology가 이후 명령의 기준이 된다는 점
- 배포와 프로세스 시작이 분리되어 있다는 점

### `docs/config-file.md`

기존 문서를 유지하면서 현재 설정 구현과 맞도록 보완한다.

- 설정 파일 탐색 순서와 `--config-file`
- `ARCUSCTL_` 환경 변수 우선순위
- `zookeeper`와 `home` 설정
- 전역 `zookeeper` 설정과 cluster topology 내부 `zookeeper` 값의 사용처 구분

### `docs/zk-guide.md`

ZooKeeper ensemble의 수명주기를 하나의 흐름으로 설명한다.

- topology 필드와 global/node 설정 병합
- sample topology 기반 작성 예시
- `deploy`의 검증, 확인, 다운로드, 설치, 로컬 등록 과정
- 전체 또는 `--node <myid>` 단위의 `start`와 `stop`
- `status` 출력의 의미
- 로컬 관리 목록인 `list`
- 중지 확인과 원격 파일 제거를 수행하는 `delete`
- 순차 실행, 부분 설치, 경로 충돌, 별도 `data_log_dir` 등 운영 주의사항

### `docs/cluster-guide.md`

Arcus cluster의 edition 판별부터 삭제까지 설명한다.

- community/enterprise topology 규칙
- sample topology 기반 작성 예시
- archive 확보, 서버별 빌드·설치, ZooKeeper ZNode 등록을 수행하는 `deploy`
- community의 `--node`, enterprise의 `--group` 선택 규칙
- enterprise 시작 시 master 우선, 중지 시 slave 우선 순서
- PID 파일 기반 프로세스 제어
- `PROCESS_STATUS`와 `ZK_REGISTERED`의 의미
- 로컬 관리 목록인 `list`
- ZNode 제거 및 선택적 설치 경로 제거를 수행하는 `delete --purge`
- 공유 설치 경로, 순차 실행, 부분 실패, ZooKeeper 연결 관련 운영 주의사항

### `docs/troubleshooting.md`

코드가 실제로 출력하거나 유발할 수 있는 증상을 사용자 행동 중심으로 정리한다.

- SSH 접속·키·권한 문제
- archive 다운로드 또는 enterprise archive 탐색 실패
- 원격 디렉터리와 포트 충돌
- ZooKeeper 연결 및 servicecode 중복
- 부분 배포 이후 원격 파일·ZNode·로컬 메타데이터 확인
- `status`, `list`, 실제 프로세스 상태의 차이
- 삭제 전 프로세스 중지와 데이터 백업 주의

## 작성 원칙

- 명령 구문은 Cobra의 `Use`, 인자 수, 실제 flag 정의와 일치시킨다.
- topology 설명은 Go 구조체의 YAML 태그와 validation 로직을 기준으로 한다.
- 예시는 `zk-sample-topology.yml`, `cluster-sample-topology.yml`과 일치시킨다.
- 출력 예시는 실제 코드에서 보장되는 내용만 제시하고 호스트별 상세 출력은 필요한 경우 축약한다.
- `deploy`가 자동으로 프로세스를 시작하지 않는 점을 두 가이드 모두에서 강조한다.
- `list`는 원격 환경이나 ZooKeeper의 실시간 목록이 아닌 로컬 메타데이터 목록임을 명시한다.
- cluster의 `ZK_REGISTERED`는 배포 시 생성된 mapping 존재 여부이며 프로세스 생존 여부와 다르다는 점을 명시한다.
- 파괴적 명령에는 대상 경로, 중지 요구사항, 확인 프롬프트, `--purge` 효과를 인접한 위치에 경고한다.
- 부분 실패 시 자동 rollback을 전제하지 않으며 명령 출력과 저장 위치를 바탕으로 상태를 점검하도록 안내한다.
- ACL 문서는 링크 정리 과정에서도 내용을 변경하지 않는다.

## 검증

- `go test ./...`로 문서 변경 이후 프로젝트의 기존 검증을 수행한다.
- root, `zk`, `cluster` 및 각 하위 명령의 `--help` 출력과 문서 구문을 대조한다.
- sample topology의 필드와 문서 표를 대조한다.
- README와 `docs/` 안의 상대 링크가 실제 파일을 가리키는지 검사한다.
- `rg`로 신규·수정 문서의 잘못된 제품명 표기와 ACL 문서 변경 여부를 확인한다.
- `git diff --check`로 Markdown의 공백 오류를 확인한다.

원격 서버나 ZooKeeper에 영향을 주는 실제 배포·시작·중지·삭제 명령은 문서 검증 과정에서 실행하지 않는다.

## 완료 기준

- README만 읽어도 arcusctl의 목적, 설치 방법, 실행 전 조건, 다음에 읽을 문서를 찾을 수 있다.
- 신규 사용자가 ZooKeeper ensemble을 배포하고 시작·확인·중지·삭제하는 순서를 따라갈 수 있다.
- 신규 사용자가 community 또는 enterprise Arcus cluster topology를 작성하고 전체 수명주기를 수행할 수 있다.
- 운영자가 각 명령의 범위, 로컬 상태 저장 방식, 실패 시 확인할 위치, 파괴적 동작을 찾을 수 있다.
- 모든 명령, option, topology 필드가 현재 `develop` 코드와 일치한다.
- 기존 ACL 문서는 변경되지 않는다.
