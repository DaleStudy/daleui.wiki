코드 리뷰를 하면서 팀원 간에 합의한 개발 관습을 문서화해 두었습니다. 항상 최신 상태를 유지하도록 팀원 모두 노력해주셨으면 좋겠습니다.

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

## 프로젝트 구조

- `src/components` 아래에 폴더를 만들고, 그 안에 컴포넌트 파일, 스토리 파일, 테스트 파일을 위치시켜 주세요.
- 폴더 이름, 파일 이름, 컴포넌트 이름은 모두 PascalCase로 letter case를 통일해 주세요.
- 변수 이름, 함수 이름, prop 이름은 모두 camelCase로 letter case를 통일해 주세요.
- `index.tsx` 파일을 통해 re-export하지 마세요.

```
├── src
│   ├── components
│   │   ├── Checkbox
│   │   │   ├── Checkbox.stories.tsx
│   │   │   ├── Checkbox.test.tsx
│   │   │   └── Checkbox.tsx
```

- 관련 논의: https://github.com/DaleStudy/leaderboard/pull/18#pullrequestreview-2377895806

## 컴포넌트

- 함수 컴포넌트를 작성할 때는 `function` 키워드로 선언해주세요.
- 이벤트 핸들러는 화살표 함수로 작성하여 변수에 할당해주세요.
- Boolean props는 is, has 접두사를 사용하지 않고 형용사 형태로 작성해주세요. (예: reversed)
- API 설명을 작성할 때는 명사 형태로 작성해주세요 (예: /\*_ 비활성화 상태 _/)
- 신규 컴포넌트 개발시 `index.ts`에 re-export하여 root import`import { Button } from "daleui"`가 가능하게 해주세요

## 스토리

- 스토리 제목이 컴포넌트 경로를 통해 자동 유추되도록 `title` 속성 값은 생략해주세요. 문자열로 직접 명시하면 타입 안전(type-safe)하지 않고, 컴포넌트 이름을 바꿀 때 싱크가 깨지기 쉬우니 참고해 주세요.
  - 관련 논의: https://github.com/DaleStudy/daleui/pull/168#discussion_r2048006809
- 여러 스토리에 걸쳐 필요한 args는 스토리 수준에서 중복하지 마시고 컴포넌트 수준에서 지정해주세요.
  - 관련 논의: https://github.com/DaleStudy/daleui/pull/168#discussion_r2048008436
- 컴포넌트의 기본값은 args에서 선언하여, 스토리에서 기본적으로 선택되도록 작성해주세요.
  - 관련 논의: https://github.com/DaleStudy/daleui/pull/792#discussion_r2756976616
- 스토리북이 기본 설정해 준 arg type을 덮어쓰면, 컴포넌트 타입이 변할 때마다 개발자가 신경 써서 arg type을 조정해야 하니 주의해 주세요. 아주 타당한 이유가 없는 한 arg type을 직접 지정하지 마세요.
  - 타당한 이유 예시)
    1. ReactNode Type을 사용해서 story에서 따옴표(")를 사용해야 할 때 -> `control: 'text'` 사용
    2. 컴포넌트를 여러개 export하는 compound pattern의 경우 -> `argType` 사용
- 항상 고정되어야 하는 prop은 Story의 argTypes에서 control: false로 선언해 주세요.
  - ex) Orientation Story에서 orientation props

## 테스트

- 테스트 파일은 별도 디렉토리에 중앙화하지 않고 애플리케이션 파일 바로 옆에 두세요.
- 단순한 테스트 구조를 위해 테스트 대상 모듈 구조가 복잡하지 않다면 `describe()-it()` 대신에 `test()`를 사용해 주세요.
- 이벤트를 발생시킬 때는 `fireEvent` 대신 `@testing-library/user-event` 패키지를 사용해 주세요. 브라우저 입장이 아닌 사용자 입장에서 테스트를 작성하기 위함입니다.
  - 관련 논의: https://github.com/DaleStudy/daleui/pull/170#discussion_r2057064150
- 테스트 제목은 한국어 사용자가 명세를 파악하기 쉽도록 한글로 작성해주세요.
  - 관련 논의
    - https://github.com/DaleStudy/daleui/pull/168#discussion_r2059342361
    - https://discord.com/channels/775115965964222492/1280152682044063837/1366565616299020288
- 스토리(Storybook)와 테스트(Unit Test)는 목적이 다르므로 분리 작성해 주세요.
  - 스토리: 문서화 및 데모 목적 / 테스트: 동작 검증 및 명세 목적
  - 따라서, 스토리에 의존하는 테스트(composeStories 등)는 사용하지 마세요.
  - 테스트는 스토리 변경에 영향받지 않고 독립적으로 동작하도록 작성해 주세요.
  - [관련 논의: Github 이슈](https://github.com/DaleStudy/daleui/issues/468), [관련 논의: 디스코드 정리](https://discord.com/channels/775115965964222492/1421262330506903562)
