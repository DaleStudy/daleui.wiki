## 프로젝트 설정

이 프로젝트에 관심을 가져주셔서 감사합니다. 기여는 언제나 환영입니다! 🎉

본 프로젝트는 GitHub의 **풀 리퀘스트(PR)** 기반으로 기여를 관리하고 있습니다.  
먼저 [프로젝트를 포크하고 PR을 보내는 방법](https://docs.github.com/ko/get-started/exploring-projects-on-github/contributing-to-a-project)을 참고해 주세요.


## 로컬 실행 환경 설정

1. **[Bun 설치하기](https://bun.sh/docs/installation)**
2. [프로젝트를 포크하고 PR을 보내는 방법](https://docs.github.com/ko/get-started/exploring-projects-on-github/contributing-to-a-project)을 참고해서 리포지토리를 자신의 계정에 포크하고, 클론합니다.
    1. 이 때 [클론한 리포지토리를 업스트림 리포지토리와 동기화하는 설정](https://docs.github.com/ko/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo#configuring-git-to-sync-your-fork-with-the-upstream-repository)을 함께 적용하면 기여에 용이합니다.
3. 터미널에서 아래 명령어를 실행합니다:

```sh
cd path/to/daleui
#  의존성 설치
bun install

# Storybook 실행 (디자인 시스템 기여 시)
bun run sb # or bun run storybook

# 마케팅 웹사이트 실행 (마케팅 웹사이트 기여 시)
bun run dev
```

## 기술 스택

- [Figma](https://www.figma.com/): 디자인, 회고
- [React](https://react.dev/): UI renderer
- [Panda](https://panda-css.com/): Styling engine
- [Ark UI](https://ark-ui.com/): Headless UI components
- [Storybook](https://storybook.js.org/): 컴포넌트 시연, 문서화
- [Chromatic](https://storybook.js.org/): UI Preview/Tests/Reviews
- [Vite](https://vite.dev/): Bundler
- [Vitest](http://vitest.dev/): Test Runner, Test Matcher
- [TestingLibrary](https://testing-library.com/): UI Testing
- [HappyDom](https://github.com/capricorn86/happy-dom): Testing DOM
- [ESLint](https://eslint.org/): Linter
- [Prettier](https://prettier.io/): Formatter
- [GitHub Actions](https://github.com/features/actions): CI/CD
- [Bun](https://bun.sh/): JS Runtime

## 이슈 관리

- 무료 프로젝트 관리 기능인 깃허브 프로젝트를 통해 이슈(Jira 티켓과 같은 개념)를 관리해 주세요.
- 이슈를 생성할 때 유형(Type)을 반드시 선택해주시고, 프로젝트에 추가 후 우선순위(Priority)와 예상 소요 시간(Est)도 함께 넣어주세요.
- 이슈를 생성할 때 스프린트(Sprint)와 상태(Status)는 비워두어 일단 백로그(Backlog)에 두도록 해 주세요.
- 이슈는 팀 회의 때 Grooming, Triage, Planning 과정을 거친 후에 스프린트에 추가해 주세요.
- 긴급 이슈가 있거나 스프린트에 To Do 이슈가 소진되었을 때는 디스코드에서 소통 후에 현재 스프린트에 추가해주세요.
- 자율적인 협업과 자발적인 기여를 위해 특별한 사유가 없다면 이슈를 생성할 때 담당자를 설정하지 마세요.
- 이슈 상태는 스프린트에 추가되었을 때 부터 To Do로 설정해주세요.
- 작업을 시작하시면 이슈의 상태를 반드시 In Progress로 옮겨주세요. (많이 까먹는 부분이니 꼭 지켜 주세요.)
- 이슈가 연결된 Pull Request가 병합되면 이슈는 자동으로 Done 상태로 전환됩니다.
- 동시에 2개 이상 이슈를 할당하지 않도록 주의해주세요. WIP가 2보다 커지면 팀의 리뷰 부담이 커지니 참고해 주세요.
- 서브 이슈는 Spike 티켓에서 파생된 Action 티켓에 한해 사용해 주세요.
- 서브 이슈가 완료되지 않아도, 상위 Spike 티켓(Parent Issue)은 완료 처리해 주세요.
- 이슈가 스프린트 1회 이상 이관될 경우 `spillover` label을 추가해주세요.
- 이슈가 스프린트 2회 이상 이관될 경우 공론화하고 blocker 여부를 확인하여 해결 방향을 정리해주세요.

### 컴포넌트/토큰 제안

#### 1. 제안 이슈 생성

* **Issues 탭 → New issue → "컴포넌트 / 토큰 제안" 템플릿**을 선택해 작성합니다.
* 한 이슈에는 **가능한 하나의 결정만** 담아주세요. (예: 새 컴포넌트 + 새 브랜드 자산 + 전역 토큰을 한꺼번에 X) 합의·머지 단위가 다르면 메인테이너가 이슈 분리를 요청할 수 있습니다.
* 제안 배경, 사용 사례, 디자인/API 관점에서 함께 검토하면 좋을 내용을 적어주시면 논의에 도움이 됩니다.

#### 2. 디자인 / API 검토

* 메인테이너·디자이너가 방향을 확인한 뒤 **진행 신호**를 드립니다. 진행 신호는 **이슈 코멘트** 또는 **진행 라벨**을 통해 안내하며, 디자인·브랜드 요소는 **UI Review·사인오프**가 선행됩니다.
* 진행 여부는 팀 내 검토를 통해 결정합니다. 미리 작성한 코드는 환영하지만, 진행 신호를 받기 전에는 **Draft PR**로 두고 합의 후 정식 리뷰로 전환해 주세요.
* 응답이 늦더라도 반려가 아니라 **검토 대기**인 경우가 많습니다. 궁금하면 이슈에 편하게 코멘트로 물어봐 주세요.

#### 3. 구현 PR 생성

외부 기여자는 기본적으로 **Fork 기반**으로 작업하며, 구현 PR을 생성할 때는 기존 Contributing Wiki의 [PR 관리](#pr-관리)와 [품질 검사](#품질-검사) 섹션을 함께 참고해 주세요.

1. 저장소를 Fork한 뒤 `main` 브랜치에서 기능 브랜치를 생성합니다.
2. 소스 코드와 테스트 코드를 작성하고, PR 전 로컬 검증을 진행합니다. 토큰이나 키프레임을 변경한 경우 `panda codegen`으로 `styled-system/`을 재생성해 주세요.
3. 원본 저장소로 PR을 생성하고, 본문에서 **연결 이슈를 지정**합니다. (예: Closes #이슈번호)
4. 디자인 변경이 포함되는 경우 PR에 **ui 라벨**을 추가해 주세요. Fork PR의 Chromatic 검증은 필요한 경우 메인테이너가 별도로 진행합니다.
5. PR의 범위는 가능한 작게 유지해 주세요. 합의나 병합 단위가 다른 변경은 별도 PR 또는 후속 이슈로 분리해 논의할 수 있습니다.

#### 4. 팀 검토 → 5. 병합 또는 후속 이슈

리뷰 후 병합하거나, 범위를 넘는 부분은 후속 이슈로 분리해 이어갑니다.


### 주간 회의록 이슈 자동 생성

주간 Sprint 회의록 이슈는 GitHub Actions를 통해 자동으로 생성됩니다.

이 자동화는 현재 프로젝트의 Sprint 일정 기준으로 동작합니다. 평소에는 별도 Repository Variables 설정 없이 동작합니다.
비정규 스프린트나 쉬어가는 주 등으로 특정 주의 회의록 이슈 생성을 건너뛰어야 할 때만, 자동 실행 시간 전에 Repository Variables에 아래 값을 설정해 주세요.

| Variable | 설명 | 값 |
|---|---|---|
| `SKIP_NEXT_RUN` | 다음 자동 회의록 이슈 생성을 건너뜁니다. | `true` |

건너뛰기 설정이 더 이상 필요하지 않은 경우, `SKIP_NEXT_RUN` 값을 비워두면 다음 자동 실행부터 다시 회의록 이슈가 생성됩니다.
수동으로 회의록 이슈를 생성해야 하는 경우에는 GitHub Actions 탭에서 `Create Weekly Meeting Issue` 워크플로를 선택한 뒤, `Run workflow`를 실행하면 됩니다.

## PR 관리

1. [프로젝트 보드](https://github.com/orgs/DaleStudy/projects/9)에서 `To Do` 상태의 티켓을 선택하고 본인에게 할당해 주세요.
2. **프로젝트 설정**

- 먼저 [프로젝트 설정 가이드](https://github.com/DaleStudy/daleui/wiki/Contributing#%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%84%A4%EC%A0%95)를 완료해 주세요.

3. **브랜치 생성**

- `main` 브랜치에서 새로운 **feature 브랜치**를 생성해 주세요.
- 브랜치 이름에는 `-`, `_` 외의 **특수문자를 사용하지 마세요**.  
  [참고 이슈](https://github.com/DaleStudy/daleui/issues/78#issuecomment-2753078560)

4. **기능 구현 및 커밋**

- 브랜치 내에서 소스 코드를 수정하고 커밋해 주세요.
- 변경이 모두 완료되면 포크받은 리포지토리 브랜치를 푸시해 주세요.

5. **테스트 작성**

- 기여한 코드가 정상적으로 동작하는지 확인하는 테스트 코드를 작성해 주세요.

6. **PR 생성**

- [Pull Requests 페이지](https://github.com/DaleStudy/daleui/pulls)에서 새로운 PR을 생성해 주세요.
- PR 제목과 설명은 가급적 한국어로 작성해주세요. 이슈 제목과 일치하도록 작성해 주세요.
- PR이 등록된 이슈와 연관된다면, PR 생성 후 오른쪽 사이드바 `Development` 항목에서 해당 이슈를 선택해 연결해주세요.

  <img src="https://github.com/user-attachments/assets/9c5a398f-531c-4a66-8720-e43f0c5b968f" alt="PR 이슈 연결 예시" width="400">

7. **PR 리뷰 및 병합**

- 최소 한 명 이상의 관리자에게 PR 검토와 코멘트를 받아 주세요.
- 변경 요청이 있을 경우, 수정을 반영한 후 다시 푸시하고 리뷰를 요청해 주세요.
- 디자인 변경이 있을 경우 PR에 **ui 라벨**을 추가해 주세요.
- **ui 라벨**이 추가된 PR은 Chromatic의 UI Review와 UI Tests를 진행합니다. Fork PR의 Chromatic 검증은 메인테이너가 진행합니다.

Chromatic의 UI Review와 UI Tests는 PR 하단의 Merge 영역에서 확인할 수 있습니다.

<img width="850" height="650" alt="image" src="https://github.com/user-attachments/assets/418d8c76-f515-4b46-8723-57a654fdfa34" />

> UI Review: 디자인 변경 내역을 담당 디자이너가 확인하는 작업
> UI Tests: 코드 변경으로 발생한 UI 차이가 의도된 변경인지 Chromatic 스냅샷을 비교하며 확인하는 작업

Chromatic은 TurboSnap으로 변경된 스토리만 촬영합니다. Panda CSS가 생성하는
공통 스타일은 스토리의 모듈 의존성만으로 영향을 추적할 수 없으므로,
`chromatic.config.json`의 `externals`에 지정한 토큰·스타일·설정 파일이 바뀌면
전체 스토리를 다시 촬영합니다. Chromatic 설정 자체도 포함해 설정 변경 시
이전 스냅샷을 재사용하지 않도록 합니다.

공통 CSS 생성에 영향을 주는 파일을 추가할 때는 `externals`와
`.github/workflows/chromatic.yml`, `.github/labeler.yml`의 UI 경로도 함께 확인해주세요.
전체 재촬영은 기준 이미지의 자동 승인이 아닙니다. 차이가 의도된 변경인지
확인한 뒤 Chromatic에서 승인해주세요.

자세한 내용은 [Chromatic의 외부 파일 변경 감지 문서](https://www.chromatic.com/docs/turbosnap/setup/#specify-external-files-to-trigger-a-full-re-test-when-they-change)를 참고해주세요.

<img width="850" height="446" alt="image" src="https://github.com/user-attachments/assets/9da000d4-e21a-460d-9c6f-1fb1f60c4a20" />

- **최소 1개의 승인**을 받은 후 `main` 브랜치에 병합해 주세요.
- 이후 릴리즈를 통해 기여한 내용이 배포됩니다.

## 코드 작성 및 검토

- PR 병합을 하기 위해서는 최소 1명의 동료 개발자로부터 승인을 받아야 하지만, 품질 향상을 위해서 긴급 건이 아니라면 2개의 승인을 받는 것이 권장됩니다.
- [Proposed] "Resolve conversation" 버튼은 코드 검토자가 피드백이 본인이 의도한 대로 조치되었는지 확인하는 차원에서 누릅니다. 코드 작성자가 임의로 Resolved 표시할 시 오해가 생길 수 있습니다.

## 의존성

- 항상 의존성을 최신 상태로 유지하도록 Dependabot을 코드 저장소에 설정해놓았습니다.
- Dependabot이 올린 PR을 늦지 않게 검토 및 병합하고 새로운 버전이 일으키는 breaking changes를 대응하는 작업은 팀 개발자 모두의 공동 책임입니다.
- Dependabot이 올린 PR을 반드시 PR 코멘트를 통해서 Dependabot에게 원하시는 작업을 시켜주세요. 직접 수정하시면 Dependabot은 해당 PR을 더 이상 자동으로 관리해주지 않습니다.


## 품질 검사

main 브랜치에 품질 기준에 미달하는 코드가 유입이 되지 않도록 PR을 올리시면 자동으로 품질 검사가 진행되고 실패할 경우 병합이 불가능합니다.
각 품질 검사는 개발자가 로컬 환경에서 직접 진행하실 수도 있습니다.

### Formatting
Prettier를 통해서 일관적인 코드 포멧팅을 유지하고 있습니다.
VSCode 사용자 분들은 [Prettier 익스텐션](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)을 쓰시면 코드를 작성하면서 자동으로 코드를 포멧팅할 수 있어서 편하니 추천드립니다.

[Prettier options](https://prettier.io/docs/options) 는 기본 설정값으로 해주시길 바랍니다.

### Linting

ESLint를 통해서 잠재적인 문제를 발견하고 모범 사례를 따르고 있습니다.
린팅 규칙을 위반하고 있는 코드가 있는지 확인하려면 다음 명령어를 실행합니다.

```sh
# 전체 검사
bun run lint

# 특정 파일 검사
bun run lint src/components/TextInput/TextInput.tsx
```

### Type Checking

TypeScript를 통해서 정적 타입 검사를 하고 있습니다.
타입 오류가 있는지 확인하려면 다음 명령어를 실행합니다.

```sh
bunx tsc
```

## npm 패키지 배포 과정

```mermaid
flowchart TD
  RELEASE_PR["1. GitHub UI > Actions에서<br/>Release PR 생성<br/>(개발자)"]
  TAG["3. 자동으로 태그 & GitHub Release Draft 생성됨<br/>(GitHub Action)"]
  PUBLISH["4. npm publish 실행<br/>(GitHub Action)"]

  RELEASE_PR --> |"2. Release PR Approve & Merge<br/>(개발자)"| TAG
  TAG --> PUBLISH
```
1. Release PR 생성: GitHub UI에서 Actions탭 > 좌측 사이드바 Workflow 목록 중, 'Release PR ⬆️' 클릭 > Run workflow 클릭 > Branch는 main, Version bump type은 patch/minor/major 중 선택 > 'Run workflow'버튼 클릭
<img width="800" height="100" alt="image" src="https://github.com/user-attachments/assets/470331db-9b8d-4695-96fb-58481fd0e78e" />
<br/>
<img width="384" height="346" alt="image" src="https://github.com/user-attachments/assets/1a0f27d2-f0ff-41a9-913e-3208c929992a" />
<br/>

- patch: 하위 호환성을 유지하면서 버그를 수정했을 때
  - 기능 추가 없이 오타를 고치거나 성능을 개선하는 등 사소한 수정일 때
- minor: 하위 호환성을 유지하면서 새로운 기능을 추가했을 때
  - 새로운 컴포넌트나 함수가 생겼지만, 기존 기능도 그대로 쓸 수 있을 때
- major: 호환되지 않는 API 변경 사항이 생겼을 때 (이전 버전과 호환 안 됨)
  - 기능이 완전히 바뀌거나 삭제되어, 사용자가 코드를 고쳐야 할 때 (Breaking Changes)
<br/>
<br/>
2. 생성된 Release PR Approve & Merge
<br/>
<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/8ac3a351-ca1d-48b3-9041-6c9a9a811e8d" />

<br/>
<br/>

3. Release PR이 Merge되면 자동으로 태그 & GitHub Release Draft 생성됨
<br/>

4. GitHub의 Code 탭 클릭 > 화면 오른쪽 중간부분의 Release 부분 클릭
<img width="354" height="159" alt="image" src="https://github.com/user-attachments/assets/6814aba1-21c1-4192-83f9-eb35c9a4872a" />

-> 생성된 Release Draft의 Edit모드 > Release notes 등 수정 후 'Publish release'버튼 클릭
<br/>
<br/>

5. [npm사이트](https://www.npmjs.com/package/daleui)에서 버전 update 확인
<img width="365" height="74" alt="image" src="https://github.com/user-attachments/assets/b294a3de-37c8-4e4b-9b0a-c29975392f94" />

## 기여 전 확인사항

코드 스타일, 네이밍 규칙, PR 작성 규칙 등을 이해하기 위해 먼저 [컨벤션 문서](https://github.com/DaleStudy/daleui/wiki/Conventions)를 읽어주세요.