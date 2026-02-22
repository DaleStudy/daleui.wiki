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


## npm 패키지 배포 과정

```mermaid
flowchart TD
  MAIN[main 브랜치]
  RELEASE_PR["버전 bump &<br/>Release PR 생성<br/>(GitHub Action)"]
  TAG["태그 생성 &<br/>GitHub Release Draft 생성<br/>(GitHub Action)"]
  PUBLISH["npm publish 실행<br/>(GitHub Action)"]

  MAIN -->|"GitHub UI에서<br/>Release PR 실행<br/>(개발자)"| RELEASE_PR
  RELEASE_PR -->|"Release PR 리뷰 & 머지<br/>(개발자)"| TAG
  TAG -->|"GitHub Release 발행<br/>(개발자)"| PUBLISH
```