# Git·GitHub 기초 및 버전 관리 — 요약

> 수업자료: `261221_Git·GitHub 기초 및 버전 관리.pdf` (72쪽)

---

## 1. 버전 관리와 Git·GitHub 이해

### 왜 버전 관리가 필요할까?
- `보고서_최종_진짜최종(1).docx` 같은 파일이 쌓이면 **무엇이 최신인지, 언제·무엇이·왜 바뀌었는지** 알 수 없다.
- 코드는 하루에도 수십 번 고치므로 "어제는 됐는데 오늘은 안 되는" 일이 반드시 생긴다.
- **버전 관리(Version Control)**: 파일이 바뀌어 온 과정을 시점별로 기록하고, 언제든 그 시점으로 돌아갈 수 있게 하는 것.
  - 비유: 중요한 순간마다 찍어 두는 **사진**. 폴더엔 파일 하나만 남고 지난 버전은 기록(사진첩)에 보관된다.

| 할 수 있는 일 | 버전 관리가 있으면 |
|---|---|
| ⏪ 되돌리기 | 잘 되던 시점으로 바로 복구 |
| 🔍 비교하기 | 어떤 줄이 바뀌었는지 한눈에 |
| 🙋 이력 확인 | 누가·언제·왜 고쳤는지 남음 |
| 🔀 함께 작업 | 나눠서 작업하고 나중에 합침 |
| 🧪 안전한 실험 | 원본은 두고 새 시도 가능 |
| ☁️ 백업 | 인터넷에 올려 두면 새 컴퓨터에서 이어서 작업 |

### Git과 GitHub
| | **Git** 📷 | **GitHub** ☁️ |
|---|---|---|
| 정체 | 프로그램 (카메라) | 웹사이트/서비스 (클라우드 앨범) |
| 위치 | 내 컴퓨터에 설치 | 인터넷 (github.com) |
| 인터넷 | 필요 없음 | 필요 |
| 하는 일 | 변경을 기록하고 되돌림 | 기록을 백업·공유·협업, 포트폴리오 |

- Git: 2005년 리누스 토르발스(리눅스 개발자)가 제작. **빠르고, 모두가 전체 기록을 가지며, 무료**.
- GitHub: 2008년 시작, 2018년 마이크로소프트 인수, 1억 명 이상 사용.
- GitHub를 쓰려면 먼저 Git을 알아야 한다 → **Git → GitHub 순서로 학습**.

### AI 개발자에게 필요한 이유
- AI는 실험의 연속 → "제일 잘 됐던 그때"로 돌아갈 수 있음
- AI 기술·코드는 대부분 GitHub에 공개됨
- 팀 협업에 필수, AI가 잘못 고친 코드도 한 번에 되돌릴 수 있음
- **GitHub 주소가 곧 이력서** (채용에서 자주 요구)
- 오늘 만드는 저장소가 과정 끝의 포트폴리오 첫 페이지가 된다.

---

## 2. 개발 환경 준비

### Git 설치
- 설치 확인: `git --version`
- **Windows**: git-scm.com에서 설치. 주요 권장 설정
  - Default editor → VS Code
  - Initial branch name → `main`
  - Credential helper → Git Credential Manager
- **macOS**: Homebrew 설치 후 `brew install git`

### GitHub 가입
- **Username은 내 GitHub 주소(github.com/사용자이름)가 되어 이력서에 들어가므로 신중히**.
- **2단계 인증(2FA)** 설정: Settings → Password and authentication → Enable two-factor authentication (코드를 올리는 사용자에게 의무).

### VS Code & Markdown
- **VS Code**: 파일 편집·터미널·Git·Markdown 미리보기를 한 화면에서.
- **Markdown(.md)**: `#` 제목, `-` 목록, `**` 굵게. GitHub의 `README.md`도 Markdown.
- 터미널 열기: `Ctrl + `` ` ``
- Windows는 기본 터미널을 **Git Bash**로 바꾸면 macOS와 같은 명령어 사용 가능
  (`Ctrl+Shift+P` → Select Default Profile → Git Bash)

### 터미널 기본 명령어
| 명령 | 뜻 |
|---|---|
| `pwd` | 현재 위치 확인 |
| `ls` / `ls -a` | 폴더 내용 보기 / 숨김 파일까지 |
| `cd 폴더` / `cd ..` / `cd ~` | 이동 / 상위 폴더 / 홈 폴더 |
| `mkdir 폴더` | 폴더 만들기 |
| `clear` | 화면 정리 |
| `Ctrl + C` | 멈춘 명령 중단 |
| `q` | `:`나 `(END)`에서 빠져나오기 |
| `code .` | 현재 폴더를 VS Code로 열기 |
| `↑` | 이전 명령 다시 쓰기 |

> ⚠️ 폴더 이름에 **한글·띄어쓰기 금지**. 영문 소문자와 `-` 사용.

**실습**: `~/sesac/git-practice` 폴더 만들기

