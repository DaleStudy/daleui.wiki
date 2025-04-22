협업을 하면서 함께 지키면 좋은 개발 관습을 문서화합니다.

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

## 코딩

- 함수를 작성할 때는 가급적 화살표 문법보다는 `function` 키워드를 사용하기

## 테스팅

- 테스트 파일은 별도의 디렉토리에 중앙화 하지 않고 애플리케이션 파일 바로 옆에 둡니다.
- 단순한 테스트 구조를 위해서 테스트 대상 모듈의 구조가 복잡하지 않다면 `describe()-it()` 대신에 `test()`를 씁니다.

