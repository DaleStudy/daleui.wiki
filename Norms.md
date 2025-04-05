> [!NOTE]  
> 긍정적인 협업 환경을 조성하고 팀원 모두가 좋은 경험을 하기 위해서 팀 규범을 문서화하고 다 같이 따르고자 합니다.
팀 규범은 팀의 문화와 작업 방식을 형성하며, 보통 다음과 같은 요소들이 포함됩니다.
>
> 1. 의사소통 방식: 팀원들이 정보를 어떻게 공유하고 소통하는지에 대한 규칙.
> 1. 책임감: 각 팀원이 자신의 역할과 책임을 어떻게 이행할 것인지에 대한 기대.
> 1. 갈등 해결: 팀 내에서 갈등이 발생했을 때 이를 어떻게 해결할 것인지에 대한 접근 방식.
> 1. 결정-making: 팀이 의사 결정을 내리는 방법, 즉 합의, 투표 또는 리더의 결정 등.
> 1. 시간 관리: 회의의 시간, 마감일 준수 등 시간에 대한 규범.
>
> 정기적인 회고를 통해서 팀 규범을 계속해서 좋은 방향으로 업데이트해나갔으면 좋겠습니다.

- PM이 구해질 때 까지 모두가 PM이라는 마음가짐으로 프로젝트에 임해주세요. 스스로 티켓을 생성하고 요구 사항을 작성해주세요.
- 100% 원격/비대면으로 진행되는 프로젝트인 만큼 적극적인 자세로 소통하는 것이 너무 너무 중요합니다. 방해라고 생각하지 마시고 여러 채널을 통해서 활발하게 소통해주세요. 
  - Better to Over-communicate than Under
  - Better to open communication than to send DMs


## 프로젝트 설정

### 로컬 실행 환경 설정

1. **[Bun 설치하기](https://bun.sh/docs/installation)**
2. 리포지토리 관리자에게 초대를 요청하고 권한을 획득한 이후, 리포지토리를 클론합니다.
3. 터미널에서 아래 명령어를 실행합니다:

```sh
cd path/to/clone-repo
#  의존성 설치
bun install

# Storybook 실행 (디자인 시스템 기여 시)
bun run sb # or bun run storybook

# 마케팅 웹사이트 실행 (마케팅 웹사이트 기여 시)
bun run dev
```

## 코드 기여 가이드

1. [프로젝트 보드](https://github.com/orgs/DaleStudy/projects/9)에서 `To Do` 상태의 티켓을 선택하고 본인에게 할당합니다.
2. **프로젝트 설정**  
    - 먼저 [프로젝트 설정 가이드](#프로젝트-설정)를 완료합니다.
3. **브랜치 생성**  
    - `main` 브랜치에서 새로운 **feature 브랜치**를 생성합니다.  
    - 브랜치 이름에는 `-`, `_` 외의 **특수문자 사용은 제한**됩니다.  
    [참고 이슈](https://github.com/DaleStudy/daleui/issues/78#issuecomment-2753078560)

4. **기능 구현 및 커밋**  
    - 브랜치 내에서 소스 코드를 수정하고 커밋합니다.
    - 변경이 모두 완료되면 포크받은 리포지토리의 브랜치를 푸시합니다.

5. **테스트 작성**  
    - 기여한 코드가 정상적으로 동작하는지 확인할 수 있는 테스트 코드를 작성합니다.

6. **PR 생성**
    - [Pull Requests 페이지](https://github.com/DaleStudy/daleui/pulls)에서 새로운 PR을 생성합니다.  
    - PR이 등록된 이슈와 연관되어 있다면, PR 생성 후 오른쪽 사이드바의 `Development` 항목에서 해당 이슈를 선택해 연결해주세요.

      <img src="https://github.com/user-attachments/assets/9c5a398f-531c-4a66-8720-e43f0c5b968f" alt="PR 이슈 연결 예시" width="400">

7. **PR 리뷰 및 병합**  
    - 최소 한 명 이상의 관리자가 PR을 검토하고 코멘트를 남깁니다.  
    - 변경 요청이 있을 경우, 수정을 반영한 후 다시 푸시하고 리뷰를 요청합니다.  
    - **최소 1개의 승인**을 받은 후 `main` 브랜치에 병합됩니다.  
    - 이후 릴리즈를 통해 기여한 내용이 배포됩니다.



## 품질 검사

main 브랜치에 품질 기준에 미달하는 코드가 유입이 되지 않도록 PR을 올리시면 자동으로 품질 검사가 진행되고 실패할 경우 병합이 불가능합니다.
각 품질 검사는 개발자가 로컬 환경에서 직접 진행하실 수도 있습니다.

### Formatting
Prettier를 통해서 일관적인 코드 포멧팅을 유지하고 있습니다.
VSCode 사용자 분들은 [Pretteir 익스텐션](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)을 쓰시면 코드를 작성하면서 자동으로 코드를 포멧팅할 수 있어서 편하니 추천드립니다.

### Linting

ESLint를 통해서 잠재적인 문제를 발견하고 보범 사례를 따르고 있습니다.
린팅 규칙을 위반하고 있는 코드가 있는지 확인하려면 다음 명령어를 실행합니다.

```sh
$ bun run lint
```

### Type Checking

TypeScirpt를 통해서 정적 타입 검사를 하고 있습니다.
타입 오류가 있는지 확인하려면 다음 명령어를 실행합니다.

```sh
$ bunx tsc
```

## 프로젝트 구조

- `src/components` 아래에 폴더를 만들고, 그 안에 컴포넌트 파일, 스토리 파일, 테스트 파일을 위치시킵니다.
- 폴더 이름, 파일 이름, 컴포넌트 이름은 모두 PascalCase로 letter case를 통일합니다.
- 변수 이름, 함수 이름, prop 이름은 모두 camelCase로 letter case를 통일합니다.
- `index.tsx` 파일을 통해서 re-export하지 않습니다.

```
├── src
│   ├── components
│   │   ├── Checkbox
│   │   │   ├── Checkbox.stories.tsx
│   │   │   ├── Checkbox.test.tsx
│   │   │   └── Checkbox.tsx
```

## 테스팅

- 테스트 파일은 별도의 디렉토리에 중앙화 하지 않고 애플리케이션 파일 바로 옆에 둡니다.
- 단순한 테스트 구조를 위해서 테스트 대상 모듈의 구조가 복잡하지 않다면 `describer()-it()` 대신에 `test()`를 씁니다.

## 컨벤션

- 함수를 작성할 때는 가급적 화살표 문법보다는 `function` 키워드를 사용하기

## 관련 링크

- https://github.com/DaleStudy/leaderboard/pull/18#pullrequestreview-2377895806