### Git 초기 설정 (컴퓨터마다 한 번)
```bash
git config --global user.name "이름"
git config --global user.email "GitHub 가입 이메일"
git config --global init.defaultBranch main
git config --global pull.rebase false   # pull 시 merge 방식
git config --global --list              # 설정 확인
```
> ⚠️ `user.email`이 GitHub 가입 이메일과 다르면 커밋이 내 것으로 인정되지 않아 **잔디가 안 채워진다**.

---

## 3. 내 컴퓨터에서 Git 사용하기

### 저장소(Repository) 만들기
- **저장소** = Git이 변경 이력을 기록하는 폴더.
- `git init` → 숨김 폴더 `.git` 생성 (모든 기록이 보관되는 앨범). `.git`이 있으면 저장소, 없으면 그냥 폴더.

### Git의 3개 영역
```
작업 폴더(Working Directory) --git add--> 스테이징 영역(Staging Area) --git commit--> 저장소(Repository)
   과제를 쓰는 책상                     제출할 과제를 골라 둔 곳                  제출 이력 보관
```

| 파일 상태 | 의미 | VS Code 표시 |
|---|---|---|
| Untracked | 아직 추적하지 않는 새 파일 | U |
| Modified | 마지막 커밋 이후 변경됨 | M |
| Staged | 다음 커밋에 포함하도록 선택됨 | 스테이징된 변경 사항 |
| Unmodified | 마지막 커밋과 같음 | 표시 없음 |
| Deleted | 추적하던 파일이 삭제됨 | D |

### 첫 커밋 만들기 흐름
1. `git status` — 현재 상태 확인
2. 파일 생성 → **Untracked**
3. `git add 파일` / `git add .` → **Staged**
4. `git commit -m "메시지"` → **Unmodified**
5. 다시 수정하면 → **Modified** → 다시 add → commit

- **커밋** = 그 순간 저장소 전체의 **스냅샷**. 파일 내용, 작성자, 시간, 메시지, 이전 커밋, **해시(고유번호, 40자리 중 앞 7자리 주로 사용)** 포함.
- 성공 확인: `nothing to commit, working tree clean`

### 이력 살펴보기
- `git log` / `git log --oneline` (한 줄 요약, 더 많이 씀)
- `git diff` — 마지막 커밋 이후 바뀐 내용 (`+` 초록 줄 = 추가)
- `git diff 커밋A 커밋B` — 두 커밋 비교 (해시 앞 4~7자리면 충분)
- VS Code 확장 **Git Graph**(mhutchie) — 커밋 기록을 그래프로 보기

**실습**: `about-me.md`로 커밋 5개 쌓고 비교하기

### 좋은 커밋 습관
- ❌ 하루치 한 번에 커밋 / ❌ 글자 하나마다 커밋
- ✅ **"한 문장으로 설명할 수 있는 변경" 하나마다 커밋**
- 메시지 형식: `유형: 변경 내용`

| 유형 | 의미 |
|---|---|
| `feat` | 새 기능 |
| `fix` | 오류 수정 |
| `docs` | 문서 작성·수정 |
| `style` | 동작과 무관한 서식 변경 |
| `refactor` | 기능 변경 없는 구조 개선 |
| `test` | 테스트 코드 |
| `chore` | 설정·빌드 등 기타 |

- 좋은 메시지 규칙: ① 무엇을 했는지 구체적으로 ② 짧게 한 줄(50자 이내) ③ 6개월 뒤의 나·처음 보는 팀원도 이해할 수 있게

---

## 4. 되돌리기와 .gitignore

### 되돌리기 명령어
| 하고 싶은 일 | 명령어 |
|---|---|
| 파일 수정 취소 | `git restore 파일` / `git restore .` |
| `git add` 취소 | `git restore --staged 파일` / `git restore --staged .` |
| 마지막 커밋 메시지 수정 | `git commit --amend -m "새 메시지"` |
| 마지막 커밋 취소, 변경 사항 유지(스테이징 유지) | `git reset --soft HEAD~1` |
| 마지막 커밋 취소, 스테이징도 취소 | `git reset HEAD~1` |
| 마지막 커밋과 변경 사항까지 삭제 | `git reset --hard HEAD~1` |
| 특정 커밋 취소(취소 커밋 생성) | `git revert 커밋번호` |

### Git에 올리면 안 되는 파일
- 🔒 비밀값: 비밀번호, API 키, `.env`
- 🏥 민감 데이터: 환자 데이터, 기업 제공 데이터 (법적·윤리적 문제)
- 📦 대용량 파일: 데이터셋, 학습된 모델 (모든 버전이 보관되어 저장소가 계속 커지고, diff로 비교도 불가)
- 🗑️ 자동 생성 파일: `.DS_Store`, `Thumbs.db`
- Public 저장소는 전 세계 누구나 보고, **파일을 지워도 과거 커밋에 남는다**.

> 🎯 **원칙**: 코드·문서는 GitHub에, 데이터·모델은 `data/`, `models/`에 두고 `.gitignore`로 제외. README에 데이터 받는 방법을 안내.

