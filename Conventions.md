코드 리뷰를 하면서 팀원 간에 합의한 개발 관습을 문서화합니다. 항상 최신의 상태를 유지하기 위해서 팀원 모두 노력해주셨으면 좋겠습니다.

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

- 관련 논의: https://github.com/DaleStudy/leaderboard/pull/18#pullrequestreview-2377895806

## 코드 작성 및 검토

- 컴포넌트 설계와 구현은 구분해서 Pull Request를 제출합니다. 바람직한 컴포넌트 API에 대한 사전 합의를 진행함으로써 엉뚱한 구현을 방지하기 위함입니다.
- PR 병합을 하기 위해서는 최소 1명의 동료 개발자로부터 승인을 받아야 하지만, 품질 향상을 위해서 긴급 건이 아니라면 2개의 승인을 받는 것이 권장됩니다.
- [Proposed] "Resolve conversation" 버튼은 코드 검토자가 피드백이 본인이 의도한 대로 조치되었는지 확인하는 차원에서 누릅니다. 코드 작성자가 임의로 Resolved 표시할 시 불필요한 오해가 생길 수 있습니다.

## 컴포넌트

- 함수 컴포넌트 작성할 때는 `function` 키워드로 선언해주세요.
- 이벤트 핸들러를 작성할 때는 화살표 함수를 선언 후에 변수에 할당해주세요.

## 스토리

- 스토리 제목이 컴포넌트 경로를 통해서 자동으로 유추될 수 있도록 `title` 속성의 값은 생략해주세요. 문자열로 직접 명시하면 타입 안전하지 않고, 컴포넌트 이름을 바꿀 때 싱크가 깨지기 쉽습니다.
  - 관련 논의: https://github.com/DaleStudy/daleui/pull/168#discussion_r2048006809
- 여러 스토리에 걸쳐서 필요한 args는 스토리 수준에서 중복하지 마시고 컴포넌트 수준에서 지정해주세요.
  - 관련 논의: https://github.com/DaleStudy/daleui/pull/168#discussion_r2048008436

## 테스트

- 테스트 파일은 별도의 디렉토리에 중앙화 하지 않고 애플리케이션 파일 바로 옆에 둡니다.
- 단순한 테스트 구조를 위해서 테스트 대상 모듈의 구조가 복잡하지 않다면 `describe()-it()` 대신에 `test()`를 씁니다.
- 이벤트를 발생시킬 때는 `fireEvent` 대신에 `@testing-library/user-event` 패키지를 사용해 주세요. 브라우저 입장이 아닌 사용자 입장에서 테스트를 작성하기 위함입니다.
  - 관련 논의: https://github.com/DaleStudy/daleui/pull/170#discussion_r2057064150
- 테스트 제목은 한국어 사용자가 쉽게 명세를 파악하기 쉽도록 한글로 작성해주세요.
  - 관련 논의
    - https://github.com/DaleStudy/daleui/pull/168#discussion_r2059342361
    - https://discord.com/channels/775115965964222492/1280152682044063837/1366565616299020288

## 의존성

- 항상 의존성을 최신 상태로 유지하기 위해서 Dependabot을 코드 저장소에 설정해놓았습니다.
- Dependabot이 올린 PR을 늦지 않게 검토 및 병합하고 새로운 버전이 일으키는 breaking changes를 대응하는 작업은 팀 개발자 모두의 공동 책임입니다.
- Dependabot이 올린 PR을 반드시 PR 코멘트를 통해서 Dependabot에게 원하시는 작업을 시켜주세요. 직접 수정하시면 Dependabot은 해당 PR을 더 이상 자동으로 관리해주지 않습니다.

