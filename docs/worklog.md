# 요구사항 수행 내역서

미션 4-2 "내 서버에 아무나 못 들어오게 문단속하기"의 설정, 확인 명령어, 출력을 실제로 수행한 차례대로 적은 문서입니다. 과제 목표별 개념 설명은 [README](../README.md)에 있습니다.

## 차례

1. [실습 환경](#1-실습-환경)
2. [작업 순서](#2-작업-순서)
3. [되돌리기 절차](#3-되돌리기-절차)
4. [작업 기록 (단계 0~25)](#4-작업-기록)
5. [선택의 이유: UFW, 절대 경로, 키 값 제외](#5-선택의-이유)
6. [문제 해결 사례](#6-문제-해결-사례)
7. [보너스: 되돌리기와 다시 적용 (단계 26~28)](#7-보너스-되돌리기와-다시-적용)
8. [최종 점검과 체크리스트 (단계 29)](#8-최종-점검과-체크리스트)
9. [추가 확인 (단계 30~35)](#9-추가-확인)

## 1. 실습 환경

| 항목 | 내용 |
|---|---|
| 실습 서버 | Docker 컨테이너 1대, 이름 `m42-server`. 이미지 `labbase:22.04`는 `ubuntu:22.04`에 아래 패키지를 미리 설치한 것 |
| 운영체제 | Ubuntu 22.04.5 LTS, x86_64 |
| 생성 옵션 | `--cap-add NET_ADMIN`, 포트 매핑 `127.0.0.1:42022->20022`, `127.0.0.1:42034->15034` |
| 바깥 컴퓨터 역할 | 같은 Docker 네트워크에 있는 다른 컨테이너 `m42-client` |
| 작업 계정 | `labuser`. sudo를 쓸 수 있는 일반 계정이고, 새로 만드는 역할 그룹에는 속하지 않음 |
| 패키지 | sudo, openssh-server, ufw, acl, iproute2 (버전은 [단계 3](#단계-3-변경-전-상태)) |
| 설치하지 않은 것 | firewalld (선택하지 않은 도구) |
| 비상 통로 | `docker exec`로 여는 콘솔. 네트워크를 거치지 않아 방화벽에 막히지 않음 |
| 수행 시각 | 2026-12-23 08:45~08:49, 단계 32~33은 10:08~10:16, 단계 34~35는 11:18~11:19 (모두 UTC) |

컨테이너라서 일반 서버와 다른 점이 있습니다.

- systemd(서비스를 켜고 끄는 관리자)가 없습니다. 그래서 SSH 서버를 `/usr/sbin/sshd`로 켜고, 설정을 다시 읽힐 때 `kill -HUP`을 씁니다. 가상 머신이라면 `sudo systemctl restart ssh`에 해당합니다.
- IPv6가 없습니다. 그래서 `ss`와 `ufw` 출력에 `(v6)` 줄이 나오지 않습니다.

명령은 입력을 자동화한 스크립트가 실제 터미널에 한 줄씩 넣었고, 화면에 나온 글자를 저장해 옮겼습니다. 그래서 단계 사이의 간격이 짧습니다.

### 공개 이미지로 같은 환경 만들기

`labbase:22.04`가 없어도 공개된 `ubuntu:22.04`로 같은 환경을 만들 수 있습니다.

```bash
docker network create m42-net
docker run -d --name m42-server --hostname m42-server --network m42-net --cap-add NET_ADMIN \
  -p 127.0.0.1:42022:20022 -p 127.0.0.1:42034:15034 ubuntu:22.04 sleep infinity
docker exec m42-server bash -c 'apt-get update && apt-get install -y sudo openssh-server ufw acl iproute2 procps curl python3'
docker exec m42-server useradd -m -s /bin/bash -G sudo labuser
docker exec -it m42-server passwd labuser
docker run -d --name m42-client --hostname m42-client --network m42-net ubuntu:22.04 sleep infinity
docker exec m42-client bash -c 'apt-get update && apt-get install -y openssh-client netcat-openbsd nmap'
docker exec m42-client useradd -m -s /bin/bash visitor
```

이 명령은 이름과 포트 번호만 바꾼 새 컨테이너에서 확인했습니다. 패키지가 모두 설치되고, sshd와 방화벽이 켜지고, 이 문서에서 쓴 명령이 모두 있었습니다. 이어서 콘솔로 들어가 단계 1부터 따라 하면 됩니다. 실행 파일은 과제의 제공 자료에서 받아 `docker cp`로 넣고, `uname -m`이 `aarch64`인 장비라면 `agent-app-linux-arm64`를 고릅니다.

### 터미널 구분

프롬프트만으로는 같은 서버에 연 접속들이 구분되지 않으므로 이름을 붙였습니다.

| 이름 | 연결 | 쓰임 |
|---|---|---|
| 콘솔 | `docker exec`로 `m42-server`에 들어감 | sshd를 처음 켤 때, 접속이 끊겼을 때 |
| 접속 A | `m42-client`에서 22번 포트로 SSH | 변경 작업. 새 접속이 확인될 때까지 닫지 않음 |
| 접속 B | `m42-client`에서 20022번 포트로 SSH | 새 포트 확인, 방화벽, 계정, 디렉토리 |
| 접속 C | `m42-client`에서 20022번 포트로 SSH | 환경 변수를 설정한 뒤 새로 연 셸. 키 파일, 앱 실행, 보너스, 최종 점검 |
| 클라이언트 | `m42-client`의 셸 | 바깥에서 보이는 모습 확인 |

### 출력 읽는 법

- `labuser@m42-server:~$`는 실습 서버의 일반 계정, `visitor@m42-client:~$`는 바깥 컴퓨터, `host$`는 Docker가 도는 장비입니다.
- `exit=0`은 앞의 명령이 성공했다는 뜻이고, 다른 숫자는 실패나 거부입니다.
- 출력은 화면 그대로입니다. 줄일 때는 줄 단위로만 골랐고 줄 안은 고치지 않았습니다. 터미널이 앞부분을 잘라 보여 준 긴 명령 3개는 전체를 따로 적었습니다.
- 암호와 키 값은 적지 않았습니다.

## 2. 작업 순서

| 시작 시각 | 단계 | 한 일 | 요구사항 |
|---|---|---|---|
| 08:44:06 | - | 되돌리기 절차 `rollback.md` 작성 | 1, 7 |
| 08:45:45 | 0 | 컨테이너 2대 생성, 일반 계정 `labuser` 준비 | 준비 |
| 08:46:15 | 1 | 콘솔에서 sshd 시작 | 준비 |
| 08:46:17 | 2 | 접속 키 등록 | 준비 |
| 08:46:19 | 3 | 변경 전 상태 기록 (접속 A) | 1, 2 |
| 08:46:21 | 4 | 되돌리기 절차를 서버에도 복사 | 1, 7 |
| 08:46:23 | 5 | 변경 전 root 원격 로그인 확인 | 1 |
| 08:46:23 | 6 | 방화벽 허용 규칙 2개를 먼저 추가 (방화벽은 꺼진 상태) | 1, 2 |
| 08:46:24 | 7 | sshd 설정 백업, 변경, 문법 검사, 적용 | 1 |
| 08:46:26 | 8 | 접속 A를 둔 채 새 접속 B로 점검, root 차단 확인 | 1 |
| 08:46:29 | 9 | 방화벽을 켜기 전 바깥에서 포트 확인 | 2 |
| 08:46:31 | 10 | 방화벽 켜기, 안팎에서 확인 | 2 |
| 08:46:40 | 11 | 계정 3개와 그룹 2개 | 3 |
| 08:46:43 | 12 | sudoers 규칙 한 줄 | 3 |
| 08:46:45 | 13 | 디렉토리와 통과 권한 | 4 |
| 08:46:48 | 14 | `upload_files` 접근 제어 목록 | 4 |
| 08:46:52 | 15 | 접근 제어 목록 동작 실험 | 4 |
| 08:46:54 | 16 | 보안 디렉토리 접근 거부 확인 | 4 |
| 08:46:56 | 17 | 환경 변수 4종 | 5 |
| 08:46:58 | 18 | 키 파일 | 5 |
| 08:47:00 | 19 | 실행 파일 배치 | 6 |
| 08:47:01 | 20 | 실행 점검이 멈추는 경우 확인 | 6 |
| 08:47:11 | 21 | 실행 점검 5단계 통과 | 6 |
| 08:47:17 | 22 | 바깥에서 전체 포트 확인 | 2 |
| 08:47:51 | 23 | 15034번 대기열이 가득 찬 사례 | 6 |
| 08:47:55 | 24 | 일반 계정으로 실행한 앱의 권한 한계 | 6 |
| 08:47:56 | 25 | 앱을 다시 켜 대기열 해소 | 6 |
| 08:48:03 | 26 | 보너스: 되돌리기 전 | 보너스 |
| 08:48:04 | 27 | 보너스: 되돌린 시점 | 보너스 |
| 08:48:13 | 28 | 보너스: 다시 적용한 시점 | 보너스 |
| 08:48:16 | 29 | 최종 점검 | 7 |
| 08:48:23 | 30 | 컨테이너 재시작 뒤 상태 | 추가 |
| 08:48:38 | 31 | 접속 차단 연습 (따로 만든 컨테이너) | 추가 |
| 10:08:58 | 32 | 열린 접속이 살아남는 조건 확인 (따로 만든 컨테이너) | 추가 |
| 10:09:13 | 33 | 설계를 바꿨을 때 확인 (따로 만든 컨테이너) | 추가 |
| 11:18 | 35 | 빠뜨리거나 잘못 적었을 때 확인 (따로 만든 컨테이너) | 추가 |
| 11:19 | 34 | 로그인 방식과 재시작 뒤 설정 확인 | 추가 |

순서에서 지킨 규칙은 세 가지입니다.

1. 되돌리기 절차(08:44:06)가 첫 설정 변경(08:46:23)보다 앞섭니다.
2. 20022번 허용 규칙(08:46:23)이 SSH 포트 변경 적용(08:46:26)보다 앞섭니다.
3. 허용 규칙 2개(08:46:23, 08:46:24)가 방화벽을 켜는 시점(08:46:31)보다 앞섭니다.

## 3. 되돌리기 절차

설정을 바꾸기 전에 적어 둔 `rollback.md`입니다. 접속하는 쪽과 서버에 한 벌씩 두었습니다. 서버에 못 들어가게 되면 서버 안의 문서는 읽을 수 없기 때문입니다.

클라이언트에서 서버로 복사하고, 접속 A에서 시각과 지문을 확인했습니다. `sha256sum`은 파일 내용으로 계산한 지문이라 한 글자만 달라도 값이 바뀝니다.

```text
visitor@m42-client:~$ ls -l --time-style=full-iso rollback.md
-rw-r--r-- 1 visitor visitor 2906 2026-12-23 08:44:06.000000000 +0000 rollback.md
visitor@m42-client:~$ sha256sum rollback.md
0a21e8c1480c85b239fa653c19761ce72b3b5fb3bec2f93d91f8d42fc71d9f81  rollback.md
visitor@m42-client:~$ scp -q rollback.md labuser@m42-server:
labuser@m42-server:~$ date; sha256sum ~/rollback.md
Wed Dec 23 08:46:22 UTC 2026
0a21e8c1480c85b239fa653c19761ce72b3b5fb3bec2f93d91f8d42fc71d9f81  /home/labuser/rollback.md
```

최종 점검(08:48:21)에서 다시 계산한 지문도 같습니다. 작업하는 동안 내용을 고치지 않았다는 근거입니다.

```text
labuser@m42-server:~$ sha256sum ~/rollback.md
0a21e8c1480c85b239fa653c19761ce72b3b5fb3bec2f93d91f8d42fc71d9f81  /home/labuser/rollback.md
```

아래는 적어 둔 내용 그대로입니다.

```text
되돌리기 절차 (설정을 변경하기 전에 적음)

- 서버는 m42-server, 작업 계정은 labuser이다.
- 열려 있는 접속은 새 접속이 되는 것을 확인할 때까지 닫지 않는다.
- 이 문서는 서버와 접속하는 쪽(m42-client)에 한 벌씩 둔다. 서버에 못 들어가면 서버 안의 문서는 읽을 수 없다.
- 여러 항목을 되돌릴 때는 번호가 큰 것부터 한다.

[0] 접속이 끊겼을 때 들어가는 길 (네트워크를 거치지 않는 콘솔)
    Docker 호스트에서 들어간다:
        docker exec -it -u labuser -w /home/labuser m42-server bash -l
    들어간 뒤 방화벽부터 끈다:
        sudo ufw disable

[1] SSH 설정
    변경 전 백업:
        sudo cp -p /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
    되돌리기 (방화벽이 켜져 있으면 22번을 먼저 연다):
        sudo ufw allow 22/tcp
        sudo cp -p /etc/ssh/sshd_config.bak /etc/ssh/sshd_config
        sudo sshd -t
        sudo kill -HUP "$(cat /run/sshd.pid)"
    확인:
        sudo sshd -T | grep -E "^port|^permitrootlogin"
        ss -tlnH | cat

[2] 방화벽 허용 규칙
    되돌리기:
        sudo ufw delete allow 20022/tcp
        sudo ufw delete allow 15034/tcp
    다시 적용:
        sudo ufw allow 20022/tcp
        sudo ufw allow 15034/tcp
    확인:
        sudo ufw status verbose

[3] 계정, 그룹, sudoers 규칙
    되돌리기:
        sudo rm /etc/sudoers.d/agent-admin
        sudo userdel -r agent-test
        sudo userdel -r agent-dev
        sudo userdel -r agent-admin
        sudo groupdel agent-core
        sudo groupdel agent-common
    주의: userdel -r agent-admin은 홈 디렉토리 아래의 agent-app까지 지운다.
    확인:
        getent passwd agent-admin agent-dev agent-test
        getent group agent-common agent-core

[4] 디렉토리와 접근 제어 목록
    agent-test 항목 되돌리기:
        sudo setfacl -x u:agent-test /home/agent-admin/agent-app/upload_files
        sudo setfacl -d -x u:agent-test /home/agent-admin/agent-app/upload_files
    agent-test 항목 다시 적용:
        sudo setfacl -m u:agent-test:r-x /home/agent-admin/agent-app/upload_files
        sudo setfacl -d -m u:agent-test:r-x /home/agent-admin/agent-app/upload_files
    홈 디렉토리 통과 권한 되돌리기:
        sudo setfacl -b /home/agent-admin
    로그 디렉토리 되돌리기:
        sudo rm -r /var/log/agent-app
    확인:
        sudo getfacl /home/agent-admin/agent-app/upload_files

[5] 환경 변수와 키 파일
    되돌리기:
        sudo rm /etc/profile.d/agent-env.sh
        sudo rm /home/agent-admin/agent-app/api_keys/secret.key
    확인 (새 셸에서):
        env | grep AGENT_

[6] 애플리케이션
    끄기:
        sudo pkill -u agent-admin -f agent-app-linux-x86
    확인:
        ps -u agent-admin
        ss -tlnH | grep 15034
```

## 4. 작업 기록

### 단계 0. 컨테이너와 작업 계정

`--cap-add NET_ADMIN`은 컨테이너 안에서 네트워크 설정을 바꿀 권한이고, 방화벽 규칙을 적용할 때 필요합니다. `-p`는 Docker가 도는 장비의 포트를 컨테이너의 포트로 이어 줍니다. 둘 다 컨테이너를 만들 때만 줄 수 있습니다.

```text
host$ docker network create m42-net
215ddce08d8bf4d97ee48d15e10710982318635e6d4f534a7cdc105db3c9b037
host$ docker run -d --name m42-server --hostname m42-server --network m42-net --cap-add NET_ADMIN \
>   -p 127.0.0.1:42022:20022 -p 127.0.0.1:42034:15034 labbase:22.04 sleep infinity
b2a5bed804383f89133730ac299c967f0ffc1ca2f6a25cb5b1e9ebf5b17b76f2
host$ docker run -d --name m42-client --hostname m42-client --network m42-net labbase:22.04 sleep infinity
c33f54d5dc732af84de8d8fb7f4d3270d3e1a1a500425448d6533f79899a5c96
host$ docker exec m42-server bash -c 'umask 022; useradd -m -s /bin/bash -G sudo labuser'
host$ docker exec -it m42-server passwd labuser
New password: 
Retype new password: 
passwd: password updated successfully
host$ docker exec m42-client bash -c 'umask 022; useradd -m -s /bin/bash visitor'
host$ sha256sum agent-app-linux-x86
cdbae8c066e734916b7cd25dc9e651818acf63b2e6817125ede5e85a4de0ff5a  agent-app-linux-x86
host$ docker cp -q agent-app-linux-x86 m42-server:/home/labuser/
host$ docker ps --filter name=m42- --format 'table {{.Names}}\t{{.Image}}\t{{.Ports}}'
NAMES        IMAGE           PORTS
m42-client   labbase:22.04   
m42-server   labbase:22.04   127.0.0.1:42034->15034/tcp, 127.0.0.1:42022->20022/tcp
host$ docker inspect -f '{{.HostConfig.CapAdd}}' m42-server
[CAP_NET_ADMIN]
```

`labuser`에는 암호를 설정했습니다. 키가 없어도 접속할 수 있고, sudo를 쓸 때 이 암호를 확인합니다.

### 단계 1. 콘솔에서 sshd 시작

SSH 서버 프로그램(sshd)을 켭니다. `-E`는 로그를 남길 파일입니다.

```text
labuser@m42-server:~$ sudo -v
[sudo] password for labuser: 
labuser@m42-server:~$ sudo mkdir -p /run/sshd
labuser@m42-server:~$ sudo /usr/sbin/sshd -E /var/log/sshd.log
labuser@m42-server:~$ ss -tlnH | cat
LISTEN 0      128       0.0.0.0:22    0.0.0.0:*
LISTEN 0      4096   127.0.0.11:43895 0.0.0.0:*
```

`LISTEN`은 접속을 기다리는 상태입니다. 처음에는 기본 포트 22번입니다. `127.0.0.11`은 Docker가 넣어 주는 내부 이름 풀이 서버이고, `127.`으로 시작하는 주소라서 바깥에서는 닿지 않습니다.

### 단계 2. 접속 키 등록

클라이언트에서 키 한 쌍을 만들고, 암호로 한 번 접속해 공개 키를 `labuser`에 등록했습니다.

```text
visitor@m42-client:~$ ssh-keygen -q -t ed25519 -N '' -C m42-practice -f ~/.ssh/id_ed25519
visitor@m42-client:~$ ssh-copy-id labuser@m42-server
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/visitor/.ssh/id_ed25519.pub"
The authenticity of host 'm42-server (172.18.0.2)' can't be established.
ED25519 key fingerprint is SHA256:F83W1H1uQ8k8D93b3wB3vswCBgCc3Gqx/yImsTdy6oI.
This key is not known by any other names
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
labuser@m42-server's password: 

Number of key(s) added: 1
```

### 단계 3. 변경 전 상태

여기부터 일반 계정 `labuser`로 실습 서버에 접속한 상태에서 작업합니다(접속 A).

```text
visitor@m42-client:~$ ssh labuser@m42-server
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 6.18.44-fc-v5705 x86_64)
```

```text
labuser@m42-server:~$ sudo -v
[sudo] password for labuser: 
labuser@m42-server:~$ id
uid=1000(labuser) gid=1000(labuser) groups=1000(labuser),27(sudo)
labuser@m42-server:~$ uname -m; grep PRETTY_NAME /etc/os-release
x86_64
PRETTY_NAME="Ubuntu 22.04.5 LTS"
labuser@m42-server:~$ dpkg-query -W sudo openssh-server ufw acl iproute2
acl	2.3.1-1
iproute2	5.15.0-1ubuntu2.2
openssh-server	1:8.9p1-3ubuntu0.18
sudo	1.9.9-1ubuntu2.8
ufw	0.36.1-4ubuntu0.1
labuser@m42-server:~$ dpkg-query -W firewalld
firewalld	
labuser@m42-server:~$ sudo sshd -T | grep -E "^port|^permitrootlogin"
port 22
permitrootlogin without-password
labuser@m42-server:~$ ss -tlnH | cat
LISTEN 0      128       0.0.0.0:22    0.0.0.0:*
LISTEN 0      4096   127.0.0.11:43895 0.0.0.0:*
labuser@m42-server:~$ sudo ufw status
Status: inactive
```

- `permitrootlogin without-password`는 root가 암호로는 못 들어오지만 키로는 들어올 수 있다는 뜻입니다.
- `firewalld`는 버전 칸이 비어 있습니다. 설치되어 있지 않다는 뜻입니다([단계 33](#단계-33-설계를-바꿨을-때)에서 다시 확인).
- 방화벽은 꺼져 있습니다(`inactive`).

### 단계 4. 되돌리기 절차 복사

요구사항 1. 설정을 바꾸기 전에 되돌리기 절차를 서버에도 두었습니다. 출력과 내용은 [3장](#3-되돌리기-절차)에 있습니다.

### 단계 5. 변경 전 root 원격 로그인

요구사항 1. 차단이 무엇을 바꾸는지 비교하려고, root에도 같은 공개 키를 잠시 넣고 바깥에서 접속했습니다.

콘솔:

```text
labuser@m42-server:~$ sudo install -d -m 700 /root/.ssh
labuser@m42-server:~$ sudo install -m 600 ~/.ssh/authorized_keys /root/.ssh/authorized_keys
```

클라이언트:

```text
visitor@m42-client:~$ ssh -o BatchMode=yes root@m42-server id
uid=0(root) gid=0(root) groups=0(root)
```

변경 전에는 root로 바로 들어갑니다(`uid=0(root)`). 이 키는 단계 8에서 지웠습니다.

### 단계 6. 방화벽 허용 규칙 먼저 추가

요구사항 1, 2. SSH 포트를 바꾸기 전, 방화벽을 켜기 전에 허용 규칙 2개를 저장했습니다. 순서가 반대면 방화벽이 켜지는 순간 새 포트가 막혀 들어갈 길이 없어집니다.

```text
labuser@m42-server:~$ sudo ufw allow 20022/tcp
Rules updated
labuser@m42-server:~$ sudo ufw allow 15034/tcp
Rules updated
labuser@m42-server:~$ sudo ufw show added
Added user rules (see 'ufw status' for running firewall):
ufw allow 20022/tcp
ufw allow 15034/tcp
labuser@m42-server:~$ sudo ufw status
Status: inactive
```

`Status: inactive`이므로 규칙은 저장만 되었고 아직 아무것도 막지 않습니다.

### 단계 7. sshd 설정 변경

요구사항 1. 접속 A에서 백업, 수정, 차이 확인, 문법 검사, 적용 순서로 진행했습니다.

```text
labuser@m42-server:~$ sudo cp -p /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
labuser@m42-server:~$ sudo sed -i -e 's/^#Port 22$/Port 20022/' -e 's/^#PermitRootLogin prohibit-password$/PermitRootLogin no/' \
>   /etc/ssh/sshd_config
labuser@m42-server:~$ diff /etc/ssh/sshd_config.bak /etc/ssh/sshd_config
14c14
< #Port 22
---
> Port 20022
33c33
< #PermitRootLogin prohibit-password
---
> PermitRootLogin no
```

바뀐 것은 두 줄입니다. 원래 줄은 `#`으로 시작하는 주석으로, 기본값을 보여 주기만 합니다.

```text
labuser@m42-server:~$ sudo sshd -t; echo "exit=$?"
exit=0
labuser@m42-server:~$ echo 'Prot 20022' > /tmp/typo.conf; sudo sshd -t -f /tmp/typo.conf; echo "exit=$?"; rm /tmp/typo.conf
/tmp/typo.conf: line 1: Bad configuration option: Prot
/tmp/typo.conf: terminating, 1 bad configuration options
exit=255
```

`sshd -t`는 설정 파일의 문법을 검사합니다. 아무 말 없이 `exit=0`이면 통과입니다. 검사가 오타를 잡는지도 확인했습니다. `Port`를 `Prot`로 잘못 적은 임시 파일은 `exit=255`로 걸렸습니다. 문법이 틀린 채로 재시작하면 sshd가 뜨지 않아 새 접속을 모두 잃으므로, 적용 전에 반드시 검사합니다.

```text
labuser@m42-server:~$ sudo sshd -T | grep -E "^port|^permitrootlogin"
port 20022
permitrootlogin no
labuser@m42-server:~$ ss -tlnH | cat
LISTEN 0      128       0.0.0.0:22    0.0.0.0:*
LISTEN 0      4096   127.0.0.11:43895 0.0.0.0:*
labuser@m42-server:~$ sudo kill -HUP "$(cat /run/sshd.pid)"
labuser@m42-server:~$ ss -tlnH | cat
LISTEN 0      128       0.0.0.0:20022 0.0.0.0:*
LISTEN 0      4096   127.0.0.11:43895 0.0.0.0:*
```

`sshd -T`는 설정을 모두 해석한 최종 값을 보여 줍니다. `/etc/ssh/sshd_config.d`의 다른 파일이 값을 덮을 수도 있으므로, 설정 파일만 읽는 것보다 확실합니다. 값은 이미 20022인데 첫 번째 `ss`에서는 아직 22번에서 기다립니다. 실행 중인 sshd는 시작할 때 읽은 설정으로 돌기 때문입니다. `kill -HUP`으로 다시 읽게 한 뒤에 20022로 바뀌었습니다. 그래서 파일의 값과 리슨 상태를 둘 다 확인합니다.

### 단계 8. 새 접속으로 점검

요구사항 1. 접속 A(22번)를 닫지 않은 채 접속 B를 20022번으로 새로 열었습니다. B가 실패하면 열려 있는 A에서 되돌릴 수 있습니다.

```text
visitor@m42-client:~$ ssh -p 20022 labuser@m42-server
```

접속 A:

```text
labuser@m42-server:~$ echo "$SSH_CONNECTION"
172.18.0.3 52204 172.18.0.2 22
```

접속 B:

```text
labuser@m42-server:~$ echo "$SSH_CONNECTION"
172.18.0.3 60256 172.18.0.2 20022
labuser@m42-server:~$ ss -tnH state established | cat
0      0      172.18.0.2:22    172.18.0.3:52204
0      0      172.18.0.2:20022 172.18.0.3:60256
```

`SSH_CONNECTION`은 접속한 쪽의 주소와 포트, 서버의 주소와 포트를 차례로 보여 줍니다. A는 22번, B는 20022번입니다. `ss`에서도 두 연결이 함께 살아 있습니다. sshd는 접속마다 프로세스를 따로 두므로, 설정을 다시 읽어도 이미 맺은 접속은 끊기지 않습니다.

클라이언트에서 새 접속을 세 가지로 시도했습니다. `BatchMode=yes`는 암호를 묻지 않고 키로만 시도하는 옵션입니다.

```text
visitor@m42-client:~$ ssh -p 20022 -o BatchMode=yes labuser@m42-server id; echo "exit=$?"
uid=1000(labuser) gid=1000(labuser) groups=1000(labuser),27(sudo)
exit=0
visitor@m42-client:~$ ssh -p 20022 -o BatchMode=yes root@m42-server id; echo "exit=$?"
root@m42-server: Permission denied (publickey,password).
exit=255
visitor@m42-client:~$ ssh -o BatchMode=yes labuser@m42-server id; echo "exit=$?"
ssh: connect to host m42-server port 22: Connection refused
exit=255
```

- 일반 계정은 새 포트로 들어갑니다.
- root는 단계 5에서 통과한 것과 같은 키인데도 거부됩니다.
- 22번은 기다리는 프로그램이 없어 `Connection refused`입니다.

접속 B에서 본 서버 쪽 기록입니다.

```text
labuser@m42-server:~$ sudo grep -E "listening|SIGHUP|ROOT LOGIN" /var/log/sshd.log
Server listening on 0.0.0.0 port 22.
Received SIGHUP; restarting.
Server listening on 0.0.0.0 port 20022.
ROOT LOGIN REFUSED FROM 172.18.0.3 port 46200
ROOT LOGIN REFUSED FROM 172.18.0.3 port 46200 [preauth]
```

`ROOT LOGIN REFUSED`는 인증은 맞았지만 root라서 거절했다는 뜻입니다. 확인이 끝나 콘솔에서 비교용 root 키를 지웠습니다.

```text
labuser@m42-server:~$ sudo rm -r /root/.ssh
```

### 단계 9. 방화벽을 켜기 전 포트 확인

요구사항 2. 방화벽이 무엇을 바꾸는지 비교하려고, 허용하지 않을 8080번에 시험용 웹 서버를 켜 두었습니다. 단계 10에서 같은 명령을 다시 실행합니다.

접속 B:

```text
labuser@m42-server:~$ mkdir ~/fwtest
labuser@m42-server:~$ python3 -m http.server 8080 --directory ~/fwtest > /dev/null 2>&1 &
[1] 238
labuser@m42-server:~$ ss -tlnH | grep -v 127.0.0.11
LISTEN 0      128       0.0.0.0:20022 0.0.0.0:*
LISTEN 0      5         0.0.0.0:8080  0.0.0.0:*
```

클라이언트:

```text
visitor@m42-client:~$ for p in 20022 15034 22 8080; do nc -zv -w 3 m42-server $p; done
Connection to m42-server (172.18.0.2) 20022 port [tcp/*] succeeded!
nc: connect to m42-server (172.18.0.2) port 15034 (tcp) failed: Connection refused
nc: connect to m42-server (172.18.0.2) port 22 (tcp) failed: Connection refused
Connection to m42-server (172.18.0.2) 8080 port [tcp/http-alt] succeeded!
```

방화벽이 꺼져 있으면 실수로 켜진 8080번에도 바깥에서 들어올 수 있습니다.

### 단계 10. 방화벽 켜기

요구사항 2. 접속 B에서 방화벽을 켰습니다.

```text
labuser@m42-server:~$ sudo ufw enable
Command may disrupt existing ssh connections. Proceed with operation (y|n)? y
Firewall is active and enabled on system startup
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

들어오는 접속은 기본으로 막고(`deny (incoming)`), 허용은 두 줄뿐입니다.

```text
labuser@m42-server:~$ ss -tlnH | grep 8080; curl -s -o /dev/null -w 'HTTP %{http_code}\n' http://127.0.0.1:8080/
LISTEN 0      5         0.0.0.0:8080  0.0.0.0:*
HTTP 200
```

클라이언트에서 단계 9와 같은 명령을 실행했습니다.

```text
visitor@m42-client:~$ for p in 20022 15034 22 8080; do nc -zv -w 3 m42-server $p; done
Connection to m42-server (172.18.0.2) 20022 port [tcp/*] succeeded!
nc: connect to m42-server (172.18.0.2) port 15034 (tcp) failed: Connection refused
nc: connect to m42-server (172.18.0.2) port 22 (tcp) timed out: Operation now in progress
nc: connect to m42-server (172.18.0.2) port 8080 (tcp) timed out: Operation now in progress
visitor@m42-client:~$ ssh -p 20022 -o BatchMode=yes labuser@m42-server whoami
labuser
```

| 포트 | 켜기 전 | 켠 뒤 | 뜻 |
|---|---|---|---|
| 20022 | succeeded | succeeded | 허용한 포트이고 sshd가 기다림 |
| 15034 | Connection refused | Connection refused | 방화벽은 통과했지만 아직 기다리는 앱이 없음 |
| 22 | Connection refused | timed out | 방화벽이 답 없이 버림 |
| 8080 | succeeded | timed out | 서버 안에서는 `HTTP 200`으로 살아 있지만 바깥에서는 막힘 |

`refused`는 "들어왔지만 듣는 프로그램이 없다"는 답이 온 것이고, `timed out`은 답 자체가 없는 것입니다. 이 차이로 방화벽 문제인지 프로그램 문제인지 구분합니다.

이미 열려 있던 접속 A와 비상 통로인 콘솔도 확인했습니다.

```text
labuser@m42-server:~$ echo "old session is still open"
old session is still open
```

접속 A는 허용하지 않은 22번으로 맺은 것인데도 응답합니다. UFW는 커널(운영체제의 중심 프로그램)이 이미 기억하고 있는 연결을 통과시키기 때문입니다. 늘 그런 것은 아닙니다. 멈추는 경우는 [단계 31](#단계-31-접속-차단-연습), 그 까닭은 [단계 32](#단계-32-열린-접속이-살아남는-조건)에 있습니다.

```text
host$ docker exec -u labuser m42-server whoami
labuser
```

IPv6 줄이 없는 이유를 확인하고, 시험용 웹 서버를 껐습니다. 설정은 `IPV6=yes`이지만 컨테이너에 IPv6가 없습니다.

```text
labuser@m42-server:~$ ls /proc/net/if_inet6; grep IPV6 /etc/default/ufw
ls: cannot access '/proc/net/if_inet6': No such file or directory
IPV6=yes
labuser@m42-server:~$ kill %1
```

새 접속과 방화벽이 모두 확인된 뒤에야 접속 A를 닫았습니다.

```text
labuser@m42-server:~$ exit
logout
Connection to m42-server closed.
```

### 단계 11. 계정과 그룹

요구사항 3. 접속 B에서 계정 3개와 그룹 2개를 만들고 소속을 정했습니다. (`Terminated` 줄은 단계 9에서 켠 시험용 웹 서버가 꺼졌다는 알림입니다.)

```text
labuser@m42-server:~$ sudo useradd -m -s /bin/bash agent-admin
[1]+  Terminated              python3 -m http.server 8080 --directory ~/fwtest > /dev/null 2>&1
labuser@m42-server:~$ sudo useradd -m -s /bin/bash agent-dev
labuser@m42-server:~$ sudo useradd -m -s /bin/bash agent-test
labuser@m42-server:~$ sudo groupadd agent-common
labuser@m42-server:~$ sudo groupadd agent-core
labuser@m42-server:~$ sudo usermod -aG agent-common,agent-core agent-admin
labuser@m42-server:~$ sudo usermod -aG agent-common,agent-core agent-dev
labuser@m42-server:~$ sudo usermod -aG agent-common agent-test
```

`-aG`는 지금 속한 그룹을 유지하면서 더하는 옵션입니다. `-a`를 빼면 적지 않은 추가 그룹에서 빠집니다.

```text
labuser@m42-server:~$ id agent-admin
uid=1001(agent-admin) gid=1001(agent-admin) groups=1001(agent-admin),1004(agent-common),1005(agent-core)
labuser@m42-server:~$ id agent-dev
uid=1002(agent-dev) gid=1002(agent-dev) groups=1002(agent-dev),1004(agent-common),1005(agent-core)
labuser@m42-server:~$ id agent-test
uid=1003(agent-test) gid=1003(agent-test) groups=1003(agent-test),1004(agent-common)
labuser@m42-server:~$ id labuser
uid=1000(labuser) gid=1000(labuser) groups=1000(labuser),27(sudo)
labuser@m42-server:~$ getent group agent-common agent-core
agent-common:x:1004:agent-admin,agent-dev,agent-test
agent-core:x:1005:agent-admin,agent-dev
labuser@m42-server:~$ for u in labuser agent-admin agent-dev agent-test; do sudo passwd -S $u; done
labuser P 12/23/2026 0 99999 7 -1
agent-admin L 12/23/2026 0 99999 7 -1
agent-dev L 12/23/2026 0 99999 7 -1
agent-test L 12/23/2026 0 99999 7 -1
```

- `agent-admin`과 `agent-dev`는 `agent-common`, `agent-core`에 모두 속하고, `agent-test`는 `agent-common`에만 속합니다.
- 작업 계정 `labuser`는 두 그룹 어디에도 속하지 않습니다.
- `passwd -S`의 `L`은 암호가 잠겨 있다는 뜻입니다. 역할 계정으로는 암호 로그인을 할 수 없고, `sudo -u`로 자격을 빌려 확인합니다.

### 단계 12. sudoers 규칙

요구사항 3. `agent-admin`이 암호 없이 `sudo ufw status`만 실행할 수 있게 규칙 한 줄을 두었습니다. 초안을 먼저 검사하고, 통과한 파일만 설치했습니다.

```text
labuser@m42-server:~$ echo 'agent-admin ALL=(root) NOPASSWD: /usr/sbin/ufw status' > ~/agent-admin.sudoers
labuser@m42-server:~$ visudo -cf ~/agent-admin.sudoers
/home/labuser/agent-admin.sudoers: parsed OK
labuser@m42-server:~$ sudo install -o root -g root -m 440 ~/agent-admin.sudoers /etc/sudoers.d/agent-admin
labuser@m42-server:~$ sudo visudo -cf /etc/sudoers.d/agent-admin
/etc/sudoers.d/agent-admin: parsed OK
labuser@m42-server:~$ sudo ls -l /etc/sudoers.d/agent-admin; sudo cat /etc/sudoers.d/agent-admin
-r--r----- 1 root root 54 Dec 23 08:46 /etc/sudoers.d/agent-admin
agent-admin ALL=(root) NOPASSWD: /usr/sbin/ufw status
```

규칙은 "`agent-admin`이, 모든 호스트에서(`ALL`), root 자격으로(`(root)`), 암호 없이(`NOPASSWD:`), `/usr/sbin/ufw status`를 실행할 수 있다"로 읽습니다. 인자까지 적었으므로 다른 `ufw` 명령은 해당하지 않습니다. `ufw status verbose`도 거부된다는 것은 [단계 33](#단계-33-설계를-바꿨을-때)에서 확인했습니다.

```text
labuser@m42-server:~$ sudo -u agent-admin sudo -n ufw status
Status: active

To                         Action      From
--                         ------      ----
20022/tcp                  ALLOW       Anywhere                  
15034/tcp                  ALLOW       Anywhere                  

labuser@m42-server:~$ sudo -u agent-admin sudo -n ufw disable; echo "exit=$?"
sudo: a password is required
exit=1
labuser@m42-server:~$ sudo -l -U agent-admin | tail -2
User agent-admin may run the following commands on m42-server:
    (root) NOPASSWD: /usr/sbin/ufw status
```

`status`는 되고 `disable`은 거부됩니다. `sudo -n`은 암호가 필요하면 묻지 않고 실패하는 옵션입니다.

문법 검사가 실제로 걸러 내는지도 확인했습니다. 아래 파일은 `NOPASSWD` 뒤의 콜론을 빠뜨린 것입니다.

```text
labuser@m42-server:~$ echo 'agent-admin ALL=(root) NOPASSWD /usr/sbin/ufw status' > /tmp/typo.sudoers
labuser@m42-server:~$ visudo -cf /tmp/typo.sudoers; echo "exit=$?"; rm /tmp/typo.sudoers
/tmp/typo.sudoers:1:53: syntax error
agent-admin ALL=(root) NOPASSWD /usr/sbin/ufw status
                                                    ^
exit=1
```

### 단계 13. 디렉토리와 통과 권한

요구사항 4. 기준 디렉토리는 `/home/agent-admin/agent-app`으로 정했습니다. 이 경로가 요구사항 5의 `AGENT_HOME`입니다.

| 디렉토리 | 소유자:그룹 | 권한 | 뜻 |
|---|---|---|---|
| `/home/agent-admin/agent-app` | `agent-admin:agent-common` | `750` | 공용 그룹은 들어가 볼 수만 있음 |
| `/home/agent-admin/agent-app/upload_files` | `agent-admin:agent-common` | `2770` | 공용 그룹이 읽고 씀 |
| `/home/agent-admin/agent-app/api_keys` | `agent-admin:agent-core` | `2770` | 핵심 그룹만 읽고 씀 |
| `/var/log/agent-app` | `agent-admin:agent-core` | `2770` | 핵심 그룹만 읽고 씀 |

`2770`의 맨 앞 2는 setgid입니다. 이 디렉토리 안에 새로 만든 파일은 만든 사람의 기본 그룹이 아니라 디렉토리의 그룹을 물려받습니다.

```text
labuser@m42-server:~$ sudo mkdir /home/agent-admin/agent-app
labuser@m42-server:~$ sudo mkdir /home/agent-admin/agent-app/upload_files /home/agent-admin/agent-app/api_keys /var/log/agent-app
labuser@m42-server:~$ sudo chown agent-admin:agent-common /home/agent-admin/agent-app /home/agent-admin/agent-app/upload_files
labuser@m42-server:~$ sudo chown agent-admin:agent-core /home/agent-admin/agent-app/api_keys /var/log/agent-app
labuser@m42-server:~$ sudo chmod 750 /home/agent-admin/agent-app
labuser@m42-server:~$ sudo chmod 2770 /home/agent-admin/agent-app/upload_files /home/agent-admin/agent-app/api_keys /var/log/agent-app
```

```bash
sudo ls -ld /home/agent-admin /home/agent-admin/agent-app /home/agent-admin/agent-app/upload_files /home/agent-admin/agent-app/api_keys /var/log/agent-app
```

```text
drwxr-x--- 3 agent-admin agent-admin  4096 Dec 23 08:46 /home/agent-admin
drwxr-x--- 4 agent-admin agent-common 4096 Dec 23 08:46 /home/agent-admin/agent-app
drwxrws--- 2 agent-admin agent-core   4096 Dec 23 08:46 /home/agent-admin/agent-app/api_keys
drwxrws--- 2 agent-admin agent-common 4096 Dec 23 08:46 /home/agent-admin/agent-app/upload_files
drwxrws--- 2 agent-admin agent-core   4096 Dec 23 08:46 /var/log/agent-app
```

그런데 권한을 준 `agent-dev`가 거부되었습니다.

```text
labuser@m42-server:~$ sudo -u agent-dev ls -l /home/agent-admin/agent-app/upload_files; echo "exit=$?"
ls: cannot access '/home/agent-admin/agent-app/upload_files': Permission denied
exit=2
labuser@m42-server:~$ sudo namei -l /home/agent-admin/agent-app/upload_files
f: /home/agent-admin/agent-app/upload_files
drwxr-xr-x root        root         /
drwxr-xr-x root        root         home
drwxr-x--- agent-admin agent-admin  agent-admin
drwxr-x--- agent-admin agent-common agent-app
drwxrws--- agent-admin agent-common upload_files
```

`namei -l`은 경로를 한 단계씩 나눠 권한을 보여 줍니다. 디렉토리를 지나가려면 실행 권한(x)이 필요한데, 홈 디렉토리 `/home/agent-admin`이 `drwxr-x--- agent-admin agent-admin`이라 이 그룹이 아닌 계정은 지나가지 못합니다.

방법 1은 모든 사용자에게 x를 여는 것입니다. 상관없는 계정 `labuser`까지 홈 안의 파일을 읽게 되어 바로 되돌렸습니다.

```text
labuser@m42-server:~$ sudo chmod o+x /home/agent-admin; head -1 /home/agent-admin/.bashrc
# ~/.bashrc: executed by bash(1) for non-login shells.
labuser@m42-server:~$ sudo chmod o-x /home/agent-admin
```

방법 2는 공용 그룹에만 통과 권한을 주는 접근 제어 목록이고, 이 방법을 택했습니다.

```text
labuser@m42-server:~$ sudo setfacl -m g:agent-common:--x /home/agent-admin
labuser@m42-server:~$ head -1 /home/agent-admin/.bashrc
head: cannot open '/home/agent-admin/.bashrc' for reading: Permission denied
labuser@m42-server:~$ sudo -u agent-dev ls -ld /home/agent-admin/agent-app/upload_files
drwxrws--- 2 agent-admin agent-common 4096 Dec 23 08:46 /home/agent-admin/agent-app/upload_files
labuser@m42-server:~$ sudo getfacl -p /home/agent-admin
# file: /home/agent-admin
# owner: agent-admin
# group: agent-admin
user::rwx
group::r-x
group:agent-common:--x
mask::r-x
other::---
```

`labuser`는 다시 막히고 `agent-dev`는 통과합니다. `--x`는 지나갈 수만 있고 목록은 볼 수 없는 권한입니다.

### 단계 14. upload_files 접근 제어 목록

요구사항 4. `agent-test`만 `upload_files`를 읽기로 제한했습니다. 접근 제어 목록(ACL)은 소유자, 그룹, 기타라는 세 칸 말고도 계정이나 그룹을 하나씩 지정해 권한을 주는 설정입니다.

(1) 설정하기 전에는 `agent-test`도 공용 그룹의 권한으로 파일을 만들 수 있습니다.

```text
labuser@m42-server:~$ sudo -u agent-test touch /home/agent-admin/agent-app/upload_files/by-test.txt; echo "exit=$?"
exit=0
labuser@m42-server:~$ sudo ls -l /home/agent-admin/agent-app/upload_files
total 0
-rw-rw-r-- 1 agent-test agent-common 0 Dec 23 08:46 by-test.txt
labuser@m42-server:~$ sudo rm /home/agent-admin/agent-app/upload_files/by-test.txt
```

(2) 디렉토리에 `agent-test` 항목을 넣으면 파일을 만들 수 없습니다.

```text
labuser@m42-server:~$ sudo setfacl -m u:agent-test:r-x /home/agent-admin/agent-app/upload_files
labuser@m42-server:~$ sudo -u agent-test touch /home/agent-admin/agent-app/upload_files/by-test.txt; echo "exit=$?"
touch: cannot touch '/home/agent-admin/agent-app/upload_files/by-test.txt': Permission denied
exit=1
```

(3) 그런데 남이 만든 파일의 내용은 고칠 수 있었습니다. `agent-dev`가 만든 `draft1.txt`에 `agent-test`가 한 줄을 덧붙입니다.

```text
labuser@m42-server:~$ echo "draft 1" | sudo -u agent-dev tee /home/agent-admin/agent-app/upload_files/draft1.txt
draft 1
```

```bash
echo "changed by agent-test" | sudo -u agent-test tee -a /home/agent-admin/agent-app/upload_files/draft1.txt > /dev/null; echo "exit=$?"
```

```text
exit=0
labuser@m42-server:~$ sudo cat /home/agent-admin/agent-app/upload_files/draft1.txt
draft 1
changed by agent-test
```

디렉토리의 쓰기 권한은 그 안에 파일을 만들고 지우는 일을 정하고, 파일의 내용은 파일 자신의 권한이 정합니다. 디렉토리에 넣은 항목은 새 파일에 이어지지 않아서 `agent-test`는 그룹의 쓰기 권한으로 고칠 수 있었습니다.

(4) 기본 접근 제어 목록(`-d`)을 넣으면 뒤에 생기는 파일이 항목을 물려받습니다. 같은 시도가 거부되고, 읽기는 됩니다.

```text
labuser@m42-server:~$ sudo setfacl -d -m u:agent-test:r-x /home/agent-admin/agent-app/upload_files
labuser@m42-server:~$ echo "draft 2" | sudo -u agent-dev tee /home/agent-admin/agent-app/upload_files/draft2.txt
draft 2
```

```bash
echo "changed by agent-test" | sudo -u agent-test tee -a /home/agent-admin/agent-app/upload_files/draft2.txt > /dev/null; echo "exit=$?"
```

```text
tee: /home/agent-admin/agent-app/upload_files/draft2.txt: Permission denied
exit=1
labuser@m42-server:~$ sudo -u agent-test cat /home/agent-admin/agent-app/upload_files/draft2.txt
draft 2
```

두 파일을 비교하면 차이가 보입니다. `draft1.txt`에는 `agent-test` 항목이 없고 `draft2.txt`에는 있습니다.

```text
labuser@m42-server:~$ sudo getfacl /home/agent-admin/agent-app/upload_files/draft1.txt /home/agent-admin/agent-app/upload_files/draft2.txt
getfacl: Removing leading '/' from absolute path names
# file: home/agent-admin/agent-app/upload_files/draft1.txt
# owner: agent-dev
# group: agent-common
user::rw-
group::rw-
other::r--

# file: home/agent-admin/agent-app/upload_files/draft2.txt
# owner: agent-dev
# group: agent-common
user::rw-
user:agent-test:r-x		#effective:r--
group::rwx			#effective:rw-
mask::rw-
other::---
```

`#effective`는 mask까지 적용한 실제 권한입니다. mask는 소유자와 기타를 뺀 나머지 항목이 가질 수 있는 권한의 상한입니다.

(5) 디렉토리의 최종 설정입니다.

```text
labuser@m42-server:~$ sudo getfacl /home/agent-admin/agent-app/upload_files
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
```

(6) 공용 그룹의 정상적인 사용입니다. `agent-dev`와 `agent-admin`은 쓰고, `agent-test`는 읽습니다.

```text
labuser@m42-server:~$ sudo rm /home/agent-admin/agent-app/upload_files/draft1.txt /home/agent-admin/agent-app/upload_files/draft2.txt
labuser@m42-server:~$ echo "shared notice" | sudo -u agent-dev tee /home/agent-admin/agent-app/upload_files/notice.txt
shared notice
labuser@m42-server:~$ echo "checked by agent-admin" | sudo -u agent-admin tee -a /home/agent-admin/agent-app/upload_files/notice.txt
checked by agent-admin
labuser@m42-server:~$ sudo -u agent-test cat /home/agent-admin/agent-app/upload_files/notice.txt
shared notice
checked by agent-admin
```

### 단계 15. 접근 제어 목록 동작 실험

요구사항 4. 왜 그룹 항목이 아니라 계정 항목이어야 하는지, mask가 무엇을 하는지를 임시 디렉토리에서 확인했습니다.

```text
labuser@m42-server:~$ sudo mkdir /tmp/acl-lab; sudo chown agent-admin:agent-common /tmp/acl-lab; sudo chmod 2770 /tmp/acl-lab
labuser@m42-server:~$ sudo setfacl -m g:agent-test:r-x /tmp/acl-lab
labuser@m42-server:~$ sudo -u agent-test touch /tmp/acl-lab/by-group-entry; echo "exit=$?"
exit=0
labuser@m42-server:~$ sudo setfacl -x g:agent-test -m u:agent-test:r-x /tmp/acl-lab
labuser@m42-server:~$ sudo -u agent-test touch /tmp/acl-lab/by-user-entry; echo "exit=$?"
touch: cannot touch '/tmp/acl-lab/by-user-entry': Permission denied
exit=1
```

`agent-test` 그룹에 `r-x`를 줘도 파일이 만들어집니다. 그룹 권한은 속한 그룹 가운데 하나라도 허용하면 통과이고, `agent-test`는 쓰기가 되는 `agent-common`에도 속하기 때문입니다. 계정 항목은 그룹보다 먼저 검사되므로 `r-x`에서 판정이 끝납니다.

```text
labuser@m42-server:~$ sudo chmod g-w /tmp/acl-lab
labuser@m42-server:~$ sudo getfacl -p /tmp/acl-lab
# file: /tmp/acl-lab
# owner: agent-admin
# group: agent-common
# flags: -s-
user::rwx
user:agent-test:r-x
group::rwx			#effective:r-x
mask::r-x
other::---

labuser@m42-server:~$ sudo -u agent-dev touch /tmp/acl-lab/by-dev; echo "exit=$?"
touch: cannot touch '/tmp/acl-lab/by-dev': Permission denied
exit=1
labuser@m42-server:~$ sudo setfacl -m m::rwx /tmp/acl-lab
labuser@m42-server:~$ sudo -u agent-dev touch /tmp/acl-lab/by-dev; echo "exit=$?"
exit=0
labuser@m42-server:~$ sudo rm -r /tmp/acl-lab
```

접근 제어 목록이 있는 디렉토리에 `chmod g-w`를 하면 그룹 항목이 아니라 mask가 줄어듭니다. `group::rwx`라고 적혀 있어도 `#effective:r-x`라서 `agent-dev`가 막혔습니다. mask를 되돌리자 다시 됩니다.

### 단계 16. 보안 디렉토리 접근 거부

요구사항 4. 핵심 그룹에 속하지 않은 `agent-test`로 두 디렉토리에 접근했습니다. 비교를 위해 핵심 그룹인 `agent-dev`도 확인했습니다.

```text
labuser@m42-server:~$ sudo -u agent-test ls /home/agent-admin/agent-app/api_keys; echo "exit=$?"
ls: cannot open directory '/home/agent-admin/agent-app/api_keys': Permission denied
exit=2
labuser@m42-server:~$ sudo -u agent-test ls /var/log/agent-app; echo "exit=$?"
ls: cannot open directory '/var/log/agent-app': Permission denied
exit=2
labuser@m42-server:~$ sudo -u agent-test touch /var/log/agent-app/by-test.log; echo "exit=$?"
touch: cannot touch '/var/log/agent-app/by-test.log': Permission denied
exit=1
labuser@m42-server:~$ sudo -u agent-dev touch /var/log/agent-app/by-dev.log; echo "exit=$?"
exit=0
labuser@m42-server:~$ sudo -u agent-dev ls -l /var/log/agent-app
total 0
-rw-rw-r-- 1 agent-dev agent-core 0 Dec 23 08:46 by-dev.log
labuser@m42-server:~$ sudo rm /var/log/agent-app/by-dev.log
```

`agent-test`는 목록 보기와 쓰기가 모두 거부되고, `agent-dev`는 로그 디렉토리에 파일을 만듭니다.

### 단계 17. 환경 변수

요구사항 5. 모든 사용자의 로그인 셸이 읽는 `/etc/profile.d`에 파일 하나를 두고, 4종을 절대 경로로 적었습니다.

```text
labuser@m42-server:~$ sudo tee /etc/profile.d/agent-env.sh > /dev/null <<'EOF'
> export AGENT_HOME=/home/agent-admin/agent-app
> export AGENT_PORT=15034
> export AGENT_UPLOAD_DIR=/home/agent-admin/agent-app/upload_files
> export AGENT_KEY_PATH=/home/agent-admin/agent-app/api_keys
> EOF
labuser@m42-server:~$ ls -l /etc/profile.d/agent-env.sh
-rw-r--r-- 1 root root 194 Dec 23 08:46 /etc/profile.d/agent-env.sh
labuser@m42-server:~$ env | grep AGENT_; echo "exit=$?"
exit=1
```

이미 열려 있던 접속 B에는 변수가 없습니다(`exit=1`). 이 파일은 로그인 셸이 시작할 때 한 번 읽힙니다. 그래서 새로 접속한 셸(접속 C)에서 확인했습니다.

```text
visitor@m42-client:~$ ssh -p 20022 labuser@m42-server
```

```text
labuser@m42-server:~$ env | grep AGENT_
AGENT_UPLOAD_DIR=/home/agent-admin/agent-app/upload_files
AGENT_PORT=15034
AGENT_KEY_PATH=/home/agent-admin/agent-app/api_keys
AGENT_HOME=/home/agent-admin/agent-app
labuser@m42-server:~$ sudo -iu agent-admin env | grep AGENT_
AGENT_UPLOAD_DIR=/home/agent-admin/agent-app/upload_files
AGENT_PORT=15034
AGENT_KEY_PATH=/home/agent-admin/agent-app/api_keys
AGENT_HOME=/home/agent-admin/agent-app
labuser@m42-server:~$ sudo -u agent-admin env | grep AGENT_; echo "exit=$?"
exit=1
```

- 새 셸에서 4종이 모두 읽힙니다. `agent-admin`의 로그인 셸(`sudo -iu`)에서도 같습니다.
- `sudo -u`로 명령만 실행하면 변수가 넘어가지 않습니다(`exit=1`). sudo는 부른 사람의 환경 변수를 대부분 비우고 시작합니다. 그래서 앱을 실행할 때는 4종을 명시해서 넘깁니다.

### 단계 18. 키 파일

요구사항 5. 빈 파일을 `640` 권한으로 먼저 만든 뒤 값을 넣었습니다. 순서가 반대면 값이 든 파일이 잠깐 넓은 권한으로 놓일 수 있습니다. 값은 화면에 보이지 않는 입력(`read -s`)으로 받아 변수로만 넘겼습니다.

```text
labuser@m42-server:~$ sudo install -o agent-admin -g agent-core -m 640 /dev/null "$AGENT_KEY_PATH/secret.key"
labuser@m42-server:~$ read -rsp "key value (hidden): " KEY_VALUE; echo
key value (hidden): 
labuser@m42-server:~$ printf '%s\n' "$KEY_VALUE" | sudo tee "$AGENT_KEY_PATH/secret.key" > /dev/null; unset KEY_VALUE
labuser@m42-server:~$ sudo wc -lc "$AGENT_KEY_PATH/secret.key"
 1 19 /home/agent-admin/agent-app/api_keys/secret.key
```

`1 19`는 한 줄, 19바이트라는 뜻입니다. 값을 보여 주지 않고 한 줄만 들어 있음을 확인합니다.

```text
labuser@m42-server:~$ sudo stat -c '%a %U:%G %n' "$AGENT_KEY_PATH" "$AGENT_KEY_PATH/secret.key" /var/log/agent-app
2770 agent-admin:agent-core /home/agent-admin/agent-app/api_keys
640 agent-admin:agent-core /home/agent-admin/agent-app/api_keys/secret.key
2770 agent-admin:agent-core /var/log/agent-app
labuser@m42-server:~$ sudo -u agent-dev wc -c "$AGENT_KEY_PATH/secret.key"
19 /home/agent-admin/agent-app/api_keys/secret.key
labuser@m42-server:~$ sudo -u agent-test cat "$AGENT_KEY_PATH/secret.key"; echo "exit=$?"
cat: /home/agent-admin/agent-app/api_keys/secret.key: Permission denied
exit=1
```

핵심 그룹인 `agent-dev`는 읽을 수 있고, `agent-test`는 거부됩니다.

### 단계 19. 실행 파일 배치

요구사항 6. 장비가 `x86_64`이므로 제공된 2종 가운데 `agent-app-linux-x86`을 `$AGENT_HOME` 바로 아래에 두었습니다.

```text
labuser@m42-server:~$ uname -m
x86_64
labuser@m42-server:~$ sudo install -o agent-admin -g agent-core -m 750 ~/agent-app-linux-x86 "$AGENT_HOME/"
labuser@m42-server:~$ sudo sha256sum "$AGENT_HOME/agent-app-linux-x86"
cdbae8c066e734916b7cd25dc9e651818acf63b2e6817125ede5e85a4de0ff5a  /home/agent-admin/agent-app/agent-app-linux-x86
labuser@m42-server:~$ sudo ls -l "$AGENT_HOME"
total 6356
-rwxr-x---  1 agent-admin agent-core   6498144 Dec 23 08:47 agent-app-linux-x86
drwxrws---  2 agent-admin agent-core      4096 Dec 23 08:46 api_keys
drwxrws---+ 2 agent-admin agent-common    4096 Dec 23 08:46 upload_files
```

지문이 단계 0에서 본 원본과 같습니다. 제공 파일을 고치지 않았다는 근거입니다.

### 단계 20. 실행 점검이 멈추는 경우

요구사항 6. 설정을 하나씩 일부러 어긋나게 하고 실행해, 어느 단계에서 멈추는지 확인했습니다. 원인과 조치는 [6장](#6-문제-해결-사례)에 표로 정리했습니다.

(1) 환경 변수를 넘기지 않음

```text
labuser@m42-server:~$ sudo -u agent-admin "$AGENT_HOME/agent-app-linux-x86"; echo "exit=$?"
>>> Starting Agent Boot Sequence...
[1/5] Checking User Account               [OK]
   ... Running as service user 'agent-admin' (uid=1001)
[2/5] Verifying Environment Variables     [FAIL]
   >>> Critical Env 'AGENT_HOME' is missing.
Traceback (most recent call last):
  File "linux_pbl.py", line 456, in <module>
  File "linux_pbl.py", line 156, in check_required_files
  File "posixpath.py", line 76, in join
TypeError: expected str, bytes or os.PathLike object, not NoneType
[PYI-725:ERROR] Failed to execute script 'linux_pbl' due to unhandled exception!
exit=1
```

반복해서 쓸 실행 명령을 함수로 묶었습니다. 네 환경 변수를 넘겨 `agent-admin` 계정으로 실행 파일을 실행합니다. `"$@"` 자리에 바꿔 볼 값을 넣습니다.

```text
labuser@m42-server:~$ run_app() { sudo -u agent-admin env AGENT_HOME="$AGENT_HOME" AGENT_PORT="$AGENT_PORT" \
>   AGENT_UPLOAD_DIR="$AGENT_UPLOAD_DIR" AGENT_KEY_PATH="$AGENT_KEY_PATH" "$@" \
>   "$AGENT_HOME/agent-app-linux-x86"; echo "exit=$?"; }
```

(2) `AGENT_KEY_PATH`에 디렉토리가 아니라 파일 경로를 줌

```text
labuser@m42-server:~$ run_app AGENT_KEY_PATH="$AGENT_KEY_PATH/secret.key"
>>> Starting Agent Boot Sequence...
[1/5] Checking User Account               [OK]
   ... Running as service user 'agent-admin' (uid=1001)
[2/5] Verifying Environment Variables     [FAIL]
   >>> Key Path Mismatch. Expected: /home/agent-admin/agent-app/api_keys
[3/5] Checking Required Files             [FAIL]
   >>> Skipped due to previous critical failure.
[4/5] Checking Port Availability          [FAIL]
   >>> Skipped due to previous critical failure.
[5/5] Verifying Log Permission            [FAIL]
   >>> Skipped due to previous critical failure.
--------------------------------------------------
System Boot Failed. Process Terminated.
exit=1
```

2단계가 실패하면 뒤의 단계는 검사하지 않고 `Skipped`로 끝납니다. 아래부터는 멈춘 곳까지만 옮깁니다.

(3) `AGENT_UPLOAD_DIR`에 상대 경로를 줌

```text
labuser@m42-server:~$ run_app AGENT_UPLOAD_DIR=upload_files
>>> Starting Agent Boot Sequence...
[1/5] Checking User Account               [OK]
   ... Running as service user 'agent-admin' (uid=1001)
[2/5] Verifying Environment Variables     [FAIL]
   >>> Upload Path Mismatch. Expected: /home/agent-admin/agent-app/upload_files
```

(4) 다른 포트 번호를 줌

```text
labuser@m42-server:~$ run_app AGENT_PORT=15035
>>> Starting Agent Boot Sequence...
[1/5] Checking User Account               [OK]
   ... Running as service user 'agent-admin' (uid=1001)
[2/5] Verifying Environment Variables     [FAIL]
   >>> Port mismatch (Expected 15034, Got 15035)
```

(5) 키 파일이 없음. 확인한 뒤 원래 이름으로 돌려놓았습니다.

```text
labuser@m42-server:~$ sudo mv "$AGENT_KEY_PATH/secret.key" "$AGENT_KEY_PATH/secret.key.off"
labuser@m42-server:~$ run_app
>>> Starting Agent Boot Sequence...
[1/5] Checking User Account               [OK]
   ... Running as service user 'agent-admin' (uid=1001)
[2/5] Verifying Environment Variables     [OK]
   ... All required Envs correct
[3/5] Checking Required Files             [FAIL]
   >>> Missing File: secret.key
   >>>    (Expected location: /home/agent-admin/agent-app/api_keys/secret.key)
```

```text
labuser@m42-server:~$ sudo mv "$AGENT_KEY_PATH/secret.key.off" "$AGENT_KEY_PATH/secret.key"
```

(6) 로그 디렉토리에 쓸 수 없음. 확인한 뒤 원래 소유자와 권한으로 돌려놓았습니다.

```text
labuser@m42-server:~$ sudo chown root:root /var/log/agent-app; sudo chmod 755 /var/log/agent-app
labuser@m42-server:~$ run_app
>>> Starting Agent Boot Sequence...
[1/5] Checking User Account               [OK]
   ... Running as service user 'agent-admin' (uid=1001)
[2/5] Verifying Environment Variables     [OK]
   ... All required Envs correct
[3/5] Checking Required Files             [OK]
   ... Verified 'secret.key' with correct key string.
[4/5] Checking Port Availability          [OK]
   ... Port 15034 is available.
[5/5] Verifying Log Permission            [FAIL]
   >>> Permission Denied: User 'agent-admin' cannot write to /var/log/agent-app
--------------------------------------------------
System Boot Failed. Process Terminated.
exit=1
labuser@m42-server:~$ sudo chown agent-admin:agent-core /var/log/agent-app; sudo chmod 2770 /var/log/agent-app
```

### 단계 21. 실행 점검 5단계 통과

요구사항 6. `nohup ... &`로 접속이 끊겨도 계속 돌게 하고, 출력은 파일로 받았습니다.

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

- 다섯 단계가 모두 `[OK]`이고 마지막에 `Agent READY`가 나왔습니다.
- `0.0.0.0:15034`가 `LISTEN` 상태입니다.
- `ps -u agent-admin`에 애플리케이션 프로세스가 둘입니다.

두 프로세스의 관계와 세는 방법을 확인했습니다.

```text
labuser@m42-server:~$ ps -u agent-admin -o pid,ppid,user:12,ni,comm,args
    PID    PPID USER          NI COMMAND         COMMAND
    766     765 agent-admin    0 agent-app-linux /home/agent-admin/agent-app/agent-app-linux-x86
    767     766 agent-admin   10 agent-app-linux /home/agent-admin/agent-app/agent-app-linux-x86
labuser@m42-server:~$ ps -u agent-admin -o comm= | grep -c agent-app; ps -ef | grep -c "[a]gent-app-linux"
2
4
labuser@m42-server:~$ ps -ef | grep "[a]gent-app-linux" | cut -c1-110
root         764     669  0 08:47 pts/1    00:00:00 sudo -u agent-admin env AGENT_HOME=/home/agent-admin/agent
root         765     764  0 08:47 pts/3    00:00:00 sudo -u agent-admin env AGENT_HOME=/home/agent-admin/agent
agent-a+     766     765  1 08:47 pts/3    00:00:00 /home/agent-admin/agent-app/agent-app-linux-x86
agent-a+     767     766 11 08:47 pts/3    00:00:00 /home/agent-admin/agent-app/agent-app-linux-x86
labuser@m42-server:~$ sudo -u agent-admin ss -tlnpH | grep 15034
LISTEN 0      1         0.0.0.0:15034 0.0.0.0:* users:(("agent-app-linux",pid=767,fd=4))
```

- 767의 부모(PPID)가 766입니다. 766이 본 프로세스, 767이 작업 프로세스이고, 포트를 연 것은 767입니다.
- 계정으로 거르면 2, 거르지 않으면 4입니다. root가 가진 `sudo` 프로세스 2개의 명령줄에도 앱 이름이 들어 있기 때문입니다.
- 여기서는 `labuser`의 셸에서 실행해 `agent-admin`의 셸이 목록에 없습니다. `sudo -iu agent-admin`으로 셸을 열어 실행하면 `bash`도 함께 보이므로, 어느 경우든 앱 이름으로 한 번 더 거릅니다.

앱이 떠 있는 상태에서 한 번 더 실행하면 4단계에서 멈춥니다.

```text
labuser@m42-server:~$ run_app
>>> Starting Agent Boot Sequence...
[1/5] Checking User Account               [OK]
   ... Running as service user 'agent-admin' (uid=1001)
[2/5] Verifying Environment Variables     [OK]
   ... All required Envs correct
[3/5] Checking Required Files             [OK]
   ... Verified 'secret.key' with correct key string.
[4/5] Checking Port Availability          [FAIL]
   >>> Port 15034 is already in use.
```

### 단계 22. 바깥에서 본 포트

요구사항 2. 앱이 뜬 뒤 클라이언트에서 확인했습니다. `nmap`은 열린 포트를 찾는 검사 도구이고, `-p-`는 1번부터 65535번까지 전부라는 뜻입니다. 남의 서버에는 쓰지 않습니다.

```text
visitor@m42-client:~$ nc -zv -w 3 m42-server 15034
Connection to m42-server (172.18.0.2) 15034 port [tcp/*] succeeded!
```

```text
host$ docker exec m42-client nmap -Pn -T4 --min-rate 4000 -p- m42-server
Starting Nmap 7.80 ( https://nmap.org ) at 2026-12-23 08:47 UTC
Nmap scan report for m42-server (172.18.0.2)
Host is up (0.000048s latency).
rDNS record for 172.18.0.2: m42-server.m42-net
Not shown: 65533 filtered ports
PORT      STATE SERVICE
15034/tcp open  unknown
20022/tcp open  unknown
MAC Address: A2:56:0C:4C:EC:9B (Unknown)

Nmap done: 1 IP address (1 host up) scanned in 33.07 seconds
```

열린 포트는 15034와 20022 둘뿐이고, 나머지 65533개는 `filtered`(답 없음, 방화벽이 버림)입니다. `ufw status`는 정한 규칙이고, 이 결과는 바깥에서 겪는 실제 모습입니다.

```text
host$ docker exec m42-client nmap -Pn -sV -p 20022 m42-server
Starting Nmap 7.80 ( https://nmap.org ) at 2026-12-23 08:47 UTC
Nmap scan report for m42-server (172.18.0.2)
Host is up (0.000048s latency).
rDNS record for 172.18.0.2: m42-server.m42-net

PORT      STATE SERVICE VERSION
20022/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.18 (Ubuntu Linux; protocol 2.0)
MAC Address: A2:56:0C:4C:EC:9B (Unknown)
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

Service detection performed. Please report any incorrect results at https://nmap.org/submit/ .
Nmap done: 1 IP address (1 host up) scanned in 0.34 seconds
```

포트 번호를 바꿔도 검사하면 SSH라는 것이 드러납니다. 포트 변경은 자동 공격을 줄일 뿐 숨겨 주지 못합니다.

Docker가 도는 장비의 42022번도 컨테이너의 20022번으로 이어집니다.

```text
host$ timeout 3 bash -c 'head -1 < /dev/tcp/127.0.0.1/42022'
SSH-2.0-OpenSSH_8.9p1 Ubuntu-3ubuntu0.18
```

### 단계 23. 15034번 대기열 사례

클라이언트에서 15034번에 이어서 접속해 보니 두 번째 확인은 되고 세 번째는 시간 초과가 났습니다. (첫 번째는 단계 22)

```text
visitor@m42-client:~$ nc -zv -w 3 m42-server 15034
Connection to m42-server (172.18.0.2) 15034 port [tcp/*] succeeded!
visitor@m42-client:~$ nc -zv -w 3 m42-server 15034
nc: connect to m42-server (172.18.0.2) port 15034 (tcp) timed out: Operation now in progress
```

방화벽 문제처럼 보이지만 규칙은 그대로 있습니다. 접속 C에서 확인했습니다.

```text
labuser@m42-server:~$ sudo ufw status | grep 15034; ss -tln | grep -E "State|15034"
15034/tcp                  ALLOW       Anywhere                  
State  Recv-Q Send-Q Local Address:Port  Peer Address:PortProcess
LISTEN 2      1            0.0.0.0:15034      0.0.0.0:*          
```

`LISTEN` 줄에서 `Recv-Q`는 앱이 꺼내 가기를 기다리는 연결 수, `Send-Q`는 줄의 한도입니다. 한도 1에 2개가 밀려 있어, 커널이 새 연결 요청을 받아 주지 않습니다. 이 앱은 들어온 연결을 꺼내 가지 않으므로 바깥에서 접속해 보는 확인을 반복하면 줄이 가득 찹니다. 해소는 단계 25에 있습니다.

### 단계 24. 일반 계정으로 실행한 앱의 권한 한계

요구사항 6. 앱 프로세스가 어떤 권한으로 도는지, 같은 계정으로 무엇을 못 하는지 확인했습니다.

```text
labuser@m42-server:~$ APP=$(pgrep -u agent-admin -o -f agent-app-linux-x86); grep -E "^(Name|Uid|CapEff)" /proc/$APP/status
Name:	agent-app-linux
Uid:	1001	1001	1001	1001
CapEff:	0000000000000000
labuser@m42-server:~$ sudo grep -E "^(Name|Uid|CapEff)" /proc/self/status
Name:	grep
Uid:	0	0	0	0
CapEff:	00000000a80435fb
```

`CapEff`는 프로세스가 지금 쓸 수 있는 관리자 권한 조각(capability)의 목록입니다. 앱은 0으로 하나도 없고, sudo로 실행한 명령은 여러 개를 가집니다.

```text
labuser@m42-server:~$ sudo -u agent-admin cat /etc/shadow
cat: /etc/shadow: Permission denied
labuser@m42-server:~$ sudo -u agent-admin tee -a /etc/ssh/sshd_config < /dev/null
tee: /etc/ssh/sshd_config: Permission denied
labuser@m42-server:~$ sudo -u agent-admin bash -c 'kill -HUP "$(cat /run/sshd.pid)"'
bash: line 1: kill: (48) - Operation not permitted
```

암호 파일 읽기, SSH 설정 쓰기, sshd에 신호 보내기가 모두 거부됩니다. 앱이 공격받아도 이 계정으로 할 수 있는 일까지만 피해가 갑니다.

```text
labuser@m42-server:~$ sudo -u agent-dev ls -l /var/log/agent-app
total 4
-rw-rw-r-- 1 agent-admin agent-core 2480 Dec 23 08:47 agent_app.log
labuser@m42-server:~$ cat /proc/sys/net/ipv4/ip_unprivileged_port_start
0
```

- 앱이 만든 로그의 그룹이 `agent-core`입니다. 단계 13의 setgid 덕분에 `agent-dev`도 로그를 볼 수 있습니다.
- 마지막 `0`은 일반 계정이 열 수 있는 가장 작은 포트 번호입니다. Docker 컨테이너에서는 0이고 일반 서버의 기본값은 1024입니다. 15034는 어느 쪽에서도 일반 계정이 열 수 있습니다.

### 단계 25. 앱을 다시 켜 대기열 해소

앱을 끄면 밀려 있던 연결도 사라집니다. 끈 것을 확인하고 단계 21과 같은 명령으로 다시 켰습니다.

```text
labuser@m42-server:~$ sudo pkill -u agent-admin -f agent-app-linux-x86
labuser@m42-server:~$ ps -u agent-admin; ss -tlnH | grep 15034; echo "exit=$?"
    PID TTY          TIME CMD
[1]+  Terminated              sudo -u agent-admin env AGENT_HOME="$AGENT_HOME" AGENT_PORT="$AGENT_PORT" AGENT_UPLOAD_DIR="$AGENT_UPLOAD_DIR" AGENT_KEY_PATH="$AGENT_KEY_PATH" nohup "$AGENT_HOME/agent-app-linux-x86" > ~/agent-app-boot.log 2>&1
exit=1
labuser@m42-server:~$ sudo -u agent-admin env AGENT_HOME="$AGENT_HOME" AGENT_PORT="$AGENT_PORT" \
>   AGENT_UPLOAD_DIR="$AGENT_UPLOAD_DIR" AGENT_KEY_PATH="$AGENT_KEY_PATH" \
>   nohup "$AGENT_HOME/agent-app-linux-x86" > ~/agent-app-boot.log 2>&1 &
[1] 825
labuser@m42-server:~$ sed -n "13,14p" ~/agent-app-boot.log; ss -tln | grep -E "State|15034"
------------------------------------------------------------
All Boot Checks Passed!
State  Recv-Q Send-Q Local Address:Port  Peer Address:PortProcess
LISTEN 0      1            0.0.0.0:15034      0.0.0.0:*          
```

```text
visitor@m42-client:~$ nc -zv -w 3 m42-server 15034
Connection to m42-server (172.18.0.2) 15034 port [tcp/*] succeeded!
```

`Recv-Q`가 0으로 돌아왔고 바깥에서 다시 접속됩니다. 서버 안에서 `ss`로 리슨 상태를 보는 방법은 연결을 만들지 않으므로 줄을 채우지 않습니다.

## 5. 선택의 이유

### 5-1. 방화벽 도구로 UFW를 선택한 이유

UFW와 firewalld는 둘 다 커널의 패킷 필터를 쉽게 다루게 해 주는 도구입니다. 패킷은 네트워크로 오가는 데이터 조각이고, 패킷 필터는 그 조각을 규칙에 따라 통과시키거나 버립니다. UFW를 선택한 이유는 세 가지입니다.

1. 실습 서버가 컨테이너입니다. UFW는 명령을 실행할 때 규칙을 커널에 넣고 끝나므로, 계속 떠 있는 서비스가 필요 없습니다. firewalld는 상주 프로그램이 떠 있어야 하고 D-Bus(프로그램끼리 대화하는 통로)도 필요한데, 이 컨테이너에는 그런 서비스를 켜 줄 systemd가 없습니다. 과제 안내에도 컨테이너에서는 firewalld가 기본 설정으로 규칙을 적용하지 못한다고 적혀 있습니다.
2. 필요한 정책이 단순합니다. "기본 차단, 포트 두 개 허용"은 `ufw allow` 두 줄과 `ufw enable`로 끝납니다. firewalld의 장점은 네트워크마다 다른 정책을 주는 구역(zone)인데, 이 서버는 바깥과 이어진 네트워크가 하나라 쓸 일이 없습니다.
3. 상태 확인이 명령 하나입니다. `ufw status`만 허용하는 sudoers 규칙을 한 줄로 쓸 수 있습니다.

포기한 것도 있습니다. firewalld는 지금 적용할 규칙과 저장할 규칙을 나눠서 시험해 볼 수 있고, 네트워크가 여러 개인 서버에 알맞습니다. RHEL 계열 서버이거나 내부망과 외부망의 정책이 달라야 한다면 firewalld가 낫습니다.

### 5-2. 경로를 절대 경로로 적은 이유

절대 경로는 맨 위 `/`부터 적은 경로이고, 상대 경로는 지금 있는 디렉토리부터 적은 경로입니다.

1. 실행하는 위치가 달라도 같은 곳을 가리킵니다. 아래는 접속 C에서 `/`로 옮긴 뒤 확인한 것입니다. 상대 경로 `upload_files`는 찾지 못하고, 절대 경로가 든 변수는 그대로 통합니다. (가운데 줄은 경로는 맞지만 `labuser`에게 통과 권한이 없어 거부된 것이고, sudo로 보면 나옵니다.)

```text
labuser@m42-server:~$ cd /; ls -d upload_files; ls -d "$AGENT_UPLOAD_DIR"; sudo ls -d "$AGENT_UPLOAD_DIR"; cd ~
ls: cannot access 'upload_files': No such file or directory
ls: cannot access '/home/agent-admin/agent-app/upload_files': Permission denied
/home/agent-admin/agent-app/upload_files
```

2. 실행하는 계정이 달라도 같은 곳을 가리킵니다. `~`는 `labuser`에게는 `/home/labuser`이고 `agent-admin`에게는 `/home/agent-admin`입니다. 이 실습처럼 한 계정이 다른 계정의 자격으로 실행하면 `~`는 어긋나기 쉽습니다.
3. 앱이 절대 경로를 요구합니다. `AGENT_UPLOAD_DIR=upload_files`로 실행하면 `Upload Path Mismatch. Expected: /home/agent-admin/agent-app/upload_files`로 멈춥니다([단계 20](#단계-20-실행-점검이-멈추는-경우)).
4. 되돌리기 명령이 엉뚱한 곳을 건드리지 않습니다. `rm -r`에 상대 경로를 쓰면 지금 있는 위치에 따라 다른 디렉토리가 지워질 수 있습니다.

단점은 기준 디렉토리를 옮길 때 적어 둔 경로를 모두 고쳐야 한다는 것입니다. 그래서 경로는 `/etc/profile.d/agent-env.sh` 한 파일에만 적고, 그 뒤의 키 파일, 앱 실행, 점검 명령은 변수로 참조했습니다. 되돌리기 절차에는 경로를 그대로 적었습니다. 환경 변수가 없는 콘솔에서도 쓸 수 있어야 하기 때문입니다.

### 5-3. 키 값을 기록에서 제외한 이유

키 값은 이 문서와 명령어 기록에 없고, `"$AGENT_KEY_PATH/secret.key"`라는 경로로만 참조합니다.

1. 저장소에 올린 글은 되돌리기 어렵습니다. Git은 지운 내용도 이력에 남기고, 공개 저장소는 다른 사람이 이미 복사했을 수 있습니다. 한 번 올라간 키는 지우는 것으로 끝나지 않고 새로 발급해야 합니다.
2. 문서에 적으면 파일 권한이 소용없어집니다. 키 파일은 `640`으로 핵심 그룹만 읽는데, 같은 값이 문서에 있으면 문서를 볼 수 있는 모두가 읽습니다.
3. 명령줄에 적은 값은 흔적이 남습니다. 셸 기록 파일에 저장되고, 실행 중에는 `ps`로 다른 계정에게도 보일 수 있습니다. 그래서 단계 18에서는 보이지 않는 입력으로 받아 변수로 넘겼습니다.
4. 실습용 시험 값도 같은 방법으로 다룹니다. 운영 키를 다룰 때만 절차를 바꾸면 실수하기 쉽습니다.

최종 점검에서 명령어 기록과 앱의 로그에 키 값이 있는지 셌습니다. 찾을 값도 명령줄에 적지 않고 키 파일에서 읽게 했습니다(`-f`). 모두 0입니다.

```text
labuser@m42-server:~$ history -a; wc -l ~/.bash_history; sudo grep -cFf "$AGENT_KEY_PATH/secret.key" ~/.bash_history
211 /home/labuser/.bash_history
0
labuser@m42-server:~$ sudo grep -cFf "$AGENT_KEY_PATH/secret.key" /var/log/agent-app/agent_app.log ~/agent-app-boot.log
/var/log/agent-app/agent_app.log:0
/home/labuser/agent-app-boot.log:0
```

## 6. 문제 해결 사례

1~7은 실행 점검에서 멈춘 경우이고(단계 20, 21), 8~10은 작업 중에 나온 문제입니다. 실행 점검이 멈춘 단계는 다시 볼 곳을 알려 줍니다. 1단계는 실행 계정(요구사항 6), 2단계와 3단계는 환경 변수와 키 파일(요구사항 5), 4단계는 15034번 포트, 5단계는 로그 디렉토리 권한(요구사항 4)입니다.

| 번호 | 화면에 나온 줄 | 멈춘 곳 | 원인 | 조치 |
|---|---|---|---|---|
| 1 | `>>> Critical Env 'AGENT_HOME' is missing.` | 2단계 | `sudo -u`는 부른 사람의 환경 변수를 넘기지 않음 | `env 이름=값`으로 4종을 명시해 넘김 |
| 2 | `>>> Key Path Mismatch. Expected: /home/agent-admin/agent-app/api_keys` | 2단계 | 디렉토리를 기대하는 변수에 파일 경로를 줌 | `AGENT_KEY_PATH`에 디렉토리 경로만 적음 |
| 3 | `>>> Upload Path Mismatch. Expected: /home/agent-admin/agent-app/upload_files` | 2단계 | 상대 경로를 줌 | 절대 경로로 적음 |
| 4 | `>>> Port mismatch (Expected 15034, Got 15035)` | 2단계 | 정해진 포트와 다름 | `AGENT_PORT=15034` |
| 5 | `>>> Missing File: secret.key` | 3단계 | 키 파일이 없거나 이름이 다름 | 다음 줄에 나온 위치에 파일을 둠 |
| 6 | `>>> Permission Denied: User 'agent-admin' cannot write to /var/log/agent-app` | 5단계 | 디렉토리가 `root:root`, `755`라 실행 계정이 쓸 수 없음 | `chown agent-admin:agent-core`, `chmod 2770` |
| 7 | `>>> Port 15034 is already in use.` | 4단계 | 앱이 이미 떠 있음 | `ps -u agent-admin`으로 확인하고, 다시 켜려면 먼저 끔 |
| 8 | `ls: cannot access '/home/agent-admin/agent-app/upload_files': Permission denied` | 단계 13 | 홈 디렉토리가 `750`이라 지나가지 못함 | `setfacl -m g:agent-common:--x /home/agent-admin` |
| 9 | `changed by agent-test` | 단계 14 | 디렉토리의 접근 제어 목록이 새 파일에 이어지지 않음 | `setfacl -d`로 기본 접근 제어 목록 추가 |
| 10 | `nc: connect to m42-server (172.18.0.2) port 15034 (tcp) timed out: Operation now in progress` | 단계 23 | 앱이 꺼내 가지 않은 연결로 대기열이 가득 참 | 앱을 다시 켬. 점검은 `ss`로 함 |

1번에서 화면에 파이썬 오류(`Traceback`)까지 나온 것은 앱이 비어 있는 값으로 경로를 만들려고 했기 때문입니다. 제공된 앱은 고치지 않는 것이 조건이므로, 환경 변수를 제대로 넘기는 쪽으로 해결했습니다.

8번은 권한 문제를 찾는 순서를 보여 줍니다. 마지막 디렉토리의 권한이 맞아도 거부되면, `namei -l`로 위쪽 디렉토리부터 한 단계씩 봅니다.

## 7. 보너스: 되돌리기와 다시 적용

되돌리는 대상은 방화벽 허용 규칙 2개와 `agent-test`의 접근 제어 목록 항목 2개입니다. 명령은 [3장](#3-되돌리기-절차)의 [2]와 [4]에 적어 둔 것을 그대로 썼습니다. SSH 포트는 되돌리지 않았습니다.

### 비교표

| 설정 | 되돌리는 명령어 | 다시 적용하는 명령어 | 되돌린 시점의 확인 | 다시 적용한 시점의 확인 |
|---|---|---|---|---|
| 20022/tcp 허용 | `sudo ufw delete allow 20022/tcp` | `sudo ufw allow 20022/tcp` | `20022/tcp filtered unknown` | `20022/tcp open  unknown` |
| 15034/tcp 허용 | `sudo ufw delete allow 15034/tcp` | `sudo ufw allow 15034/tcp` | `15034/tcp filtered unknown` | `15034/tcp open  unknown` |
| `agent-test` 항목 (디렉토리) | `sudo setfacl -x u:agent-test /home/agent-admin/agent-app/upload_files` | `sudo setfacl -m u:agent-test:r-x /home/agent-admin/agent-app/upload_files` | `getfacl`에 항목 없음, 파일 만들기 `exit=0` | `user:agent-test:r-x`, 파일 만들기 `exit=1` |
| `agent-test` 기본 항목 (새 파일) | `sudo setfacl -d -x u:agent-test /home/agent-admin/agent-app/upload_files` | `sudo setfacl -d -m u:agent-test:r-x /home/agent-admin/agent-app/upload_files` | `getfacl`에 항목 없음 | `default:user:agent-test:r-x` |

적어 둔 절차에는 "번호가 큰 것부터" 되돌리라고 되어 있는데, 이번에는 [2] 방화벽을 먼저, [4] 접근 제어 목록을 나중에 되돌렸습니다. 두 설정은 서로 기대지 않아 결과가 같습니다. 계정까지 지우는 전체 되돌리기에서는 번호 순서를 지켜야 합니다.

### 단계 26. 되돌리기 전

되돌리기 전에는 `agent-test`의 쓰기가 거부되고, 두 포트가 바깥에서 열려 보입니다.

```text
labuser@m42-server:~$ sudo -u agent-test touch "$AGENT_UPLOAD_DIR/bonus.txt"; echo "exit=$?"
touch: cannot touch '/home/agent-admin/agent-app/upload_files/bonus.txt': Permission denied
exit=1
```

```text
host$ docker exec m42-client nmap -Pn -p 20022,15034 m42-server
Starting Nmap 7.80 ( https://nmap.org ) at 2026-12-23 08:48 UTC
Nmap scan report for m42-server (172.18.0.2)
Host is up (0.000042s latency).
rDNS record for 172.18.0.2: m42-server.m42-net

PORT      STATE SERVICE
15034/tcp open  unknown
20022/tcp open  unknown
MAC Address: A2:56:0C:4C:EC:9B (Unknown)

Nmap done: 1 IP address (1 host up) scanned in 0.14 seconds
```

### 단계 27. 되돌린 시점

접속 C에서 되돌리고 확인했습니다.

```text
labuser@m42-server:~$ sudo ufw delete allow 20022/tcp
Rule deleted
labuser@m42-server:~$ sudo ufw delete allow 15034/tcp
Rule deleted
labuser@m42-server:~$ sudo setfacl -x u:agent-test /home/agent-admin/agent-app/upload_files
labuser@m42-server:~$ sudo setfacl -d -x u:agent-test /home/agent-admin/agent-app/upload_files
labuser@m42-server:~$ sudo ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)
New profiles: skip
labuser@m42-server:~$ sudo getfacl "$AGENT_UPLOAD_DIR"
getfacl: Removing leading '/' from absolute path names
# file: home/agent-admin/agent-app/upload_files
# owner: agent-admin
# group: agent-common
# flags: -s-
user::rwx
group::rwx
mask::rwx
other::---
default:user::rwx
default:group::rwx
default:mask::rwx
default:other::---

labuser@m42-server:~$ sudo -u agent-test touch "$AGENT_UPLOAD_DIR/bonus.txt"; echo "exit=$?"
exit=0
```

허용 규칙 줄이 사라지고, `agent-test`가 파일을 만들 수 있게 되었습니다(`exit=0`). 바깥에서는 두 포트가 모두 막혔습니다.

```text
host$ docker exec m42-client nmap -Pn -p 20022,15034 m42-server
Starting Nmap 7.80 ( https://nmap.org ) at 2026-12-23 08:48 UTC
Nmap scan report for m42-server (172.18.0.2)
Host is up (0.000040s latency).
rDNS record for 172.18.0.2: m42-server.m42-net

PORT      STATE    SERVICE
15034/tcp filtered unknown
20022/tcp filtered unknown
MAC Address: A2:56:0C:4C:EC:9B (Unknown)

Nmap done: 1 IP address (1 host up) scanned in 1.34 seconds
```

```text
visitor@m42-client:~$ ssh -p 20022 -o BatchMode=yes -o ConnectTimeout=5 labuser@m42-server id; echo "exit=$?"
ssh: connect to host m42-server port 20022: Connection timed out
exit=255
```

새 SSH 접속은 시간 초과입니다. 이때 이미 열려 있던 접속 C와 콘솔은 그대로 쓸 수 있었습니다.

```text
labuser@m42-server:~$ echo "$SSH_CONNECTION"
172.18.0.3 42818 172.18.0.2 20022
```

```text
host$ docker exec -u labuser m42-server whoami
labuser
```

방화벽 규칙을 되돌릴 때 열린 접속을 닫지 않고 콘솔을 준비해 두는 이유가 여기에 있습니다. 접속 C까지 닫았다면 콘솔이 유일한 길입니다.

### 단계 28. 다시 적용한 시점

```text
labuser@m42-server:~$ sudo ufw allow 20022/tcp
Rule added
labuser@m42-server:~$ sudo ufw allow 15034/tcp
Rule added
labuser@m42-server:~$ sudo setfacl -m u:agent-test:r-x /home/agent-admin/agent-app/upload_files
labuser@m42-server:~$ sudo setfacl -d -m u:agent-test:r-x /home/agent-admin/agent-app/upload_files
labuser@m42-server:~$ sudo rm "$AGENT_UPLOAD_DIR/bonus.txt"
labuser@m42-server:~$ sudo ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
20022/tcp                  ALLOW IN    Anywhere                  
15034/tcp                  ALLOW IN    Anywhere                  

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

labuser@m42-server:~$ sudo -u agent-test touch "$AGENT_UPLOAD_DIR/bonus.txt"; echo "exit=$?"
touch: cannot touch '/home/agent-admin/agent-app/upload_files/bonus.txt': Permission denied
exit=1
```

```text
host$ docker exec m42-client nmap -Pn -p 20022,15034 m42-server
Starting Nmap 7.80 ( https://nmap.org ) at 2026-12-23 08:48 UTC
Nmap scan report for m42-server (172.18.0.2)
Host is up (0.000043s latency).
rDNS record for 172.18.0.2: m42-server.m42-net

PORT      STATE SERVICE
15034/tcp open  unknown
20022/tcp open  unknown
MAC Address: A2:56:0C:4C:EC:9B (Unknown)

Nmap done: 1 IP address (1 host up) scanned in 0.17 seconds
```

```text
visitor@m42-client:~$ ssh -p 20022 -o BatchMode=yes -o ConnectTimeout=5 labuser@m42-server id; echo "exit=$?"
uid=1000(labuser) gid=1000(labuser) groups=1000(labuser),27(sudo)
exit=0
```

두 포트가 다시 열리고, 새 SSH 접속이 되고, `agent-test`의 쓰기가 다시 거부됩니다. `bonus.txt`는 되돌린 동안 `agent-test`가 만든 파일이라 지웠습니다. 되돌린 동안 생긴 파일에는 `agent-test` 항목이 붙지 않으므로, 설정을 다시 적용한 뒤 그 사이의 파일도 정리해야 합니다.

## 8. 최종 점검과 체크리스트

보너스까지 끝난 상태에서 모든 항목을 다시 확인했습니다(단계 29, 08:48:16~08:48:21). 표의 결과는 아래 출력에서 판정의 근거가 된 줄입니다.

| 항목 | 확인 명령어 | 결과 |
|---|---|---|
| SSH 포트 20022 설정과 리슨 | `sudo sshd -T \| grep -E "^port\|^permitrootlogin"`<br>`ss -tlnH \| grep 20022` | 통과. `port 20022`<br>`LISTEN 0      128       0.0.0.0:20022 0.0.0.0:*` |
| root 원격 로그인 차단 | `sudo sshd -T \| grep -E "^port\|^permitrootlogin"`<br>`ssh -p 20022 -o BatchMode=yes root@m42-server id` | 통과. `permitrootlogin no`<br>`root@m42-server: Permission denied (publickey,password).`<br>등록된 키가 있을 때도 거부된 기록은 [단계 8](#단계-8-새-접속으로-점검) |
| 방화벽 활성, 기본 차단 | `sudo ufw status verbose` | 통과. `Status: active`<br>`Default: deny (incoming), allow (outgoing), deny (routed)` |
| 허용 포트는 20022/tcp, 15034/tcp 둘뿐 | `sudo ufw show added \| grep -c '^ufw allow'`<br>`nmap -Pn -T4 --min-rate 4000 -p- m42-server` | 통과. `2`<br>`Not shown: 65533 filtered ports` ([단계 22](#단계-22-바깥에서-본-포트)) |
| 계정 3개와 그룹 2개의 소속 | `id agent-admin; id agent-dev; id agent-test`<br>`getent group agent-common agent-core` | 통과. `agent-common:x:1004:agent-admin,agent-dev,agent-test`<br>`agent-core:x:1005:agent-admin,agent-dev` |
| agent-admin이 핵심 그룹에 속함 | `id agent-admin` | 통과. `groups=1001(agent-admin),1004(agent-common),1005(agent-core)` |
| agent-admin은 암호 없이 `ufw status`만 가능 | `sudo visudo -cf /etc/sudoers.d/agent-admin`<br>`sudo -u agent-admin sudo -n ufw status`<br>`sudo -u agent-admin sudo -n ufw disable` | 통과. `/etc/sudoers.d/agent-admin: parsed OK`<br>`Status: active`<br>`sudo: a password is required` ([단계 12](#단계-12-sudoers-규칙)) |
| 공용 자료 디렉토리 접근 허용 | `echo "final check" \| sudo -u agent-dev tee -a "$AGENT_UPLOAD_DIR/notice.txt"`<br>`sudo -u agent-test cat "$AGENT_UPLOAD_DIR/notice.txt"` | 통과. agent-dev가 쓴 `final check`를 agent-test가 읽음 |
| 핵심 그룹이 아닌 계정의 키 디렉토리 접근 거부 | `sudo -u agent-test ls "$AGENT_KEY_PATH"`<br>`sudo -u agent-test cat "$AGENT_KEY_PATH/secret.key"` | 통과. `ls: cannot open directory '/home/agent-admin/agent-app/api_keys': Permission denied`<br>`cat: /home/agent-admin/agent-app/api_keys/secret.key: Permission denied` |
| 핵심 그룹이 아닌 계정의 로그 디렉토리 접근 거부 | `sudo -u agent-test ls /var/log/agent-app` | 통과. `ls: cannot open directory '/var/log/agent-app': Permission denied` |
| `upload_files` 접근 제어 목록 설정 | `sudo getfacl "$AGENT_UPLOAD_DIR"` | 통과. `user:agent-test:r-x`<br>`default:user:agent-test:r-x` |
| agent-test만 읽기로 제한됨 | `sudo -u agent-test touch "$AGENT_UPLOAD_DIR/x"` | 통과. `touch: cannot touch '/home/agent-admin/agent-app/upload_files/x': Permission denied` |
| 키 파일과 로그 디렉토리가 핵심 그룹으로 제한됨 | `sudo stat -c '%A %a %U:%G %n' "$AGENT_KEY_PATH" "$AGENT_KEY_PATH/secret.key" /var/log/agent-app` | 통과. `-rw-r----- 640 agent-admin:agent-core /home/agent-admin/agent-app/api_keys/secret.key`<br>`drwxrws--- 2770 agent-admin:agent-core /var/log/agent-app` |
| 환경 변수 4종이 새 셸에서 읽힘 | `env \| grep AGENT_` | 통과. `AGENT_HOME=/home/agent-admin/agent-app` 등 4줄 |
| 실행 점검 5단계 통과 | `head -15 ~/agent-app-boot.log`<br>`grep -A1 "All Boot" ~/agent-app-boot.log` | 통과. 다섯 줄 모두 `[OK]` ([단계 21](#단계-21-실행-점검-5단계-통과))<br>`All Boot Checks Passed!`<br>`Agent READY` |
| 15034 리슨 | `ss -tlnH \| grep 15034` | 통과. `LISTEN 1      1         0.0.0.0:15034 0.0.0.0:*` |
| 앱 프로세스 둘 | `ps -u agent-admin -o comm= \| grep -c agent-app` | 통과. `2` |
| 키 값이 기록에 없음 | `sudo grep -cFf "$AGENT_KEY_PATH/secret.key" ~/.bash_history` | 통과. 211줄에서 `0` |
| 되돌리기 절차를 변경 전에 적음 | `ls -l --time-style=full-iso rollback.md`<br>`sha256sum ~/rollback.md` | 통과. `2026-12-23 08:44:06`, 변경 전과 같은 지문 `0a21e8c1480c85b239fa653c19761ce72b3b5fb3bec2f93d91f8d42fc71d9f81` ([3장](#3-되돌리기-절차)) |

### 단계 29. 최종 점검 출력

접속 보안과 방화벽:

```text
labuser@m42-server:~$ grep -nE "^(Port|PermitRootLogin)" /etc/ssh/sshd_config
14:Port 20022
33:PermitRootLogin no
labuser@m42-server:~$ sudo sshd -T | grep -E "^port|^permitrootlogin"
port 20022
permitrootlogin no
labuser@m42-server:~$ ss -tlnH | grep 20022
LISTEN 0      128       0.0.0.0:20022 0.0.0.0:*
labuser@m42-server:~$ sudo ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), deny (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
20022/tcp                  ALLOW IN    Anywhere                  
15034/tcp                  ALLOW IN    Anywhere                  

labuser@m42-server:~$ sudo ufw show added | grep -c '^ufw allow'
2
```

```text
visitor@m42-client:~$ ssh -p 20022 -o BatchMode=yes root@m42-server id; echo "exit=$?"
root@m42-server: Permission denied (publickey,password).
exit=255
```

계정, 그룹, sudoers:

```text
labuser@m42-server:~$ id agent-admin; id agent-dev; id agent-test
uid=1001(agent-admin) gid=1001(agent-admin) groups=1001(agent-admin),1004(agent-common),1005(agent-core)
uid=1002(agent-dev) gid=1002(agent-dev) groups=1002(agent-dev),1004(agent-common),1005(agent-core)
uid=1003(agent-test) gid=1003(agent-test) groups=1003(agent-test),1004(agent-common)
labuser@m42-server:~$ getent group agent-common agent-core
agent-common:x:1004:agent-admin,agent-dev,agent-test
agent-core:x:1005:agent-admin,agent-dev
labuser@m42-server:~$ sudo visudo -cf /etc/sudoers.d/agent-admin; sudo -u agent-admin sudo -n ufw status | head -1
/etc/sudoers.d/agent-admin: parsed OK
Status: active
```

접근 허용과 거부:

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

접근 제어 목록과 권한:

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

네 계정이 세 디렉토리에 대해 가진 실제 권한을 `test -r`, `-w`, `-x`로 하나씩 확인했습니다.

```text
labuser@m42-server:~$ for u in agent-admin agent-dev agent-test labuser; do
>   for d in "$AGENT_UPLOAD_DIR" "$AGENT_KEY_PATH" /var/log/agent-app; do
>     p=; for t in r w x; do sudo -u $u test -$t "$d" && p=$p$t || p=$p-; done
>     printf '%-12s %s %s\n' $u $p "$d"
>   done
> done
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

환경 변수와 앱:

```text
labuser@m42-server:~$ env | grep AGENT_
AGENT_UPLOAD_DIR=/home/agent-admin/agent-app/upload_files
AGENT_PORT=15034
AGENT_KEY_PATH=/home/agent-admin/agent-app/api_keys
AGENT_HOME=/home/agent-admin/agent-app
labuser@m42-server:~$ grep -A1 "All Boot" ~/agent-app-boot.log; ss -tlnH | grep 15034
All Boot Checks Passed!
Agent READY
LISTEN 1      1         0.0.0.0:15034 0.0.0.0:*
labuser@m42-server:~$ ps -u agent-admin -o comm= | grep -c agent-app
2
```

`LISTEN` 바로 뒤의 1은 단계 25에서 확인하려고 맺은 연결 하나가 대기열에 남아 있는 것입니다.

되돌리기 절차의 지문과 키 값 검사는 [3장](#3-되돌리기-절차)과 [5-3](#5-3-키-값을-기록에서-제외한-이유)에 있습니다.

## 9. 추가 확인

### 단계 30. 컨테이너 재시작 뒤 상태

컨테이너를 재시작하고 콘솔에서 확인했습니다.

```text
host$ docker restart m42-server
m42-server
```

```text
labuser@m42-server:~$ sudo ufw status; ss -tlnH | grep -v 127.0.0.11; grep ENABLED /etc/ufw/ufw.conf
[sudo] password for labuser: 
Status: inactive
ENABLED=yes
```

방화벽이 꺼져 있고 sshd도 없습니다. 설정 파일에는 `ENABLED=yes`가 남아 있습니다. 파일에 적힌 설정은 남지만, 커널에 들어간 규칙과 실행 중이던 프로그램은 사라집니다. 일반 서버라면 부팅할 때 systemd가 둘을 다시 켭니다. 이 컨테이너에는 systemd가 없으므로 명령으로 켭니다. 방화벽을 먼저 켜고 sshd를 나중에 켜야 방화벽 없이 열려 있는 시간이 생기지 않습니다.

```text
labuser@m42-server:~$ sudo ufw enable
Firewall is active and enabled on system startup
labuser@m42-server:~$ sudo /usr/sbin/sshd -E /var/log/sshd.log
labuser@m42-server:~$ sudo ufw status; ss -tlnH | grep -v 127.0.0.11
Status: active

To                         Action      From
--                         ------      ----
20022/tcp                  ALLOW       Anywhere                  
15034/tcp                  ALLOW       Anywhere                  

LISTEN 0      128       0.0.0.0:20022 0.0.0.0:*
```

```text
visitor@m42-client:~$ ssh -p 20022 -o BatchMode=yes labuser@m42-server whoami
labuser
```

허용 규칙은 다시 넣지 않았는데도 두 줄 그대로이고, 바꾼 포트로 접속됩니다.

### 단계 31. 접속 차단 연습

허용 규칙 없이 방화벽을 켜면 어떻게 되는지, 버려도 되는 컨테이너를 따로 만들어 확인했습니다. 이 컨테이너의 sshd는 기본 포트 22번입니다.

```text
host$ docker run -d --name m42-drill --hostname m42-drill --cap-add NET_ADMIN labbase:22.04 sleep infinity
9f7f477f2bd2a71b4fd376cc0c1e65f3f5194e9b87ac6b69239db5c54d9bc843
```

바깥에서 접속했습니다.

```text
visitor@m42-drillpc:~$ ssh labuser@m42-drill
The authenticity of host 'm42-drill (172.17.0.28)' can't be established.
ED25519 key fingerprint is SHA256:F83W1H1uQ8k8D93b3wB3vswCBgCc3Gqx/yImsTdy6oI.
```

서버 지문이 단계 2의 실습 서버와 같습니다. 두 컨테이너를 같은 이미지로 만들어 SSH 서버 키까지 같기 때문입니다. 실제로 운영하는 서버라면 저마다 새 키를 만들어야 합니다. 이어서 접속한 셸이 응답하는 것을 확인했습니다.

```text
labuser@m42-drill:~$ echo "before: this session answers"
before: this session answers
```

콘솔에서 허용 규칙 없이 방화벽을 켰습니다.

```text
labuser@m42-drill:~$ sudo ufw enable; sudo ufw status
Firewall is active and enabled on system startup
Status: active
```

그 순간부터 열려 있던 접속이 멈췄습니다. 명령을 입력했지만 7초 동안 화면에 아무 글자도 나오지 않고 프롬프트만 남아 있었습니다. 접속한 쪽에서 보면 연결은 살아 있는데(`ESTAB`) 보낸 68바이트가 확인을 받지 못하고 `Send-Q`에 쌓여 있습니다. 새 접속은 시간 초과입니다.

```text
visitor@m42-drillpc:~$ ss -tn | cat
State Recv-Q Send-Q Local Address:Port  Peer Address:PortProcess
ESTAB 0      68       172.17.0.29:57524  172.17.0.28:22         
visitor@m42-drillpc:~$ ssh -o BatchMode=yes -o ConnectTimeout=5 labuser@m42-drill id; echo "exit=$?"
ssh: connect to host m42-drill port 22: Connection timed out
exit=255
```

네트워크를 거치지 않는 콘솔에서 방화벽을 껐습니다. 되돌리기 절차의 [0]에 적은 방법입니다.

```text
labuser@m42-drill:~$ sudo ufw disable
Firewall stopped and disabled on system startup
```

멈춰 있던 접속이 되살아나고, 막혀 있는 동안 입력한 명령이 뒤늦게 실행되었습니다.

```text
echo "typed while blocked"
typed while blocked
```

### 단계 32. 열린 접속이 살아남는 조건

허용하지 않은 22번으로 맺은 접속이 단계 10에서는 살아남고 단계 31에서는 멈췄습니다. 까닭을 확인하려고 네트워크 종류만 다른 컨테이너 2대에서 같은 일을 반복했습니다. `m42-bridge`는 단계 31과 같은 Docker 기본 네트워크, `m42-usernet`은 실습 서버와 같은 `m42-net` 네트워크입니다.

```text
host$ docker run -d --name m42-bridge --hostname m42-bridge --cap-add NET_ADMIN labbase:22.04 sleep infinity
6714b397ece9ec59b66b7c31a95444cf1e00b29ee4f7892d2338d23323a3d048
host$ docker run -d --name m42-usernet --hostname m42-usernet --network m42-net --cap-add NET_ADMIN labbase:22.04 sleep infinity
9ae6b0c0e9fff22bad11931de45bed8e561100307ea9488678c0c12e1d01bed9
```

두 서버에 SSH 접속을 하나씩 열어 두고, 방화벽을 켜기 전에 커널이 기억하는 연결 수를 봤습니다.

```text
labuser@m42-bridge:~$ cat /proc/sys/net/netfilter/nf_conntrack_count
0
labuser@m42-usernet:~$ cat /proc/sys/net/netfilter/nf_conntrack_count
1
labuser@m42-usernet:~$ sudo grep -n "ESTABLISHED" /etc/ufw/before.rules
25:-A ufw-before-input -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
26:-A ufw-before-output -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
27:-A ufw-before-forward -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
```

UFW 기본 규칙 파일의 25번째 줄은 이미 맺은 연결(`ESTABLISHED`)을 통과시킵니다. 다만 커널이 그 연결을 기억하고 있어야 이미 맺은 연결로 판정합니다. `m42-net`의 컨테이너에는 Docker가 이름 풀이용 주소 변환 규칙을 넣어 두어, 방화벽을 켜기 전부터 연결을 기억합니다.

두 서버 모두 허용 규칙 없이 방화벽을 켰습니다.

```text
labuser@m42-bridge:~$ sudo ufw enable; sudo ufw status
Firewall is active and enabled on system startup
Status: active
labuser@m42-usernet:~$ sudo ufw enable; sudo ufw status
Firewall is active and enabled on system startup
Status: active
```

기억에 있던 연결(1)은 바로 응답했습니다.

```text
labuser@m42-usernet:~$ echo "usernet session answers"
usernet session answers
```

기억에 없던 연결(0)은 6초 동안 응답이 없다가 방화벽을 끈 뒤에야 응답했습니다.

```text
labuser@m42-bridge:~$ sudo ufw disable
Firewall stopped and disabled on system startup
```

```text
echo "bridge session answers"
bridge session answers
```

열려 있던 접속이 살아남을지는 서버의 상태에 달려 있습니다. 그래서 살아남기를 기대하지 않고, 지금 쓰는 포트를 먼저 허용한 다음 방화벽을 켭니다.

### 단계 33. 설계를 바꿨을 때

단계 32의 `m42-usernet`에 단계 11~18과 같은 계정, 그룹, 권한, 키 파일을 만들되 기준 디렉토리만 `/srv/agent-app`으로 바꿔 네 가지를 확인했습니다.

(1) `firewalld`의 설치 상태. 단계 3에서 버전 칸이 비어 있던 이유이므로, 이것만 실습 서버 `m42-server`에서 확인했습니다. `ufw`는 설치되어 있고 `firewalld`는 `not-installed`입니다.

```text
host$ docker start m42-server
m42-server
host$ docker exec -u labuser m42-server dpkg-query -W -f='${Package}: ${Status}\n' ufw firewalld
firewalld: unknown ok not-installed
ufw: install ok installed
```

(2) sudoers 규칙에 적은 인자와 조금이라도 다르면 거부되는지. `ufw status` 뒤에 `verbose`만 붙여도 거부됩니다.

```text
labuser@m42-usernet:~$ sudo -u agent-admin sudo -n ufw status verbose; echo "exit=$?"
sudo: a password is required
exit=1
```

(3) 기준 디렉토리를 홈 바깥으로 옮기면 어떻게 되는지. `/srv`는 누구나 지나갈 수 있어서 단계 13처럼 홈의 통과 권한을 열 필요가 없습니다. 실행 파일은 그대로 두고 환경 변수만 바꿔 5단계를 통과했습니다. (`exit=124`는 확인을 마치려고 `timeout`이 5초 뒤에 끝냈다는 뜻입니다.)

```text
labuser@m42-usernet:~$ sudo -u agent-dev ls -ld /srv /srv/agent-app /srv/agent-app/upload_files
drwxr-xr-x 1 root        root         4096 Dec 23 10:09 /srv
drwxr-x--- 4 agent-admin agent-common 4096 Dec 23 10:09 /srv/agent-app
drwxrws--- 2 agent-admin agent-common 4096 Dec 23 10:09 /srv/agent-app/upload_files
labuser@m42-usernet:~$ H=/srv/agent-app
labuser@m42-usernet:~$ sudo -u agent-admin env AGENT_HOME=$H AGENT_PORT=15034 AGENT_UPLOAD_DIR=$H/upload_files AGENT_KEY_PATH=$H/api_keys \
>   timeout 5 $H/agent-app-linux-x86 > ~/srv-boot.log 2>&1; echo "exit=$?"
exit=124
labuser@m42-usernet:~$ head -14 ~/srv-boot.log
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
```

(4) 키 파일을 고칠 수 없는 `agent-dev`가 지울 수는 있는지. 파일 내용은 파일의 권한(`640`)이, 지우기는 디렉토리의 쓰기 권한(`2770`)이 정합니다. 그래서 고치기는 거부되는데 지우기는 됩니다.

```text
labuser@m42-usernet:~$ sudo -u agent-dev bash -c 'echo x >> /srv/agent-app/api_keys/secret.key'; echo "exit=$?"
bash: line 1: /srv/agent-app/api_keys/secret.key: Permission denied
exit=1
labuser@m42-usernet:~$ sudo -u agent-dev rm -f /srv/agent-app/api_keys/secret.key; echo "exit=$?"; sudo ls -A /srv/agent-app/api_keys | wc -l
exit=0
0
```

디렉토리에 sticky bit(`+t`, 파일의 소유자와 디렉토리의 소유자만 지울 수 있게 하는 표시)를 붙이면 막을 수 있습니다. 요구사항은 핵심 그룹이 `api_keys`를 읽고 쓰는 것이므로 실습 서버에는 적용하지 않았습니다.

```text
labuser@m42-usernet:~$ sudo install -o agent-admin -g agent-core -m 640 /dev/null /srv/agent-app/api_keys/secret.key; sudo chmod +t /srv/agent-app/api_keys
labuser@m42-usernet:~$ sudo -u agent-dev rm -f /srv/agent-app/api_keys/secret.key; echo "exit=$?"; sudo ls -A /srv/agent-app/api_keys | wc -l
rm: cannot remove '/srv/agent-app/api_keys/secret.key': Operation not permitted
exit=1
1
```

### 단계 34. 로그인 방식과 재시작 뒤에 남는 설정

`m42-server`와 `m42-client`를 다시 켜고 방화벽과 sshd를 켠 뒤 확인했습니다(11:19). `labuser`의 암호는 이 확인용으로 새로 정했습니다.

```text
visitor@m42-client:~$ ssh -p 20022 -o PubkeyAuthentication=no labuser@m42-server id; echo "exit=$?"
labuser@m42-server's password: 
uid=1000(labuser) gid=1000(labuser) groups=1000(labuser),27(sudo)
exit=0
visitor@m42-client:~$ ssh -p 20022 -o BatchMode=yes labuser@m42-server id; echo "exit=$?"
uid=1000(labuser) gid=1000(labuser) groups=1000(labuser),27(sudo)
exit=0
labuser@m42-server:~$ sudo grep "Accepted" /var/log/sshd.log | tail -n 2
Accepted password for labuser from 172.18.0.3 port 47350 ssh2
Accepted publickey for labuser from 172.18.0.3 port 47352 ssh2: ED25519 SHA256:4lxPiApU0PogE5G5gQ9NkuT73STsiZEYCa6ynLxejts
```

`PubkeyAuthentication=no`는 키를 쓰지 않는 옵션이라 암호를 물었고, `BatchMode=yes`는 암호를 묻지 않으므로 키로 들어간 것입니다. 서버 로그의 `Accepted password`와 `Accepted publickey`가 둘을 구분합니다. 다음은 접근 제어 목록이 남아 있는 것과, UFW의 기본 규칙 파일이 ping(ICMP)을 허용하는 것입니다.

```text
labuser@m42-server:~$ sudo getfacl -p /home/agent-admin/agent-app/upload_files | grep agent-test; id agent-admin
user:agent-test:r-x
default:user:agent-test:r-x
uid=1001(agent-admin) gid=1001(agent-admin) groups=1001(agent-admin),1004(agent-common),1005(agent-core)
labuser@m42-server:~$ sudo grep -n "ufw-before-input.*echo-request" /etc/ufw/before.rules
37:-A ufw-before-input -p icmp --icmp-type echo-request -j ACCEPT
```

### 단계 35. 빠뜨리거나 잘못 적었을 때

버려도 되는 컨테이너 `m42rv-1`(호스트 이름 `m42-spare`, `labbase:22.04`, `--cap-add NET_ADMIN`)에 계정, 그룹, sshd(20022번, `PermitRootLogin no`)를 준비하고 콘솔에서 확인한 뒤 지웠습니다(11:18~11:19).

**root에게 암호가 있고 그 암호가 맞아도 원격 로그인은 거부됩니다.** 로컬의 `su`는 됩니다. root 접속 명령 전체는 `ssh -p 20022 -o PubkeyAuthentication=no -o StrictHostKeyChecking=accept-new -o NumberOfPasswordPrompts=1 root@127.0.0.1 id; echo "exit=$?"`이고, 맞는 암호를 넣었습니다.

```text
labuser@m42-spare:~$ sudo -v
[sudo] password for labuser: 
labuser@m42-spare:~$ sudo passwd -S root; sudo sshd -T | grep ^permitrootlogin
root P 12/23/2026 0 99999 7 -1
permitrootlogin no
labuser@m42-spare:~$ <ion=no -o StrictHostKeyChecking=accept-new -o NumberOfPasswordPrompts=1 root@127.0.0.1 id; echo "exit=$?"
Warning: Permanently added '[127.0.0.1]:20022' (ED25519) to the list of known hosts.
root@127.0.0.1's password: 
root@127.0.0.1: Permission denied (publickey,password).
exit=255
labuser@m42-spare:~$ sudo grep -E "ROOT LOGIN|password for root" /var/log/sshd.log
Failed password for root from 127.0.0.1 port 38512 ssh2
labuser@m42-spare:~$ su -c id
Password: 
uid=0(root) gid=0(root) groups=0(root)
```

**`sshd -t`가 통과해도 sshd가 죽을 수 있습니다.** 포트 번호를 잘못 적은 파일은 문법이 맞아 통과합니다. 다른 프로그램이 쓰는 20023번을 적고 다시 읽게 하자 sshd가 종료되었습니다. `sshd -T`는 `port 20023`이라고 답하고 20023번에서 기다리는 줄도 있지만, 그것은 sshd가 아닙니다(`grep -c sshd`가 `0`).

```text
labuser@m42-spare:~$ sed 's/^Port 20022$/Port 20021/' /etc/ssh/sshd_config > /tmp/wrong.conf; sudo sshd -t -f /tmp/wrong.conf; echo "exit=$?"
exit=0
labuser@m42-spare:~$ python3 -m http.server 20023 > /dev/null 2>&1 &
[1] 122
labuser@m42-spare:~$ sudo cp -p /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
labuser@m42-spare:~$ sudo sed -i 's/^Port 20022$/Port 20023/' /etc/ssh/sshd_config; sudo sshd -t; echo "exit=$?"
exit=0
labuser@m42-spare:~$ sudo kill -HUP "$(cat /run/sshd.pid)"; sleep 2; ss -tlnpH | grep -c sshd; sudo tail -n 3 /var/log/sshd.log
0
Received SIGHUP; restarting.
Bind to port 20023 on 0.0.0.0 failed: Address already in use.
Cannot bind any address.
labuser@m42-spare:~$ sudo sshd -T | grep ^port; ss -tlnH | grep -v 127.0.0.11
port 20023
LISTEN 0      5      0.0.0.0:20023 0.0.0.0:*
```

**되살리기.** sshd가 없으면 PID 파일도 없어 `kill -HUP`을 쓸 수 없고, 백업을 되돌린 뒤 새로 켭니다. 뒤쪽은 `sshd -t`를 건너뛰고 `Prot 20022`를 적용한 경우로, 역시 sshd가 종료됩니다. 잘려 보이는 두 명령의 전체는 `echo 'Prot 20022' | sudo tee -a /etc/ssh/sshd_config > /dev/null; sudo kill -HUP "$(cat /run/sshd.pid)"; sleep 2; ss -tlnH | grep -c 20022`와 `sudo cp -p /etc/ssh/sshd_config.bak /etc/ssh/sshd_config; sudo sshd -t && sudo /usr/sbin/sshd -E /var/log/sshd.log; sleep 1; ss -tlnH | grep 20022`입니다.

```text
labuser@m42-spare:~$ sudo cp -p /etc/ssh/sshd_config.bak /etc/ssh/sshd_config
labuser@m42-spare:~$ sudo kill -HUP "$(cat /run/sshd.pid)"; echo "exit=$?"
cat: /run/sshd.pid: No such file or directory
kill: failed to parse argument: '': No such file or directory
exit=1
labuser@m42-spare:~$ sudo /usr/sbin/sshd -E /var/log/sshd.log; sleep 1; ss -tlnH | grep 20022
LISTEN 0      128    0.0.0.0:20022 0.0.0.0:*
labuser@m42-spare:~$ <etc/ssh/sshd_config > /dev/null; sudo kill -HUP "$(cat /run/sshd.pid)"; sleep 2; ss -tlnH | grep -c 20022
0
labuser@m42-spare:~$ sudo tail -n 2 /var/log/sshd.log
/etc/ssh/sshd_config: line 123: Bad configuration option: Prot
/etc/ssh/sshd_config: terminating, 1 bad configuration options
labuser@m42-spare:~$ <ssh/sshd_config; sudo sshd -t && sudo /usr/sbin/sshd -E /var/log/sshd.log; sleep 1; ss -tlnH | grep 20022
LISTEN 0      128    0.0.0.0:20022 0.0.0.0:*
labuser@m42-spare:~$ kill %1
```

**setgid를 빼면** 새 파일의 그룹이 만든 계정의 것이 되어, 핵심 그룹의 다른 계정이 쓰지 못합니다.

```text
labuser@m42-spare:~$ sudo install -d -o agent-admin -g agent-core -m 770 /tmp/no-sgid; sudo install -d -o agent-admin -g agent-core -m 2770 /tmp/sgid
[1]+  Terminated              python3 -m http.server 20023 > /dev/null 2>&1
labuser@m42-spare:~$ sudo -u agent-admin touch /tmp/no-sgid/a.log /tmp/sgid/b.log; sudo ls -l /tmp/no-sgid/a.log /tmp/sgid/b.log
-rw-rw-r-- 1 agent-admin agent-admin 0 Dec 23 11:19 /tmp/no-sgid/a.log
-rw-rw-r-- 1 agent-admin agent-core  0 Dec 23 11:19 /tmp/sgid/b.log
labuser@m42-spare:~$ for f in /tmp/no-sgid/a.log /tmp/sgid/b.log; do sudo -u agent-dev bash -c "echo x >> $f"; echo "exit=$?"; done
bash: line 1: /tmp/no-sgid/a.log: Permission denied
exit=1
exit=0
```

**읽기 전용 그룹을 따로 둘 때**는 `upload_files`의 항목만으로는 부족하고, 위쪽 두 디렉토리의 통과 권한(`--x`)도 필요합니다. `$H`는 `/home/agent-admin/agent-app`, `$U`는 그 아래 `upload_files`입니다.

```text
labuser@m42-spare:~$ sudo setfacl -m g:agent-common:--x /home/agent-admin; sudo setfacl -m u:agent-test:r-x $U; sudo setfacl -d -m u:agent-test:r-x $U
labuser@m42-spare:~$ sudo groupadd agent-readonly; sudo useradd -m -s /bin/bash -G agent-readonly agent-test2
labuser@m42-spare:~$ sudo setfacl -m g:agent-readonly:r-x $U; sudo setfacl -d -m g:agent-readonly:r-x $U; echo memo | sudo -u agent-dev tee $U/memo.txt
memo
labuser@m42-spare:~$ sudo -u agent-test2 cat $U/memo.txt; echo "exit=$?"
cat: /home/agent-admin/agent-app/upload_files/memo.txt: Permission denied
exit=1
labuser@m42-spare:~$ sudo setfacl -m g:agent-readonly:--x /home/agent-admin $H
labuser@m42-spare:~$ sudo -u agent-test2 cat $U/memo.txt; echo "exit=$?"; sudo -u agent-test2 touch $U/x; echo "exit=$?"
memo
exit=0
touch: cannot touch '/home/agent-admin/agent-app/upload_files/x': Permission denied
exit=1
```

**문법이 틀린 sudoers 파일을 검사 없이 넣으면** 그 규칙은 적용되지 않고 sudo를 쓸 때마다 오류가 나옵니다. 이 버전에서는 다른 규칙이 계속 동작해 `labuser`의 sudo는 남았지만, 버전에 따라 sudo 전체가 멈출 수 있어 `visudo -cf`를 먼저 실행합니다.

```text
labuser@m42-spare:~$ echo 'agent-admin ALL=(root) NOPASSWD /usr/sbin/ufw status' | sudo tee /etc/sudoers.d/agent-admin > /dev/null
labuser@m42-spare:~$ sudo -k; sudo id; echo "exit=$?"
/etc/sudoers.d/agent-admin:1:53: syntax error
agent-admin ALL=(root) NOPASSWD /usr/sbin/ufw status
                                                    ^
/etc/sudoers.d/agent-admin:1:53: syntax error
agent-admin ALL=(root) NOPASSWD /usr/sbin/ufw status
                                                    ^
[sudo] password for labuser: 
uid=0(root) gid=0(root) groups=0(root)
exit=0
labuser@m42-spare:~$ sudo -u agent-admin sudo -n ufw status; echo "exit=$?"
/etc/sudoers.d/agent-admin:1:53: syntax error
agent-admin ALL=(root) NOPASSWD /usr/sbin/ufw status
                                                    ^
/etc/sudoers.d/agent-admin:1:53: syntax error
agent-admin ALL=(root) NOPASSWD /usr/sbin/ufw status
                                                    ^
sudo: a password is required
exit=1
```