### .gitignore 작성법
저장소 맨 위에 `.gitignore` 파일을 만들고 한 줄에 하나씩:
```
private-memo.txt   # 정확히 그 파일
*.csv              # 확장자가 .csv인 모든 파일
data/              # data 폴더 전체
*.env
```
- `.gitignore`는 **아직 추적하지 않는 파일에만** 효과가 있다.
- 이미 커밋한 파일은 `git rm --cached 파일` 후 커밋해서 추적에서 제외(내 컴퓨터 파일은 유지).
- 그래도 과거 커밋엔 남으므로 **저장소를 만들자마자 `.gitignore`부터** 만드는 습관!

---

## 5. GitHub 원격 저장소와 포트폴리오

### 로컬 vs 원격
| | 로컬 저장소 💻 | 원격 저장소 ☁️ |
|---|---|---|
| 비유 | 휴대폰 갤러리 | 클라우드 앨범 |
| 위치 | 내 컴퓨터 | GitHub |
| 작업 | 편집, add, commit | 보관, 공유, 협업 |

- `push`(올리기) / `pull`·`clone`(내려받기)
- 주고받는 단위는 **파일이 아니라 커밋** → 커밋 안 한 변경은 올라가지 않는다.

### push — 내 저장소를 GitHub에 올리기
1. GitHub `+` → New repository (이름 `git-practice`, Public, README/.gitignore/license **체크 안 함**)
   - Public: 누구나 볼 수 있음(포트폴리오) / Private: 나와 초대한 사람만
2. 연결 및 업로드
```bash
git remote add origin https://github.com/사용자/git-practice.git
git remote -v            # 연결된 원격 주소 확인
git push origin main     # main 브랜치의 커밋을 origin에 올리기
```
- `origin` = 원격 저장소 주소의 관례적 별명, `main` = 기본 브랜치(커밋이 쌓이는 작업 줄기)
- 첫 push 시 **브라우저 로그인 → Authorize**. 비밀번호 입력창이 뜨면 **PAT(Personal Access Token)** 발급
  (Settings → Developer Settings → Tokens (classic) → `repo` 체크 → 다시 볼 수 없으니 안전하게 보관)
- GitHub에서 `.gitignore`로 무시한 파일은 보이지 않는 것을 확인.

### clone — GitHub 저장소 가져오기
- `git clone 주소`: 기록(`.git`)과 `origin` 연결까지 통째로 복사 → `git init`·`remote add` 없이 바로 push 가능.
- 포트폴리오 만들기: 템플릿에서 **Use this template** → `portfolio` (Public) 생성 → `cd ~/sesac` → `git clone 주소` → `cd portfolio`
- ⚠️ clone은 반드시 `~/sesac`에서! (다른 저장소 안에서 하면 저장소 안에 저장소가 생김)
- `README.md`의 Growth Log Before 작성 → add → commit → `git push origin main`
  (Markdown 미리보기: `Ctrl/⌘ + Shift + V`)

### pull — GitHub와 내 컴퓨터 맞추기
- GitHub 웹에서 ✏️(Edit this file)로 직접 수정·커밋 가능
```bash
git fetch origin main   # 최신 커밋 정보만 가져옴 (파일엔 반영 X)
git pull origin main    # 가져오면서 파일에도 반영
```
> ⚠️ GitHub에 내가 받지 않은 커밋이 있으면 push가 **거절**된다.
> 습관: **작업 시작 전 pull → 작업 → push 전에 pull → push**
> (충돌 해결은 심화 과정에서 학습)

---

## 6. 마무리

### 오늘 배운 명령어 총정리
| 하고 싶은 일 | 명령어 |
|---|---|
| 설정 (컴퓨터마다 한 번) | `git config --global user.name/user.email` |
| 폴더를 저장소로 | `git init` |
| GitHub 저장소 내려받기 | `git clone 주소` |
| 상태 보기 | `git status` |
| 바뀐 내용 보기 | `git diff` |
| 커밋할 파일 고르기 | `git add 파일` / `git add .` |
| 기록 남기기 | `git commit -m "메시지"` |
| 기록 보기 | `git log --oneline` |
| 수정 되돌리기 (커밋 전) | `git restore 파일` / `git restore .` |
| add 취소 | `git restore --staged 파일` / `.` |
| 방금 커밋 고치기 (push 전) | `git commit --amend -m "메시지"` |
| 커밋 취소 | `git reset --soft / (기본) / --hard HEAD~1` |
| 예전 커밋 취소 | `git revert 커밋번호` |
| GitHub 주소 등록 | `git remote add origin 주소` |
| GitHub에 올리기 | `git push origin main` |
| GitHub에서 받기 | `git pull` |

### 매일 루틴
**수업 → 학습 내용 정리 → 파일 수정 → add → commit → push**

많이 쓸 필요 없이, 새로 알게 된 것·실습한 것·어려웠던 것을 매일 조금씩 기록하면 수료할 때 그 자체가 성장 과정을 보여 주는 포트폴리오가 된다.
