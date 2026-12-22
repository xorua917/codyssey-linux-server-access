![코디세이 Linux 실습 4-2 · 실습 서버 문단속](docs/cover.svg)

# 4-2 · 서버 문단속

**누가 접속하고, 어디에 쓸 수 있을까?** SSH 접속부터 공용 파일과 키의 권한, 앱 기동까지 확인했다. 일반 계정으로 새 연결에 성공했고 `agent-admin`으로 실행한 앱은 **부팅 검사 5개를 모두 통과**했다.

<!-- codyssey:toc:start -->
[접속 정책](#접속-정책) · [역할별 권한](#역할별-권한) · [실행 방법](#실행-방법) · [검증](#검증) · [보너스 실험](#보너스-실험)
<!-- codyssey:toc:end -->

## 접속 정책

| 검사 | 실제 결과 |
| --- | --- |
| [sshd](evidence/setup.txt#L53-L71) | `Port 20022` · `PermitRootLogin no` · IPv4와 IPv6 리슨 확인 |
| [로그인](evidence/ssh.txt) | `labops` 로그인 성공 · 같은 실습 인증 수단으로 root 접속 거부, 종료 255 |
| [UFW](evidence/setup.txt#L21-L52) | 활성 상태, 기본 인바운드 거부. 두 주소 체계에서 TCP 20022와 15034만 허용 |

SSH 리슨 포트를 변경하면 기본 22번 포트로 들어오는 시도가 새 서비스에 닿지 않는다. 새 포트에서는 인증이 필요하고 root 직접 접속도 막았다. 상태 조회만 역할 계정에 위임할 수 있어 UFW를 사용했다. [설정·정책·조회 권한의 근거](docs/worklog.md)

## 역할별 권한

세 계정 모두 `agent-common`에 속한다. 관리·개발 업무를 맡은 두 계정만 `agent-core`에도 속한다. [계정별 id 출력](evidence/setup.txt#L82-L86)

| 계정 | 공용 업로드 | 키와 로그 |
| --- | --- | --- |
| `agent-admin` | 소유자 | 키 확인과 앱 로그 쓰기 성공 |
| `agent-dev` | 자료 생성 | 키 읽기와 로그 생성 성공 |
| `agent-test` | 읽기만 허용 | 두 경로 모두 접근 거부 |

**같은 그룹인데 어떻게 쓰기를 막았나?** 공용 폴더에 테스터 전용 ACL `r-x`와 기본 ACL을 설정했다. 개발자가 새로 만든 파일에는 마스크가 적용돼 테스터의 실제 권한은 `r--`였다. 기존 파일 덧쓰기와 새 파일 생성은 모두 실패했다.

키와 로그는 `2770 agent-admin:agent-core`, 키 파일은 `0640`이다. 저장소에는 경로·권한과 확인 결과만 남겼다. [공용 폴더 시험](evidence/verification.txt#L2-L31) · [키·로그 및 환경변수](evidence/verification.txt#L33-L56)

## 실행 방법

1. 격리된 실습 VM에서 **직렬 콘솔과 기존 SSH 연결을 유지**하고 [복구 절차](docs/rollback.md)를 먼저 확인한다.
2. [수행 내역](docs/worklog.md)대로 새 포트 허용 → 방화벽 활성화 → SSH 문법 검사·재로딩 → 새 일반 계정 접속을 확인한다. 이후 역할 그룹, 디렉터리와 ACL, 로그인 환경을 준비한다.
3. 제공된 x86 실행 파일이 설치된 VM에서 아래 명령을 실행한다. 실행 파일과 키는 저장소에서 제외했다.

```bash
sudo -iu agent-admin
id
"$AGENT_HOME/agent-app-linux-x86"
```

다른 세션에서 `ss -lnt 'sport = :15034'`로 실제 리슨을 확인한다. 설치 과정에서는 labops로 공용 폴더 아래의 ACL을 읽다가 거부됐다. 개발자 계정으로 다시 조회해 상속 결과를 확인했다. [문제 지점과 해결 과정](docs/worklog.md#권한-검증-중-발견한-점)

## 검증

> **부팅에 실패하면 먼저 [1/5] 실행 계정을 의심한다.** `id -un`이 `agent-admin`인지 확인한다. 앞 단계가 이미 OK라면 처음 OK가 빠진 단계부터 살핀다.

| 단계 | 확인할 값 |
| --- | --- |
| 1 · 실행 계정 | `agent-admin` · UID 1003 |
| 2 · 환경변수 | 홈·업로드·키·로그의 절대 경로 네 개와 `AGENT_PORT=15034` |
| 3 · 필수 파일 | 필요한 파일의 존재와 실행 계정의 읽기 권한 |
| 4 · 포트 | 시작 전 15034 중복 점유 여부 |
| 5 · 로그 | `/var/log/agent-app`의 탐색·쓰기 권한 |

[부팅 로그](evidence/verification.txt#L66-L95)에서 `Agent READY`를 확인했다. 런처 PID 1006과 워커 PID 1008이 모두 `agent-admin` 소유였고 `0.0.0.0:15034`가 열렸다.

[단계별 진단 명령](docs/worklog.md#부팅-실패-시-우선순위) · [초기 설정 원문](evidence/setup.txt) · [최종 검증 원문](evidence/verification.txt)

## 보너스 실험

**정책을 되돌려도 같은 결과가 나올까?** 게스트 콘솔을 확보한 상태에서 두 정책을 각각 되돌린 뒤 다시 적용했다.

| 대상 | 제거 직후 | 다시 적용한 뒤 |
| --- | --- | --- |
| [방화벽](evidence/verification.txt#L97-L121) | UFW 활성, 허용 목록 비어 있음 | 두 포트의 IPv4·IPv6 허용 복구 |
| [테스터 ACL](evidence/verification.txt#L123-L159) | 공용 폴더에 파일 생성 성공 | `touch`가 다시 거부됨 |

[복구 순서와 명령 비교표](docs/rollback.md)에서 접속을 잃었을 때의 SSH 복구 절차도 확인할 수 있다.

<details>
<summary>보너스 검증 기록 펼치기</summary>

<!-- codyssey:bonus:start -->
| 보너스 과제 | 구현과 실행 | 검증과 상태 |
| --- | --- | --- |
| `G-001` 정책 복구 | 규칙 및 ACL 복원 전후 비교 · ufw status · getfacl · touch · [rollback.md](docs/rollback.md) | VERIFIED · 게스트 SSH·UFW·역할별 ACL·실행파일 5단계와 리슨 · R-010 VERIFIED · `E-8b52481ddf514c21973ae4255158703b` |
<!-- codyssey:bonus:end -->

</details>

---

[4-1 권한](https://github.com/xorua917/codyssey-linux-permissions)　·　**4-2 접속**　·　[4-3 관제](https://github.com/xorua917/codyssey-linux-monitor)　·　[4-4 장애](https://github.com/xorua917/codyssey-linux-incidents)
