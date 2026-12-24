# Mission 4-2 · 내 서버에 아무나 못 들어오게 문단속하기

여럿이 함께 쓰는 리눅스 서버에 아무나 들어와 설정이나 비밀 키를 건드리지 못하게, 바깥에서 들어오는 길을 포트(접속할 프로그램을 고르는 번호) 두 개로 줄이고 관리자, 개발자, 테스터가 다룰 수 있는 범위를 나눈 기록입니다. 마지막에는 제공된 애플리케이션을 일반 계정으로 실행해 실행 점검 5단계를 모두 통과시켰습니다.

## 한눈에 보기

| 항목 | 내용 |
| --- | --- |
| 만든 것 | SSH, 방화벽, 계정, 권한 설정과 [수행 내역서](docs/worklog.md) 1건(작업 순서, 명령과 출력, 문제 해결, 체크리스트) |
| 사용 기술 | Ubuntu, SSH, UFW(방화벽 도구), 사용자와 그룹, `chmod`, `setfacl`, sudoers, 환경 변수 |
| 확인한 환경 | Docker 컨테이너 서버 1대(Ubuntu 22.04.5 LTS)와 바깥 컴퓨터 역할 1대, 2026-12-23 |
| 필수 요구사항 | 달성표의 필수 34개 중 33개 충족, 1개 일부 충족(기존 실습 서버를 이어 쓰지 않고 새 컨테이너로 구성) |
| 보너스 과제 | 1개 중 1개 완료 (방화벽 규칙과 접근 제어 목록을 되돌렸다가 다시 적용) |
| 실행 점검 | 5단계 모두 통과, `Agent READY`, `0.0.0.0:15034`에서 접속 대기 |
| 결과 링크 | [체크리스트 19항목](docs/worklog.md#8-최종-점검과-체크리스트), [되돌리기 절차](docs/worklog.md#3-되돌리기-절차) |

## 둘러보는 순서

위에서부터 차례로 보면 바깥에서 들어오는 문, 계정별 권한, 앱 실행으로 이어집니다. 제공 애플리케이션은 저장소에 없으므로, 실행 점검 통과는 [실행 기록](#실행-기록)의 출력이 근거입니다.

| # | 볼 것 | 핵심 |
| --- | --- | --- |
| 1 | [SSH 접속 보안](#ssh-접속-보안) | SSH(서버에 원격으로 접속하는 통로) 포트를 22에서 20022로 옮기고 root의 원격 로그인을 막았습니다. 전에는 같은 키로 들어가던 root가 지금은 거부됩니다. |
| 2 | [방화벽](#방화벽) | 들어오는 접속은 모두 막고 두 포트만 열었습니다. 바깥에서 65535개 포트를 전부 검사해도 20022와 15034만 열려 있습니다. |
| 3 | [계정과 그룹](#계정과-그룹) | 관리자, 개발자, 테스터 계정을 공용 그룹과 핵심 그룹에 나눠 넣었습니다. agent-admin이 sudo로 할 수 있는 일은 방화벽 상태 보기뿐입니다. |
| 4 | [접근 허용과 거부](#접근-허용과-거부) | 테스터는 공용 자료를 읽을 수만 있고 키 파일과 로그 폴더는 열지 못합니다. 테스터 한 명만 읽기로 두려고 접근 제어 목록(ACL)을 썼습니다. |
| 5 | [환경 변수와 키 파일](#환경-변수와-키-파일) | 경로 3개와 포트를 환경 변수 4개에 고정했고, 경로는 모두 절대 경로입니다. 키 값은 문서와 명령 기록에 남기지 않았습니다. |
| 6 | [실행 점검](#실행-점검) | root가 아닌 agent-admin으로 앱을 켜서 점검 5단계를 모두 통과했습니다. 마지막에 Agent READY가 나오고 15034번에서 접속을 기다립니다. |
| 7 | [되돌렸다가 다시 적용](#보너스-되돌렸다가-다시-적용) | 방화벽 규칙과 접근 제어 목록을 지웠다가 다시 넣었습니다. 지운 동안에는 새 접속이 막히고 테스터가 파일을 만들 수 있었습니다(보너스). |

### 짧은 시연

실습 서버를 다시 만드는 것이 아니라, 방화벽의 기본 차단 설정과 접근 제어 목록의 효과를 새 컨테이너에서 보여 주는 명령 6개입니다. Docker와 인터넷 연결이 필요합니다. 첫 줄로 들어간 컨테이너는 버리는 것이라 root인 채로 나머지를 차례로 입력합니다.

```bash
docker run --rm -it --cap-add NET_ADMIN ubuntu:22.04 bash
apt-get update -qq && apt-get install -y -qq sudo acl ufw > /dev/null
ufw allow 20022/tcp; ufw allow 15034/tcp; ufw enable; ufw status verbose
groupadd agent-common; useradd -G agent-common agent-test; install -d -m 2770 -g agent-common /srv/upload_files
sudo -u agent-test touch /srv/upload_files/before; echo "exit=$?"
setfacl -m u:agent-test:r-x /srv/upload_files; sudo -u agent-test touch /srv/upload_files/after
```

- 셋째 줄까지: 패키지를 설치하고 방화벽을 켭니다. `Default: deny (incoming), allow (outgoing), deny (routed)`와 `20022/tcp`, `15034/tcp` 허용 두 줄이 나옵니다.
- 다섯째 줄: 테스터 계정도 공용 그룹이라 파일이 만들어져 `exit=0`이 나옵니다.
- 여섯째 줄: `touch: cannot touch '/srv/upload_files/after': Permission denied`. 접근 제어 목록 한 줄로 테스터의 쓰기가 막혔습니다.

2026-12-24(한국 시각)에 `ubuntu:22.04`의 새 컨테이너(Ubuntu 22.04.5 LTS, ufw 0.36.1, acl 2.3.1, sudo 1.9.9, Docker 29.10.1)에서 확인했습니다. 끝나면 `exit`를 입력합니다. 컨테이너는 바로 지워집니다.

## 요구사항 달성표

과제에 적힌 요구사항을 옮기고, 실제 출력과 확인할 곳을 붙였습니다. O는 충족, △는 일부 충족, X는 하지 않은 것입니다. 체크리스트로 확인하는 결과물 7가지는 기능 표의 SSH, 방화벽, 계정, 디렉토리 줄에 담았습니다.

### 최종 결과물

| 요구사항 | 달성 | 실제 결과 | 확인할 곳 |
| --- | --- | --- | --- |
| 수행 내역서 1건: 요구사항 1~7의 설정과 확인 명령어를 작업 순서대로 기록 | O | 단계 0~35와 작업 순서 표 | [내역서](docs/worklog.md), [작업 순서](docs/worklog.md#2-작업-순서) |
| 체크리스트: 항목, 확인 명령어, 결과 3열 표이고 전 항목 통과 | O | 19개 항목 모두 통과, 판정 근거 줄을 함께 적음 | [체크리스트](docs/worklog.md#8-최종-점검과-체크리스트) |
| 되돌리기 절차는 설정을 바꾸기 전에 적은 것 그대로 싣기 | O | 변경 전과 최종 점검의 지문이 `0a21e8c1`로 시작해 같음 | [절차](docs/worklog.md#3-되돌리기-절차) |
| 방화벽 도구, 절대 경로, 키 값 제외의 이유를 설명으로 작성 | O | UFW 선택, 상대 경로는 `ls: cannot access 'upload_files': No such file or directory` | [이유](#세-가지-선택의-이유), [5장](docs/worklog.md#5-선택의-이유) |
| GitHub 저장소, Markdown, 출력은 텍스트 코드 블록, 키와 암호 없음 | O | `README.md`와 `docs/worklog.md`, 스크린샷 없음 | [저장소](https://github.com/Pikachu141695/Mission4-2), [내역서](docs/worklog.md) |

### 기능 요구 사항

| 요구사항 | 달성 | 실제 결과 | 확인할 곳 |
| --- | --- | --- | --- |
| SSH: 접속 포트를 20022로 변경, 설정 값과 리슨 상태를 둘 다 확인 | O | `port 20022`, `LISTEN 0      128       0.0.0.0:20022 0.0.0.0:*` | [기록](#ssh-접속-보안), [단계 7](docs/worklog.md#단계-7-sshd-설정-변경) |
| SSH: root 원격 로그인 차단 | O | `permitrootlogin no`, `root@m42-server: Permission denied (publickey,password).` | [기록](#ssh-접속-보안), [단계 8](docs/worklog.md#단계-8-새-접속으로-점검) |
| SSH: 바꾸기 전에 20022 허용 추가, 설정 백업과 `sshd -t` 문법 검사 | O | 허용 08:46:23, 포트 변경 08:46:26, 검사 결과 `exit=0` | [단계 6](docs/worklog.md#단계-6-방화벽-허용-규칙-먼저-추가), [단계 7](docs/worklog.md#단계-7-sshd-설정-변경) |
| SSH: 접속을 닫지 않고 새 접속으로 점검, 암호를 설정한 일반 계정 고려 | O | 접속 A를 둔 채 B를 키로 접속. 암호 접속은 단계 34에서 확인, `Accepted password for labuser` | [단계 8](docs/worklog.md#단계-8-새-접속으로-점검), [단계 34](docs/worklog.md#단계-34-로그인-방식과-재시작-뒤에-남는-설정) |
| 방화벽: 20022/tcp와 15034/tcp만 인바운드 허용, 둘뿐인 것 확인 | O | `Default: deny (incoming), allow (outgoing), deny (routed)`, `Not shown: 65533 filtered ports` | [기록](#방화벽), [단계 22](docs/worklog.md#단계-22-바깥에서-본-포트) |
| 방화벽: 켜기 전에 두 포트의 허용 규칙을 먼저 추가 | O | 규칙 추가 08:46:23~24, 켜기 08:46:31 | [단계 6](docs/worklog.md#단계-6-방화벽-허용-규칙-먼저-추가), [단계 10](docs/worklog.md#단계-10-방화벽-켜기) |
| 방화벽: UFW와 firewalld 중 하나를 고르고 이유 적기, 나머지는 미설치 | O | `ufw: install ok installed`, `firewalld: unknown ok not-installed` | [이유](#세-가지-선택의-이유), [단계 33](docs/worklog.md#단계-33-설계를-바꿨을-때) |
| 계정 3개(agent-admin, agent-dev, agent-test)와 그룹 2개의 소속 확인 | O | `agent-core:x:1005:agent-admin,agent-dev` (admin이 핵심 그룹) | [기록](#계정과-그룹), [단계 11](docs/worklog.md#단계-11-계정과-그룹) |
| agent-admin은 암호 없이 `sudo ufw status`만, `visudo -cf` 문법 검사 | O | `/etc/sudoers.d/agent-admin: parsed OK`, `ufw disable`은 `sudo: a password is required` | [기록](#계정과-그룹), [단계 12](docs/worklog.md#단계-12-sudoers-규칙) |
| 기준 디렉토리 아래 `upload_files`, `api_keys`와 `/var/log/agent-app` 만들기 | O | `drwxrws--- 2770 agent-admin:agent-common /home/agent-admin/agent-app/upload_files` | [기록](#접근-제어-목록과-권한), [단계 13](docs/worklog.md#단계-13-디렉토리와-통과-권한) |
| `upload_files`는 공용 그룹이 읽고 씀 (접근 허용 화면) | O | `agent-dev`가 쓴 `final check`를 `agent-test`가 읽음 | [기록](#접근-허용과-거부) |
| `agent-test`만 읽기: `setfacl` 설정, `getfacl` 확인, 기본 접근 제어 목록 | O | `user:agent-test:r-x`, `default:user:agent-test:r-x` | [기록](#접근-제어-목록과-권한), [단계 14](docs/worklog.md#단계-14-upload_files-접근-제어-목록) |
| 그룹 권한만으로 안 되는 이유와 접근 제어 목록이 더해 주는 것 | O | 그룹 항목으로는 만들기 성공, 계정 항목은 `Permission denied` | [설명](#그룹-권한만으로-agent-test만-읽기로-둘-수-없는-이유) |
| `api_keys`와 로그 디렉토리는 핵심 그룹만 읽고 씀 | O | `drwxrws--- 2770 agent-admin:agent-core /var/log/agent-app` | [기록](#접근-제어-목록과-권한), [단계 13](docs/worklog.md#단계-13-디렉토리와-통과-권한) |
| 핵심 그룹이 아닌 계정의 키 디렉토리와 로그 디렉토리 접근 거부 | O | `ls: cannot open directory '/var/log/agent-app': Permission denied` | [기록](#접근-허용과-거부), [단계 16](docs/worklog.md#단계-16-보안-디렉토리-접근-거부) |
| 환경 변수 4종(AGENT_HOME, PORT, UPLOAD_DIR, KEY_PATH)을 절대 경로로 | O | `AGENT_PORT=15034`, `AGENT_KEY_PATH=/home/agent-admin/agent-app/api_keys` | [기록](#환경-변수와-키-파일), [단계 17](docs/worklog.md#단계-17-환경-변수) |
| 새 셸에서 4종이 읽힘, 홈 아래 경로라 통과 권한 열기 | O | `AGENT_HOME=/home/agent-admin/agent-app`, `group:agent-common:--x` | [단계 17](docs/worklog.md#단계-17-환경-변수), [단계 13](docs/worklog.md#단계-13-디렉토리와-통과-권한) |
| 키 파일 `$AGENT_HOME/api_keys/secret.key`에 정해진 시험 값 한 줄 | O | `1 19 /home/agent-admin/agent-app/api_keys/secret.key`, 앱이 `correct key string` 확인 | [기록](#환경-변수와-키-파일), [단계 18](docs/worklog.md#단계-18-키-파일) |
| 키 파일 권한은 핵심 그룹까지, 키 값은 내역서와 명령 기록에 안 남김 | O | `640 agent-admin:agent-core`, 명령 기록에서 값이 나온 줄 0개 | [기록](#환경-변수와-키-파일), [5-3](docs/worklog.md#5-3-키-값을-기록에서-제외한-이유) |
| 장비에 맞는 실행 파일을 `$AGENT_HOME` 바로 아래 두고 agent-admin으로 실행 | O | `agent-app-linux-x86`, `... Running as service user 'agent-admin' (uid=1001)` | [기록](#실행-점검), [단계 19](docs/worklog.md#단계-19-실행-파일-배치) |
| 점검 5단계(계정, 환경, 파일, 포트, 로그) 통과, `Agent READY`와 15034 리슨 | O | `All Boot Checks Passed!`, `LISTEN 0      1         0.0.0.0:15034 0.0.0.0:*` | [기록](#실행-점검), [멈추는 경우](docs/worklog.md#단계-20-실행-점검이-멈추는-경우) |
| `ps -u agent-admin`에 애플리케이션 프로세스 둘 | O | 766(본 프로세스)과 767(작업 프로세스) | [기록](#실행-점검), [세는 법](#앱-프로세스-둘과-세는-방법) |

### 제약 사항과 개발 환경

| 요구사항 | 달성 | 실제 결과 | 확인할 곳 |
| --- | --- | --- | --- |
| 일반 계정(역할 그룹 밖)으로 작업, 필요할 때만 `sudo`, 권한 확인은 `sudo -u` | O | `uid=1000(labuser) gid=1000(labuser) groups=1000(labuser),27(sudo)` | [환경](#실습-환경), [단계 3](docs/worklog.md#단계-3-변경-전-상태) |
| 애플리케이션을 root로 실행하지 않음 | O | 앱 프로세스의 `CapEff`가 `0000000000000000`(관리자 권한 없음) | [설명](#목표-5-애플리케이션이-일반-계정으로-실행되는-데-필요한-조건), [단계 24](docs/worklog.md#단계-24-일반-계정으로-실행한-앱의-권한-한계) |
| 제공된 애플리케이션을 고치지 않고 서버 설정으로 통과 | O | 받은 파일과 배치한 파일의 지문이 `cdbae8c0`로 시작해 같음 | [단계 0](docs/worklog.md#단계-0-컨테이너와-작업-계정), [단계 19](docs/worklog.md#단계-19-실행-파일-배치) |
| 방화벽과 SSH를 바꾸기 전에 복구 방법을 먼저 기록 | O | 절차 작성 08:44:06, 첫 설정 변경 08:46:23 | [되돌리기 절차](docs/worklog.md#3-되돌리기-절차) |
| 실행 결과는 실제 실행에서 얻고, 선택 이유와 복구 절차를 설명 | O | 출력은 터미널 화면 원문, 이유 3가지를 글로 설명 | [작업 기록](docs/worklog.md#4-작업-기록), [이유](#세-가지-선택의-이유) |
| 기존 실습 서버가 있으면 이어 쓰고, 없으면 새로 구성 | △ | 4-1의 서버를 이어 쓰지 않고 새 컨테이너 `m42-server`를 만들어 구성 | [환경](#실습-환경) |
| Ubuntu 22.04 컨테이너, `NET_ADMIN`, 포트 20022와 15034 매핑, 콘솔 접근 | O | `[CAP_NET_ADMIN]`, `docker exec`로 콘솔 접속, UFW 사용 | [환경](#실습-환경), [단계 0](docs/worklog.md#단계-0-컨테이너와-작업-계정) |

두 지문의 전체 값은 되돌리기 절차 `0a21e8c1480c85b239fa653c19761ce72b3b5fb3bec2f93d91f8d42fc71d9f81`, 제공 애플리케이션 `cdbae8c066e734916b7cd25dc9e651818acf63b2e6817125ede5e85a4de0ff5a`입니다.

### 보너스 과제

| 요구사항 | 달성 | 실제 결과 | 확인할 곳 |
| --- | --- | --- | --- |
| 방화벽 허용 규칙 2개와 `agent-test`의 접근 제어 목록을 되돌렸다가 다시 적용 | O | `15034/tcp filtered unknown`에서 `15034/tcp open  unknown`으로 | [표](#보너스-되돌렸다가-다시-적용), [7장](docs/worklog.md#7-보너스-되돌리기와-다시-적용) |
| 적어 둔 절차의 명령 사용, 비교표와 두 시점 출력, SSH 포트는 유지 | O | 테스터의 파일 만들기가 되돌린 때 `exit=0`, 다시 적용 뒤 `exit=1` | [7장](docs/worklog.md#7-보너스-되돌리기와-다시-적용) |

## 과제 목표별 설명

| 과제 목표 | 한 문장 답 | 자세히 |
| --- | --- | --- |
| SSH 포트 변경과 root 원격 접속 차단이 기본 보안인 이유 | 포트를 옮기면 22번만 두드리는 자동 공격이 닿지 않고, 이름이 알려진 최고 관리자 root로는 밖에서 바로 들어올 수 없게 됩니다. | [목표 1](#목표-1-ssh-포트-변경과-root-원격-접속-차단이-기본-보안인-이유) |
| 필요한 포트만 허용하는 방화벽 정책의 구성과 검증 방법 | 들어오는 것은 모두 막고 두 포트만 허용한 뒤, 규칙, 서버 안의 리슨 상태, 바깥에서 접속한 결과를 각각 확인합니다. | [목표 2](#목표-2-필요한-포트만-허용하는-방화벽의-구성과-검증) |
| 역할별 계정과 그룹으로 디렉토리를 나누고 접근 제어 목록을 쓰는 이유 | 권한은 역할 그룹에 주어 사람은 넣고 빼기만 하고, 그룹 한 칸으로 안 되는 테스터의 읽기 제한은 접근 제어 목록(계정 하나를 따로 적는 권한)으로 더합니다. | [목표 3](#목표-3-역할별-계정과-그룹으로-디렉토리를-나누고-접근-제어-목록을-쓰는-이유) |
| 환경 변수로 실행 환경을 고정하는 이유와 검증 방법 | 경로와 포트를 환경 변수로 한 파일에 고정하면 프로그램을 고치지 않고 서버마다 값만 바꿀 수 있고, 새 셸과 앱의 점검 2단계에서 확인합니다. | [목표 4](#목표-4-환경-변수로-실행-환경을-고정하는-이유와-검증-방법), [안 하면](#환경-변수로-경로와-포트를-고정하지-않으면-달라지는-것) |
| 애플리케이션이 일반 계정 권한으로 실행되는 데 필요한 조건 | root가 아닌 계정이어야 하고, 실행 파일 실행 권한, 환경 변수 4종, 키 파일 읽기, 빈 15034 포트, 로그 디렉토리 쓰기가 필요합니다. | [목표 5](#목표-5-애플리케이션이-일반-계정으로-실행되는-데-필요한-조건) |

## 자주 묻는 질문

### SSH 포트를 바꾸면 서버가 안전해지나요?

아니요, 자동 공격의 양을 줄이는 보조 수단입니다. 같은 네트워크의 바깥 컴퓨터에서 모든 포트를 검사하면 33초 만에 열린 곳이 드러나고, 20022번이 SSH라는 것도 0.34초 만에 나왔습니다. 약한 암호, 유출된 키, sshd의 취약점은 그대로이고 암호 로그인도 열려 있습니다. ([막지 못하는 것](#목표-1-ssh-포트-변경과-root-원격-접속-차단이-기본-보안인-이유))

### root 로그인을 막으면 관리 작업은 어떻게 하나요?

일반 계정 `labuser`로 들어가서 필요한 명령만 `sudo`로 실행합니다. 들어올 때 일반 계정의 키나 암호를 확인하고, `sudo`를 쓸 때 그 계정의 암호를 또 확인하므로 관문이 둘입니다. root에게 암호를 정하고 맞는 암호를 넣어도 원격 로그인은 거부되었습니다. ([설명](#목표-1-ssh-포트-변경과-root-원격-접속-차단이-기본-보안인-이유), [확인](docs/worklog.md#단계-35-빠뜨리거나-잘못-적었을-때))

### 방화벽 기본값은 왜 차단이고, 규칙은 어떤 순서로 넣나요?

막을 것을 적는 방식은 빠뜨린 포트가 열린 채 남지만, 기본 차단은 적지 않은 것이 모두 막힙니다. 그만큼 켜는 순간 쓰고 있는 접속까지 막힐 수 있어, 쓰는 포트의 허용 규칙을 먼저 넣고 켠 다음 새 접속을 확인합니다. 규칙 없이 켠 연습에서는 열려 있던 접속이 멈추고 새 접속은 `Connection timed out`이 되어, 콘솔에서 `sudo ufw disable`로 되살렸습니다. ([기본 차단](#목표-2-필요한-포트만-허용하는-방화벽의-구성과-검증), [연습](#접속-차단-연습))

### 접속이 안 될 때 방화벽 때문인지, 프로그램이 없어서인지 어떻게 아나요?

`Connection refused`는 서버까지 닿았지만 기다리는 프로그램이 없다는 답이고, `timed out`은 방화벽이 버려 답이 없을 때 나옵니다. 서버에서는 `sudo ufw status`(규칙)와 `ss -tln`(기다리는 프로그램)을 함께 봅니다. 앱의 대기열이 가득 차도 `timed out`이 났으므로 `ss`의 `Recv-Q`(대기 중인 연결 수)도 봅니다. ([두 가지 실패](#목표-2-필요한-포트만-허용하는-방화벽의-구성과-검증), [대기열 사례](#15034번-대기열-사례))

### `chmod`와 접근 제어 목록은 무엇이 다른가요?

`chmod`가 정하는 권한은 주인, 그룹, 기타 세 칸이고, `setfacl`은 계정이나 그룹을 하나씩 적는 칸을 더합니다. 칸이 더해지면 `ls -l` 권한 끝에 `+`가 붙고, 이때의 `chmod g-w`는 mask(더한 칸과 그룹 칸의 상한)를 줄입니다. 새로 생기는 파일에도 이어지게 하려면 `setfacl -d`의 기본 항목이 필요합니다. ([설명](#그룹-권한만으로-agent-test만-읽기로-둘-수-없는-이유), [실험](docs/worklog.md#단계-15-접근-제어-목록-동작-실험))

### 키 파일은 왜 몇 계정만 읽게 하고, 값을 문서에도 안 적나요?

키를 읽은 사람은 그 키로 할 수 있는 일을 다 할 수 있어서, 핵심 그룹만 읽는 `640`으로 두었습니다. 같은 값을 문서나 명령줄에 적으면 Git 이력, 셸 기록, `ps`에 남아 파일 권한이 소용없어집니다. 다만 `agent-dev`는 이 파일을 직접 고치지는 못해도, 지우고 같은 이름으로 새로 만들 수는 있습니다. ([이유](#세-가지-선택의-이유), [남은 한계](#대안과-한계))

### `0.0.0.0:15034`와 `127.0.0.1:15034`는 무엇이 다른가요?

`0.0.0.0`은 서버의 모든 IPv4 주소에서 접속을 받는다는 뜻이라, 방화벽이 허용하면 바깥에서 들어올 수 있습니다. `127.`으로 시작하는 주소는 자기 자신에게서 온 접속만 받아 바깥에서 닿지 않습니다. 앱은 `0.0.0.0:15034`에서 기다렸고, 바깥 컴퓨터에서 접속이 되었습니다. ([실행 점검](#실행-점검), [바깥에서 확인](docs/worklog.md#단계-22-바깥에서-본-포트))

## 실습 환경

- 실습 서버: 이 과제용으로 새로 만든 Docker 컨테이너 1대 `m42-server`. `ubuntu:22.04`에 필요한 패키지를 설치한 이미지, `--cap-add NET_ADMIN`, 포트 20022와 15034 매핑
- 바깥 컴퓨터 역할: 같은 Docker 네트워크의 컨테이너 `m42-client`
- 작업 계정: sudo를 쓸 수 있는 일반 계정 `labuser`. 역할 그룹에는 속하지 않음
- 방화벽 도구: UFW. firewalld는 설치하지 않음
- 필요한 패키지: sudo, openssh-server, ufw, acl, iproute2. 비상 통로는 네트워크를 거치지 않는 콘솔(`docker exec`)
- 공개 이미지로 같은 환경을 만드는 명령은 [수행 내역서 1장](docs/worklog.md#공개-이미지로-같은-환경-만들기)에 있습니다.
- 컨테이너에 systemd와 IPv6가 없습니다. 그래서 sshd를 명령으로 켰고, 출력에 `(v6)` 줄이 없습니다.
- 2026-12-23에 실행했고, 출력은 터미널 화면 그대로 옮겼습니다.

## 실행 기록

모든 설정을 마친 뒤의 최종 점검([단계 29](docs/worklog.md#단계-29-최종-점검-출력))에서 옮겼습니다. root 접속은 단계 8, 전체 포트 검사는 단계 22, 실행 점검은 단계 21의 출력입니다. sudo 규칙은 단계 12, 키 파일의 줄 수는 단계 18의 출력입니다.

### SSH 접속 보안

설정 값과 리슨 상태, 그리고 등록된 키를 가진 root가 바깥에서 거부된 결과입니다.

```text
labuser@m42-server:~$ grep -nE "^(Port|PermitRootLogin)" /etc/ssh/sshd_config
14:Port 20022
33:PermitRootLogin no
labuser@m42-server:~$ sudo sshd -T | grep -E "^port|^permitrootlogin"
port 20022
permitrootlogin no
labuser@m42-server:~$ ss -tlnH | grep 20022
LISTEN 0      128       0.0.0.0:20022 0.0.0.0:*
```

```text
visitor@m42-client:~$ ssh -p 20022 -o BatchMode=yes root@m42-server id; echo "exit=$?"
root@m42-server: Permission denied (publickey,password).
exit=255
```

### 방화벽

규칙과, 바깥에서 1번부터 65535번까지 모두 검사한 결과입니다.

```text
labuser@m42-server:~$ sudo ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
20022/tcp                  ALLOW IN    Anywhere                  
15034/tcp                  ALLOW IN    Anywhere                  
```

```text
Not shown: 65533 filtered ports
PORT      STATE SERVICE
15034/tcp open  unknown
20022/tcp open  unknown
```

### 계정과 그룹

`agent-admin`이 핵심 그룹 `agent-core`에 속해 있습니다.

```text
labuser@m42-server:~$ id agent-admin; id agent-dev; id agent-test
uid=1001(agent-admin) gid=1001(agent-admin) groups=1001(agent-admin),1004(agent-common),1005(agent-core)
uid=1002(agent-dev) gid=1002(agent-dev) groups=1002(agent-dev),1004(agent-common),1005(agent-core)
uid=1003(agent-test) gid=1003(agent-test) groups=1003(agent-test),1004(agent-common)
labuser@m42-server:~$ getent group agent-common agent-core
agent-common:x:1004:agent-admin,agent-dev,agent-test
agent-core:x:1005:agent-admin,agent-dev
```

`agent-admin`이 sudo로 할 수 있는 것은 `ufw status` 하나입니다.

```text
labuser@m42-server:~$ sudo -u agent-admin sudo -n ufw disable; echo "exit=$?"
sudo: a password is required
exit=1
labuser@m42-server:~$ sudo -l -U agent-admin | tail -2
User agent-admin may run the following commands on m42-server:
    (root) NOPASSWD: /usr/sbin/ufw status
```

### 접근 허용과 거부

`agent-dev`가 쓴 글을 `agent-test`가 읽고, 쓰기와 보안 디렉토리 접근은 거부됩니다.

```text
labuser@m42-server:~$ echo "final check" | sudo -u agent-dev tee -a "$AGENT_UPLOAD_DIR/notice.txt"
final check
labuser@m42-server:~$ sudo -u agent-test cat "$AGENT_UPLOAD_DIR/notice.txt"
shared notice
checked by agent-admin
final check
labuser@m42-server:~$ sudo -u agent-test touch "$AGENT_UPLOAD_DIR/x"; echo "exit=$?"
touch: cannot touch '/home/agent-admin/agent-app/upload_files/x': Permission denied
exit=1
labuser@m42-server:~$ sudo -u agent-test ls "$AGENT_KEY_PATH"; echo "exit=$?"
ls: cannot open directory '/home/agent-admin/agent-app/api_keys': Permission denied
exit=2
labuser@m42-server:~$ sudo -u agent-test cat "$AGENT_KEY_PATH/secret.key"; echo "exit=$?"
cat: /home/agent-admin/agent-app/api_keys/secret.key: Permission denied
exit=1
labuser@m42-server:~$ sudo -u agent-test ls /var/log/agent-app; echo "exit=$?"
ls: cannot open directory '/var/log/agent-app': Permission denied
exit=2
```

### 접근 제어 목록과 권한

`upload_files`의 접근 제어 목록과, 디렉토리와 키 파일의 권한입니다.

```text
labuser@m42-server:~$ sudo getfacl "$AGENT_UPLOAD_DIR"
getfacl: Removing leading '/' from absolute path names
# file: home/agent-admin/agent-app/upload_files
# owner: agent-admin
# group: agent-common
# flags: -s-
user::rwx
user:agent-test:r-x
group::rwx
mask::rwx
other::---
default:user::rwx
default:user:agent-test:r-x
default:group::rwx
default:mask::rwx
default:other::---

labuser@m42-server:~$ sudo stat -c '%A %a %U:%G %n' "$AGENT_KEY_PATH" "$AGENT_KEY_PATH/secret.key" /var/log/agent-app "$AGENT_UPLOAD_DIR"
drwxrws--- 2770 agent-admin:agent-core /home/agent-admin/agent-app/api_keys
-rw-r----- 640 agent-admin:agent-core /home/agent-admin/agent-app/api_keys/secret.key
drwxrws--- 2770 agent-admin:agent-core /var/log/agent-app
drwxrws--- 2770 agent-admin:agent-common /home/agent-admin/agent-app/upload_files
```

### 환경 변수와 키 파일

환경 변수는 새로 접속한 셸에서 읽었습니다.

```text
labuser@m42-server:~$ env | grep AGENT_
AGENT_UPLOAD_DIR=/home/agent-admin/agent-app/upload_files
AGENT_PORT=15034
AGENT_KEY_PATH=/home/agent-admin/agent-app/api_keys
AGENT_HOME=/home/agent-admin/agent-app
```

키 파일은 값을 화면에 띄우지 않고, 한 줄만 들어 있는 것과 명령 기록에 값이 나온 줄이 0개인 것을 확인했습니다.

```text
labuser@m42-server:~$ sudo wc -lc "$AGENT_KEY_PATH/secret.key"
 1 19 /home/agent-admin/agent-app/api_keys/secret.key
labuser@m42-server:~$ history -a; wc -l ~/.bash_history; sudo grep -cFf "$AGENT_KEY_PATH/secret.key" ~/.bash_history
211 /home/labuser/.bash_history
0
```

### 실행 점검

네 환경 변수를 넘겨 `agent-admin` 계정으로 실행했습니다.

```text
labuser@m42-server:~$ sudo -u agent-admin env AGENT_HOME="$AGENT_HOME" AGENT_PORT="$AGENT_PORT" \
>   AGENT_UPLOAD_DIR="$AGENT_UPLOAD_DIR" AGENT_KEY_PATH="$AGENT_KEY_PATH" \
>   nohup "$AGENT_HOME/agent-app-linux-x86" > ~/agent-app-boot.log 2>&1 &
[1] 764
labuser@m42-server:~$ head -15 ~/agent-app-boot.log
nohup: ignoring input
>>> Starting Agent Boot Sequence...
[1/5] Checking User Account               [OK]
   ... Running as service user 'agent-admin' (uid=1001)
[2/5] Verifying Environment Variables     [OK]
   ... All required Envs correct
[3/5] Checking Required Files             [OK]
   ... Verified 'secret.key' with correct key string.
[4/5] Checking Port Availability          [OK]
   ... Port 15034 is available.
[5/5] Verifying Log Permission            [OK]
   ... Log directory is writable: /var/log/agent-app
------------------------------------------------------------
All Boot Checks Passed!
Agent READY
labuser@m42-server:~$ ss -tlnH | grep 15034
LISTEN 0      1         0.0.0.0:15034 0.0.0.0:*
labuser@m42-server:~$ ps -u agent-admin
    PID TTY          TIME CMD
    766 pts/3    00:00:00 agent-app-linux
    767 pts/3    00:00:00 agent-app-linux
```

## 세 가지 선택의 이유

**방화벽 도구로 UFW를 고른 이유.** firewalld는 상주 프로그램과 D-Bus(프로그램끼리 대화하는 통로)가 필요한데, 이 컨테이너에는 그것을 켜 줄 systemd가 없습니다. UFW는 명령을 실행할 때 규칙을 넣고 끝납니다. 필요한 정책도 "기본 차단, 포트 두 개 허용"뿐이라 firewalld의 구역(zone) 기능을 쓸 일이 없습니다. RHEL 계열이거나 네트워크마다 정책이 달라야 하면 firewalld가 낫습니다([5-1](docs/worklog.md#5-1-방화벽-도구로-ufw를-선택한-이유)).

**경로를 절대 경로로 적은 이유.** 상대 경로와 `~`는 지금 있는 위치와 실행 계정에 따라 다른 곳을 가리킵니다. `/`로 옮긴 뒤 상대 경로를 쓰면 `ls: cannot access 'upload_files': No such file or directory`가 납니다. 앱도 상대 경로를 받지 않습니다([5-2](docs/worklog.md#5-2-경로를-절대-경로로-적은-이유)).

**키 값을 기록에서 제외한 이유.** 저장소에 올린 값은 지워도 이력에 남고, 문서를 볼 수 있는 모두가 읽게 되어 키 파일의 `640` 권한이 소용없어집니다. 명령줄에 적으면 셸 기록과 `ps`에도 남습니다. 그래서 `"$AGENT_KEY_PATH/secret.key"`라는 경로로만 참조합니다. 기록에 값이 없는지는 키 파일에서 찾을 값을 읽는 `grep -cFf`로 셌고 결과는 `0`입니다([5-3](docs/worklog.md#5-3-키-값을-기록에서-제외한-이유)).

## 과제 목표 자세한 설명

### 목표 1. SSH 포트 변경과 root 원격 접속 차단이 기본 보안인 이유

SSH는 네트워크 너머의 서버에 로그인해 명령을 내리는 통로입니다. 포트는 한 서버 안에서 어느 프로그램으로 연결할지 정하는 번호이고, SSH의 기본 번호는 22입니다. root는 모든 권한을 가진 관리자 계정입니다.

**무엇을 막나.** 무차별 대입 공격은 맞을 때까지 암호를 바꿔 넣는 공격입니다.

- 이런 공격은 대부분 자동 프로그램이 인터넷 전체를 돌며 22번 포트를 두드리는 방식입니다. 포트를 옮기면 이 시도들이 닿지 않습니다. 접속 기록이 조용해져서 남은 시도가 눈에 띕니다.
- 로그인하려면 계정 이름과 암호를 모두 맞혀야 하는데, root는 어느 리눅스에나 있어서 이름은 이미 알려져 있습니다. 게다가 성공하면 바로 전체 권한입니다. root의 원격 로그인을 막으면 일반 계정으로 들어온 뒤 sudo를 거쳐야 하므로 관문이 둘이 됩니다. 보통의 서버에서는 누가 sudo를 썼는지도 로그에 계정별로 남습니다.

**이 저장소에서.** `/etc/ssh/sshd_config`의 `Port 20022`와 `PermitRootLogin no` 두 줄입니다. 같은 키로 바꾸기 전과 후에 root 접속을 시도했습니다.

| 시점 | 출력 |
|---|---|
| 바꾸기 전 | `uid=0(root) gid=0(root) groups=0(root)` (바로 들어감) |
| 바꾼 뒤, 접속한 쪽 | `root@m42-server: Permission denied (publickey,password).` |
| 바꾼 뒤, 서버 로그 | `ROOT LOGIN REFUSED FROM 172.18.0.3 port 46200` (인증은 맞았지만 root라서 거절) |

기본값 `prohibit-password`는 root의 암호 로그인만 막고 키 로그인은 허용합니다. 그래서 `no`로 바꿔야 완전히 막힙니다.

**root 암호가 맞아도 거부됩니다.** 따로 만든 컨테이너에서 root에게 암호를 정하고 맞는 암호를 넣었습니다. `root@127.0.0.1: Permission denied (publickey,password).`로 거부되었습니다. 같은 암호의 로컬 `su`는 성공했습니다([단계 35](docs/worklog.md#단계-35-빠뜨리거나-잘못-적었을-때)).

**키 로그인과 암호 로그인.** 암호 로그인은 비밀 문자열을 서버에 보내 맞는지 보므로 추측 공격의 대상이 됩니다. 키 로그인은 서버에 공개 키만 두고, 접속하는 쪽이 개인 키를 가졌음을 서명으로 증명합니다. 개인 키는 전송되지 않습니다. 서버 로그에서 어느 방식인지 구분됩니다([단계 34](docs/worklog.md#단계-34-로그인-방식과-재시작-뒤에-남는-설정)).

```text
Accepted password for labuser from 172.18.0.3 port 47350 ssh2
Accepted publickey for labuser from 172.18.0.3 port 47352 ssh2: ED25519 SHA256:4lxPiApU0PogE5G5gQ9NkuT73STsiZEYCa6ynLxejts
```

**막지 못하는 것.** 포트 변경은 자물쇠가 아니라 문의 위치를 옮긴 것입니다. 같은 네트워크에서 모든 포트를 훑는 데 33초가 걸렸고, 20022번이 SSH라는 것은 0.34초 만에 드러났습니다([단계 22](docs/worklog.md#단계-22-바깥에서-본-포트)).

```text
PORT      STATE SERVICE VERSION
20022/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.18 (Ubuntu Linux; protocol 2.0)
```

일반 계정의 약한 암호, 유출된 키, sshd 자체의 취약점도 막지 못합니다. 거부 문구의 `(publickey,password)`는 암호 로그인 방식이 아직 열려 있다는 뜻입니다. 과제가 암호를 설정한 일반 계정을 고려하라고 해서 남겨 두었습니다. 더 막으려면 키만 허용(`PasswordAuthentication no`), 잦은 시도 제한(`ufw limit`), 접속할 수 있는 주소 제한을 더합니다. 포트 변경은 이런 대책을 대신하지 못하고, 자동 공격의 양을 줄이는 보조 수단입니다.

### 목표 2. 필요한 포트만 허용하는 방화벽의 구성과 검증

방화벽은 들어오고 나가는 통신을 규칙에 따라 통과시키거나 버립니다. 인바운드는 바깥에서 서버로 들어오는 방향입니다. 기본 차단은 허용한다고 적은 것만 통과시키는 정책입니다.

**왜 기본 차단인가.** 막을 것을 적는 방식에서는 빠뜨린 것이 열리고, 허용할 것을 적는 방식에서는 빠뜨린 것이 막힙니다. 규칙에 적지 않은 8080번에 시험용 웹 서버를 켜 두고 비교했습니다.

| 시점 | 바깥에서 8080번에 접속한 결과 |
|---|---|
| 방화벽을 켜기 전 | `Connection to m42-server (172.18.0.2) 8080 port [tcp/http-alt] succeeded!` |
| 켠 뒤 | `nc: connect to m42-server (172.18.0.2) port 8080 (tcp) timed out: Operation now in progress` |

방화벽을 켠 뒤에도 서버 안에서는 `HTTP 200`으로 응답했습니다. 프로그램이 죽은 것이 아니라 방화벽이 막은 것입니다.

**구성 순서.** 허용 규칙 두 개를 저장하고, 켜고, 확인합니다. 순서를 바꾸면 켜는 순간 접속이 끊길 수 있습니다([접속 차단 연습](#접속-차단-연습)).

**검증은 세 곳에서 합니다.** 규칙이 맞아도 프로그램이 없을 수 있고, 프로그램이 떠 있어도 막혀 있을 수 있기 때문입니다.

| 보는 곳 | 명령어 | 알 수 있는 것 |
|---|---|---|
| 규칙 | `sudo ufw status verbose` | 기본 정책과 허용 목록 |
| 서버 안 | `ss -tlnH` | 실제로 접속을 기다리는 프로그램 |
| 서버 밖 | `nc -zv`, `nmap -p-` | 바깥에서 겪는 결과 |

바깥에서 본 실패는 두 종류입니다. `Connection refused`는 서버까지 갔지만 듣는 프로그램이 없다는 답이고, `timed out`은 방화벽이 버려서 답이 없는 것입니다. 앱을 켜기 전 15034번은 앞의 경우, 허용하지 않은 22번은 뒤의 경우였습니다([단계 10](docs/worklog.md#단계-10-방화벽-켜기)). 다만 방화벽이 아니어도 `timed out`이 난 [대기열 사례](#15034번-대기열-사례)가 있었습니다.

**다른 도구와 비교.**

| 도구 | 특징 | 알맞은 경우 |
|---|---|---|
| UFW (선택) | 명령을 실행할 때 규칙을 넣고 끝남. 상주 프로그램이 필요 없음 | 규칙이 단순한 서버 한 대, 컨테이너 |
| firewalld | 상주 프로그램. 네트워크마다 다른 정책(구역)을 줄 수 있음 | RHEL 계열, 네트워크가 여러 개인 서버 |
| nftables, iptables | 커널(운영체제의 중심 프로그램)의 규칙을 그대로 씀. 가장 세밀하지만 실수하기 쉬움 | UFW로 표현할 수 없는 규칙 |
| 클라우드 보안 그룹 | 서버 바깥에서 막음. 서버 안의 방화벽이 꺼져도 남아 있음 | 서버 방화벽과 함께 두 겹으로 |

**한계.** "허용 포트 둘"은 따로 추가한 허용 규칙을 말합니다. UFW의 기본 규칙 파일(`/etc/ufw/before.rules`)은 ping(ICMP) 응답 등 일부를 따로 허용합니다. 추가한 규칙은 프로토콜과 포트 번호만 봅니다. 허용한 20022번으로 들어오는 암호 추측은 통과합니다. 나가는 방향은 모두 허용(`allow (outgoing)`)이라, 침입한 프로그램이 바깥으로 연결하는 것도 막지 않습니다.

### 목표 3. 역할별 계정과 그룹으로 디렉토리를 나누고 접근 제어 목록을 쓰는 이유

권한을 사람마다 주지 않고 역할(그룹)에 주고, 사람은 그룹에 넣습니다. 새 개발자가 오면 그룹에 넣기만 하면 되고, 디렉토리 권한은 건드리지 않습니다.

- `agent-common`(공용 그룹): 세 역할 모두. `upload_files`를 읽고 씁니다.
- `agent-core`(핵심 그룹): 관리자와 개발자. `api_keys`와 `/var/log/agent-app`을 읽고 씁니다.

네 계정의 실제 권한을 하나씩 시험한 결과입니다. 역할 그룹에 없는 `labuser`는 어디에도 접근하지 못합니다.

```text
agent-admin  rwx /home/agent-admin/agent-app/upload_files
agent-admin  rwx /home/agent-admin/agent-app/api_keys
agent-admin  rwx /var/log/agent-app
agent-dev    rwx /home/agent-admin/agent-app/upload_files
agent-dev    rwx /home/agent-admin/agent-app/api_keys
agent-dev    rwx /var/log/agent-app
agent-test   r-x /home/agent-admin/agent-app/upload_files
agent-test   --- /home/agent-admin/agent-app/api_keys
agent-test   --- /var/log/agent-app
labuser      --- /home/agent-admin/agent-app/upload_files
labuser      --- /home/agent-admin/agent-app/api_keys
labuser      --- /var/log/agent-app
```

디렉토리 권한 `2770`의 맨 앞 2(setgid)는 안에 생기는 파일이 디렉토리의 그룹을 물려받게 합니다. 앱이 만든 로그의 그룹이 `agent-core`가 되는 것은 이 덕분입니다. setgid가 있고 없는 두 디렉토리에 `agent-admin`이 만든 파일을 비교하면 이렇습니다([단계 35](docs/worklog.md#단계-35-빠뜨리거나-잘못-적었을-때)).

```text
-rw-rw-r-- 1 agent-admin agent-admin 0 Dec 23 11:19 /tmp/no-sgid/a.log
-rw-rw-r-- 1 agent-admin agent-core  0 Dec 23 11:19 /tmp/sgid/b.log
```

권한은 경로 전체에서 확인됩니다. `upload_files`의 권한이 맞아도 위에 있는 홈 디렉토리가 `750`이라 `agent-dev`가 거부되었습니다. 모두에게 통과를 허용하면 상관없는 계정까지 들어오므로, 공용 그룹에만 통과 권한(`--x`)을 주었습니다([단계 13](docs/worklog.md#단계-13-디렉토리와-통과-권한)).

### 그룹 권한만으로 agent-test만 읽기로 둘 수 없는 이유

기본 권한은 소유자, 그룹, 기타라는 세 칸뿐이고 그룹 칸은 하나입니다. `agent-common`에 쓰기를 주면 그 안의 `agent-test`도 씁니다. 접근 제어 목록을 넣기 전에 실제로 그랬습니다.

```text
labuser@m42-server:~$ sudo -u agent-test touch /home/agent-admin/agent-app/upload_files/by-test.txt; echo "exit=$?"
exit=0
```

- 그룹에서 쓰기를 빼면 `agent-admin`과 `agent-dev`도 못 씁니다.
- `agent-test`를 그룹에서 빼면 읽지도 못합니다. 읽게 하려고 기타 칸을 열면 역할이 없는 계정까지 읽기 대상이 됩니다.

**접근 제어 목록이 더해 주는 것.** 계정이나 그룹을 하나씩 지정한 항목을 추가합니다. 검사는 소유자, 지정한 계정, 그룹들, 기타 순서이고, 지정한 계정에 해당하면 거기서 판정이 끝납니다. 그래서 `user:agent-test:r-x`가 그룹의 `rwx`보다 먼저 적용됩니다.

그룹 항목으로는 안 됩니다. 그룹은 속한 것 가운데 하나라도 허용하면 통과이기 때문입니다. 임시 디렉토리에서 확인했습니다.

```text
labuser@m42-server:~$ sudo setfacl -m g:agent-test:r-x /tmp/acl-lab
labuser@m42-server:~$ sudo -u agent-test touch /tmp/acl-lab/by-group-entry; echo "exit=$?"
exit=0
labuser@m42-server:~$ sudo setfacl -x g:agent-test -m u:agent-test:r-x /tmp/acl-lab
labuser@m42-server:~$ sudo -u agent-test touch /tmp/acl-lab/by-user-entry; echo "exit=$?"
touch: cannot touch '/tmp/acl-lab/by-user-entry': Permission denied
exit=1
```

**기본 접근 제어 목록이 필요한 이유.** 디렉토리의 쓰기 권한은 그 안에 파일을 만들고 지우는 일을 정하고, 파일의 내용은 파일 자신의 권한이 정합니다. 디렉토리에 넣은 항목은 새 파일에 이어지지 않아서, 그 뒤에도 `agent-test`가 남의 파일 내용을 고칠 수 있었습니다.

```text
labuser@m42-server:~$ sudo cat /home/agent-admin/agent-app/upload_files/draft1.txt
draft 1
changed by agent-test
```

`setfacl -d`로 기본 접근 제어 목록을 넣자 새 파일이 항목을 물려받아 같은 시도가 `tee: /home/agent-admin/agent-app/upload_files/draft2.txt: Permission denied`(`exit=1`)로 거부되었습니다.

기본 접근 제어 목록은 설정한 뒤에 만든 파일에만 붙습니다. 이미 있던 파일은 따로 고쳐야 합니다.

**mask.** 소유자와 기타를 뺀 나머지 항목이 가질 수 있는 권한의 상한입니다. 접근 제어 목록이 있는 디렉토리에 `chmod g-w`를 하면 mask가 줄어들어, 항목에는 `rwx`라고 적혀 있어도 실제로는 쓰지 못합니다. `getfacl`의 `#effective`가 실제 권한입니다.

```text
group::rwx			#effective:r-x
mask::r-x
```

**다른 방법.** `upload_files`의 그룹을 `agent-core`로 바꾸고 기타에 `r-x`를 주는 방법도 있습니다. 위의 `agent-app` 디렉토리가 공용 그룹만 통과시키므로 결과는 비슷합니다. 하지만 규칙이 "공용 그룹이 쓰고 한 명만 예외"에서 "핵심 그룹만 쓴다"로 바뀌어 요구사항과 달라집니다.

### 목표 4. 환경 변수로 실행 환경을 고정하는 이유와 검증 방법

환경 변수는 프로그램이 시작할 때 자기를 실행한 쪽에서 물려받는 이름과 값의 쌍입니다. 경로와 포트를 프로그램 밖에 두면, 실행 파일을 고치지 않고 서버마다 다른 값을 줄 수 있습니다. 여기서는 `/etc/profile.d/agent-env.sh` 한 파일에 4종을 적었습니다.

**검증은 세 번 합니다.**

1. 새 셸에서 읽히는지 봅니다. 파일을 만든 셸에는 없었고(`exit=1`), 새로 접속한 셸에는 4줄이 모두 나왔습니다. 이 파일은 로그인 셸이 시작할 때 읽히기 때문입니다.
2. 실행할 계정에 넘어가는지 봅니다. `sudo -u agent-admin env | grep AGENT_; echo "exit=$?"`는 `exit=1`이었습니다. `sudo -u`는 부른 사람의 변수를 넘기지 않아, 앱을 실행할 때 `env 이름=값`으로 4종을 명시했습니다.
3. 앱이 받아들이는지 봅니다. 실행 점검 2단계의 `... All required Envs correct`입니다.

**한계와 대안.** `/etc/profile.d`는 로그인 셸만 읽습니다. 정해진 시각에 실행하는 cron이나 systemd 서비스는 읽지 않습니다. 앱을 서비스로 등록한다면 systemd의 `EnvironmentFile=`에 적는 편이 맞습니다.

### 환경 변수로 경로와 포트를 고정하지 않으면 달라지는 것

| 고정하지 않으면 | 생기는 일 | 확인한 출력 |
|---|---|---|
| 변수를 넘기지 않음 | 앱이 기준 경로를 몰라 2단계에서 멈춤 | `>>> Critical Env 'AGENT_HOME' is missing.` |
| 상대 경로를 줌 | 실행한 위치에 따라 다른 곳을 가리킴. 앱도 받지 않음 | `>>> Upload Path Mismatch. Expected: /home/agent-admin/agent-app/upload_files` |
| 포트가 실행할 때마다 다름 | 방화벽은 15034번만 허용하므로 바깥에서 닿지 않음. 이 앱은 그 전에 스스로 멈춤 | `>>> Port mismatch (Expected 15034, Got 15035)` |
| 경로를 명령이나 프로그램마다 따로 적음 | 옮길 때 고칠 곳이 흩어져 하나를 빠뜨리기 쉬움 | 아래의 `/srv/agent-app` 실험 |

변수로 고정해 두면 옮길 때 값만 바꾸면 됩니다. 따로 만든 컨테이너에서 기준 디렉토리를 `/srv/agent-app`으로 정하고, 같은 실행 파일에 바뀐 경로만 넘겨 5단계를 통과시켰습니다([단계 33](docs/worklog.md#단계-33-설계를-바꿨을-때)).

### 목표 5. 애플리케이션이 일반 계정으로 실행되는 데 필요한 조건

| 조건 | 이 저장소의 설정 | 통과를 보여 주는 줄 |
|---|---|---|
| 실행 계정이 root가 아님 | `sudo -u agent-admin`으로 실행 | `... Running as service user 'agent-admin' (uid=1001)` |
| 실행 파일까지 지나가고 실행할 권한 | `agent-admin` 소유, `750` | `-rwxr-x---  1 agent-admin agent-core   6498144 Dec 23 08:47 agent-app-linux-x86` |
| 환경 변수 4종 | `env`로 명시해 넘김 | `... All required Envs correct` |
| 키 파일을 읽을 권한 | `agent-admin:agent-core`, `640` | `... Verified 'secret.key' with correct key string.` |
| 일반 계정이 열 수 있고 비어 있는 포트 | 15034 (1024 이상) | `... Port 15034 is available.` |
| 로그 디렉토리에 쓸 권한 | `agent-admin:agent-core`, `2770` | `... Log directory is writable: /var/log/agent-app` |

조건을 하나씩 어긋나게 했을 때 멈추는 단계와 조치는 [문제 해결 사례](docs/worklog.md#6-문제-해결-사례)에 있습니다. 예를 들어 로그 디렉토리가 root 소유이면 4단계까지 통과하고 5단계에서 멈춥니다.

**왜 root로 실행하지 않나.** 앱에 취약점이 있으면 공격자는 앱의 권한을 그대로 얻습니다. `CapEff`는 프로세스가 가진 관리자 권한 조각의 목록인데, 앱은 0이라 하나도 없습니다.

```text
labuser@m42-server:~$ APP=$(pgrep -u agent-admin -o -f agent-app-linux-x86); grep -E "^(Name|Uid|CapEff)" /proc/$APP/status
Name:	agent-app-linux
Uid:	1001	1001	1001	1001
CapEff:	0000000000000000
```

같은 계정으로 SSH 설정에 쓰려 하면(`sudo -u agent-admin tee -a /etc/ssh/sshd_config < /dev/null`) `tee: /etc/ssh/sshd_config: Permission denied`로 거부됩니다. root로 실행했다면 통과했을 일입니다.

실행 계정의 권한이 크면 잘못된 권한 설정이 드러나지 않는다는 이유도 있습니다. root는 대부분의 권한 검사를 지나치므로, 점검을 통과해도 설정이 맞는지 알 수 없습니다.

**다른 방법.** systemd가 있는 서버라면 서비스 설정의 `User=agent-admin`으로 실행 계정을 고정합니다. 1024보다 작은 포트가 꼭 필요해져도 앱을 root로 돌리지 않습니다. 그 포트를 여는 권한 조각 하나만 주거나, 앞에 웹 서버를 두고 15034번으로 넘깁니다.

## 보너스: 되돌렸다가 다시 적용

적어 둔 되돌리기 절차의 명령을 그대로 써서 방화벽 허용 규칙 2개와 `agent-test`의 접근 제어 목록 항목을 되돌렸다가 다시 적용했습니다. SSH 포트는 되돌리지 않았습니다. 절차에는 "번호가 큰 것부터"라고 적었지만 방화벽([2])을 먼저, 접근 제어 목록([4])을 나중에 되돌렸습니다. 두 설정은 서로 기대지 않아 결과가 같습니다. 두 시점의 전체 출력은 [수행 내역서 7장](docs/worklog.md#7-보너스-되돌리기와-다시-적용)에 있습니다.

| 설정 | 되돌리는 명령어 | 다시 적용하는 명령어 | 되돌린 시점 | 다시 적용한 시점 |
|---|---|---|---|---|
| 20022/tcp 허용 | `sudo ufw delete allow 20022/tcp` | `sudo ufw allow 20022/tcp` | `20022/tcp filtered unknown` | `20022/tcp open  unknown` |
| 15034/tcp 허용 | `sudo ufw delete allow 15034/tcp` | `sudo ufw allow 15034/tcp` | `15034/tcp filtered unknown` | `15034/tcp open  unknown` |
| `agent-test` 항목 | `sudo setfacl -x u:agent-test /home/agent-admin/agent-app/upload_files` | `sudo setfacl -m u:agent-test:r-x /home/agent-admin/agent-app/upload_files` | 파일 만들기 `exit=0` | 파일 만들기 `exit=1` |
| `agent-test` 기본 항목 | `sudo setfacl -d -x u:agent-test /home/agent-admin/agent-app/upload_files` | `sudo setfacl -d -m u:agent-test:r-x /home/agent-admin/agent-app/upload_files` | `getfacl`에 항목 없음 | `default:user:agent-test:r-x` |

되돌린 동안 새 SSH 접속은 `ssh: connect to host m42-server port 20022: Connection timed out`으로 막혔고, 이미 열려 있던 접속과 콘솔은 계속 쓸 수 있었습니다.

## 작업하며 확인한 것

### 앱 프로세스 둘과 세는 방법

앱을 실행하면 프로세스가 둘 생깁니다. 767의 부모(PPID)가 766이므로 766이 본 프로세스, 767이 작업 프로세스입니다.

```text
labuser@m42-server:~$ ps -u agent-admin -o pid,ppid,user:12,ni,comm,args
    PID    PPID USER          NI COMMAND         COMMAND
    766     765 agent-admin    0 agent-app-linux /home/agent-admin/agent-app/agent-app-linux-x86
    767     766 agent-admin   10 agent-app-linux /home/agent-admin/agent-app/agent-app-linux-x86
labuser@m42-server:~$ ps -u agent-admin -o comm= | grep -c agent-app; ps -ef | grep -c "[a]gent-app-linux"
2
4
```

`agent-admin` 계정으로 거르면 2, 거르지 않으면 4입니다. 앱을 실행한 `sudo` 프로세스 2개는 root의 것이지만 명령줄에 앱 이름이 들어 있어 함께 잡힙니다. "앱이 정상이면 2"라는 점검을 만들 때 계정을 거르지 않으면, 실행한 방법에 따라 숫자가 달라집니다. 반대로 `agent-admin`의 셸에서 실행하면 그 셸도 같은 계정이라 목록에 나오므로, 앱 이름으로도 걸러야 합니다.

### 15034번 대기열 사례

방화벽 규칙이 그대로인데 바깥에서 15034번 접속이 시간 초과가 났습니다. 서버 안에서 보니 `Recv-Q`가 2였습니다.

```text
labuser@m42-server:~$ sudo ufw status | grep 15034; ss -tln | grep -E "State|15034"
15034/tcp                  ALLOW       Anywhere                  
State  Recv-Q Send-Q Local Address:Port  Peer Address:PortProcess
LISTEN 2      1            0.0.0.0:15034      0.0.0.0:*          
```

들어온 연결은 앱이 꺼내 갈 때까지 줄을 서는데, 이 앱은 줄의 한도(`Send-Q`)가 1이고 연결을 꺼내 가지 않습니다. 접속 확인을 반복하자 줄이 차서 새 연결이 버려졌습니다. 바깥에서 보면 방화벽이 막은 것과 똑같이 `timed out`이라, `ufw status`와 `ss`를 함께 봐야 구분됩니다. 앱을 다시 켜자 `Recv-Q`가 0이 되고 접속도 되었습니다. 그래서 상태 점검은 연결을 만들지 않는 `ss`로 합니다([단계 23](docs/worklog.md#단계-23-15034번-대기열-사례), [단계 25](docs/worklog.md#단계-25-앱을-다시-켜-대기열-해소)).

### SSH를 바꿀 때 `sshd -t`가 잡는 것과 못 잡는 것

| 실수 | `sshd -t` | 적용하면 | 알아내는 방법 |
|---|---|---|---|
| 항목 이름 오타(`Prot`) | `exit=255`로 걸림 | 검사를 건너뛰면 sshd 종료 | `sshd -t` |
| 다른 번호(`Port 20021`) | 통과(`exit=0`) | 엉뚱한 포트에서 기다림 | `ss`, 새 접속 |
| 이미 쓰는 포트(`Port 20023`) | 통과(`exit=0`) | sshd 종료 | `ss -tlnp`, sshd 로그 |

```text
Bind to port 20023 on 0.0.0.0 failed: Address already in use.
Cannot bind any address.
```

그래서 문법 검사만 믿지 않고, 리슨 상태와 새 접속까지 확인합니다. sshd가 죽으면 새 접속을 받을 수 없으므로 콘솔에서 백업을 되돌리고 `sudo /usr/sbin/sshd`로 새로 켭니다([단계 35](docs/worklog.md#단계-35-빠뜨리거나-잘못-적었을-때)).

**되돌리기 절차의 순서 주의.** 절차에는 "번호가 큰 것부터"라고 적혀 있습니다. SSH까지 되돌리는 전체 되돌리기에서 [2]의 `ufw delete allow 20022/tcp`를 [1]보다 먼저 실행하면, sshd는 아직 20022번인데 규칙이 없어 새 접속이 막힙니다. 이 경우에는 [1]로 22번 접속을 확인한 뒤 [2]를 실행하거나, 콘솔에서 진행해야 합니다.

### 접속 차단 연습

허용 규칙 없이 방화벽을 켜면 어떻게 되는지 따로 만든 컨테이너에서 확인했습니다. 열려 있던 접속이 멈추고 새 접속도 되지 않았습니다.

```text
visitor@m42-drillpc:~$ ssh -o BatchMode=yes -o ConnectTimeout=5 labuser@m42-drill id; echo "exit=$?"
ssh: connect to host m42-drill port 22: Connection timed out
exit=255
```

네트워크를 거치지 않는 콘솔(`docker exec`)에서 `sudo ufw disable`을 실행하자 멈춘 접속이 되살아났습니다. 되돌리기 절차의 맨 앞에 콘솔로 들어가는 방법을 적은 이유입니다. 열려 있던 접속이 늘 멈추는 것은 아닙니다. 커널이 이미 기억하던 연결은 살아남는다는 것도 확인했습니다([단계 31](docs/worklog.md#단계-31-접속-차단-연습), [단계 32](docs/worklog.md#단계-32-열린-접속이-살아남는-조건)).

### 컨테이너를 재시작하면 남는 것

```text
labuser@m42-server:~$ sudo ufw status; ss -tlnH | grep -v 127.0.0.11; grep ENABLED /etc/ufw/ufw.conf
[sudo] password for labuser: 
Status: inactive
ENABLED=yes
```

계정, 권한, 접근 제어 목록, 방화벽 규칙처럼 파일에 적힌 것은 남습니다. 커널에 들어간 규칙과 실행 중이던 sshd, 앱은 사라집니다. `ENABLED=yes`인데도 `inactive`인 까닭은 부팅할 때 방화벽을 켜 줄 systemd가 컨테이너에 없기 때문입니다. `sudo ufw enable`을 실행하자 규칙을 다시 넣지 않아도 두 줄이 그대로 살아났습니다([단계 30](docs/worklog.md#단계-30-컨테이너-재시작-뒤-상태)).

## 대안과 한계

| 이 저장소의 선택 | 다른 방법 | 다른 방법이 나은 경우 |
|---|---|---|
| 기준 디렉토리를 `agent-admin`의 홈 아래에 둠 | `/srv/agent-app`처럼 홈 바깥에 둠 | 여러 사람이 쓰는 서비스. 홈의 통과 권한을 열 필요가 없음 |
| 한 명의 예외를 접근 제어 목록으로 처리 | 읽기 전용 그룹을 따로 둠 | 예외인 사람이 둘 이상일 때 |
| sudoers에 명령 한 줄만 허용 | `sudo` 그룹에 넣음 | 모든 관리 작업을 맡는 계정일 때만 |
| 키를 권한 `640` 파일에 저장 | 비밀 관리 도구(Vault, 클라우드 Secret Manager) | 서버가 여러 대이거나 누가 읽었는지 기록해야 할 때 |

남아 있는 한계입니다.

- **`agent-dev`는 키 파일을 직접 고칠 수 없지만, 지우고 같은 이름으로 새로 만들 수는 있습니다.** 지우기는 디렉토리의 쓰기 권한이 정하기 때문입니다. 디렉토리에 sticky bit(`+t`)를 붙이면 막힙니다. 핵심 그룹이 읽고 쓴다는 요구사항에 맞춰 적용하지는 않았습니다([단계 33](docs/worklog.md#단계-33-설계를-바꿨을-때)).
- **암호 로그인이 열려 있습니다.** `labuser`의 암호가 새면 sudo까지 쓸 수 있습니다.
- **재시작 뒤 방화벽과 sshd를 명령으로 켜야 합니다.** 컨테이너가 아니라 systemd가 있는 서버라면 자동으로 켜집니다.
- **같은 이미지로 만든 컨테이너는 SSH 서버 키가 같습니다.** 서버를 구별하는 지문이 [단계 2](docs/worklog.md#단계-2-접속-키-등록)와 [단계 31](docs/worklog.md#단계-31-접속-차단-연습)에서 같습니다. 실제로 운영하는 서버는 저마다 새 키를 만들어야 합니다.

## 서버나 사람이 늘어나면

**서버가 늘어나면**

- 같은 명령을 서버마다 손으로 치면 조금씩 달라집니다. 설정을 코드로 적어 한꺼번에 적용하는 도구(예: Ansible)를 쓰고, 확인도 [체크리스트](docs/worklog.md#8-최종-점검과-체크리스트)의 명령을 자동으로 돌립니다.
- 모든 서버의 SSH를 바깥에 열지 않습니다. 들어가는 서버 한 대(점프 서버)나 VPN만 열고, 나머지는 그 주소에서 오는 20022번만 허용합니다.
- 계정과 그룹의 번호는 서버마다 만든 순서대로 붙습니다. 여기서 `agent-core`는 1005번이지만 다른 서버에서는 다를 수 있고, 파일을 공유하면 소유자가 어긋납니다. 번호를 고정하거나 중앙 계정 관리(LDAP 등)를 씁니다.
- 한 서버에 앱을 둘 띄울 수 없습니다. 두 번째 앱은 `>>> Port 15034 is already in use.`로 멈춥니다. 서버나 컨테이너를 나누고 앞에서 연결을 나눠 줘야 합니다.

**사람이 늘어나면**

- 개발자가 늘면 두 그룹에 넣기만 하면 됩니다. 디렉토리 설정은 그대로입니다.
- 테스터가 늘면 사람마다 접근 제어 목록 항목을 넣어야 해서 빠뜨리기 쉽습니다. 이때는 테스터를 `agent-common`에서 빼고, 읽기 전용 그룹을 만들어 그 그룹에 `r-x`를 줍니다. 이 그룹에도 위쪽 두 디렉토리의 통과 권한(`--x`)을 주어야 읽힙니다([단계 35](docs/worklog.md#단계-35-빠뜨리거나-잘못-적었을-때)). `agent-common`에 둔 채로 그룹 항목만 더하면 쓰기가 그대로 된다는 것은 위의 실험에서 확인했습니다.
- 사람이 나가면 계정을 지우는 것으로 끝나지 않습니다. 핵심 그룹이었다면 키 값을 알고 있을 수 있으므로 키를 새로 발급합니다.

**설계를 바꾸면 함께 바꿀 것**

| 바꾸는 것 | 함께 바꿀 것 |
|---|---|
| SSH 포트 | 새 포트의 허용 규칙을 먼저 넣고, `sshd_config`를 바꾸고, 새 접속을 확인한 뒤 옛 규칙을 지움 |
| 기준 디렉토리 | `/etc/profile.d/agent-env.sh`의 경로 3개, 디렉토리 권한과 접근 제어 목록 |
| 방화벽 도구를 firewalld로 | 허용 규칙, sudoers의 명령(`firewall-cmd --state`), 되돌리기 절차의 [0]과 [2] |
| `agent-test`에게 쓰기 허용 | 디렉토리의 접근 제어 목록 항목 2개를 지움([보너스](docs/worklog.md#7-보너스-되돌리기와-다시-적용)에서 확인한 명령). 그동안 만든 파일에는 항목이 남으므로 `sudo setfacl -R -x u:agent-test "$AGENT_UPLOAD_DIR"`로 함께 지움 |
