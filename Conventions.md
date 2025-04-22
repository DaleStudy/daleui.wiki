코드 리뷰를 하면서 팀원 간에 합의한 개발 관습을 문서화합니다.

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

## 컴포넌트

- 함수 컴포넌트 작성할 때는 `function` 키워드로 선언해주세요.
- 이벤트 핸들러를 작성할 때는 화살표 함수를 선언 후에 변수에 할당해주세요.

## 스토리

- 스토리 제목이 컴포넌트 경로를 통해서 자동으로 유추될 수 있도록 `title` 속성의 값은 생략해주세요. 문자열로 직접 명시하면 타입 안전하지 않고, 컴포넌트 이름을 바꿀 때 싱크가 깨지기 쉽습니다.
  - 관련 논의: https://github.com/DaleStudy/daleui/pull/168/files#r2048006809
- 여러 스토리에 걸쳐서 필요한 args는 스토리 수준에서 중복하지 마시고 컴포넌트 수준에서 지정해주세요.
  - 관련 논의: https://github.com/DaleStudy/daleui/pull/168/files#r2048008436

## 테스트

- 테스트 파일은 별도의 디렉토리에 중앙화 하지 않고 애플리케이션 파일 바로 옆에 둡니다.
- 단순한 테스트 구조를 위해서 테스트 대상 모듈의 구조가 복잡하지 않다면 `describe()-it()` 대신에 `test()`를 씁니다.

