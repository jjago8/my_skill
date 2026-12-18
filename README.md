# project-init

새 프로젝트를 시작할 때마다 AI에게 같은 지시를 길게 반복하던 일을, 스킬 하나로 줄인 것입니다.

## 불편했던 점

새 프로젝트 폴더를 만들 때마다 이렇게 길게 시켰습니다.

> 이 폴더에서 프로젝트를 진행할 거야. 이 폴더를 git으로 초기화하고, github repo를 새로 만들어서 연결해. repo 이름은 ○○○, 공개로 만들어. 임시로 README.md와 .gitignore 만들어서 첫 커밋하고 push해줘.

- 매번 같은 문장을 다시 쓰거나 붙여넣어야 했습니다.
- 공개 여부, 첫 커밋 내용 같은 조건을 빼먹으면 결과가 달라졌습니다.
- 상위 폴더가 이미 git 저장소인 곳에서 시작하면 커밋이 상위 저장소에 섞였습니다.

## 해결

이제는 한마디면 됩니다.

> 이 폴더에서 프로젝트를 진행할 거야. 레포 이름은 `Aiffel_Agent4th_MQ1`이야.

스킬이 아래를 순서대로 처리합니다.

1. `gh` 로그인, 상위 저장소 여부, 같은 이름 레포 존재 여부를 먼저 점검합니다.
2. `git init -b main`
3. 임시 `README.md`와 `.gitignore`를 만듭니다. 이미 있는 파일은 덮어쓰지 않습니다.
4. 두 파일만 첫 커밋합니다. 다른 파일은 섞이지 않습니다.
5. `gh repo create <이름> --public --source . --remote origin --push`로 공개 레포를 만들고 push합니다.
6. 레포 URL, 공개 여부, 커밋 해시를 보고합니다.

## 발동 문구 예

- "이 폴더에서 프로젝트를 진행할 거야, 레포 이름은 OOO이야"
- "이 폴더 깃 초기화하고 레포 만들어서 연결해줘"

`description`에 위 상황이 적혀 있어서, 다른 대화에서도 한마디로 발동됩니다.

## 안전장치

- 이미 git 저장소인 폴더, 이미 있는 레포 이름이면 덮어쓰지 않고 멈춥니다.
- 상위 폴더가 저장소이면 알리고 묻습니다.
- 첫 커밋에는 `README.md`와 `.gitignore`만 넣습니다. `git add -A`를 쓰지 않습니다.
- `.env`, `node_modules/` 같은 파일은 `.gitignore`가 막습니다.
- 로그인, 토큰 입력은 사용자가 직접 합니다.

## 설치

`.claude/skills/project-init/SKILL.md`를 프로젝트의 `.claude/skills/` 아래에 두거나, 모든 프로젝트에서 쓰려면 `~/.claude/skills/project-init/`에 복사합니다. 준비물은 [GitHub CLI(`gh`)](https://cli.github.com/)와 `gh auth login`입니다.

## 구조

```
.claude/skills/project-init/SKILL.md   # 스킬 본체 (이름, 설명, 절차)
README.md                              # 이 문서
```
