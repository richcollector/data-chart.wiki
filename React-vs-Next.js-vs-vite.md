## React <img src="https://img.shields.io/badge/React-%2361DAFB" />

- 데이터를 Chart로 만드는 프로젝트 특성상 UI의 변화가 돋보여야할 것 같았습니다.
- CSR 특성상 초기 로딩 상태는 느리겠지만, 초기의 속도보다 유연한 UI 변화가 더 중요할 것 같아 React로 프로젝트를 시작하게 되었습니다.

## Next <img src="https://img.shields.io/badge/Next-%23646CFF" />

- 폴더구조 기반 라우팅으로 작동하는 방식이 코드를 자유롭게 작성할 수 없을 것 같았습니다.
- Next로 프로젝트를 만들어 본적이 있었는데, SEO를 최적화 하기 좋은 프레임워크라는 생각을 하였습니다.
- SSR과 SEO를 중점으로 보는 프로젝트를 한다면 사용할 것 같습니다.

## Vite <img src="https://img.shields.io/badge/Vite -%23FF4154" />

- Webpack과 같이 많이 사용되는 모듈 번들러로 프로젝트를 만들 때 고려를 하였습니다.
- Webpack이 자바스크립트로 구성된 툴로 interperted 언어이기 때문에, Go 언어로 작성된 Esbuild 툴을 사용하는 vite가 속도면에서는 더 빠릅니다.
- 처리해야할 코드의 양이 방대할 경우 Vite를 사용하였겠지만, 초기 로딩의 문제가 크지 않다면 사용하는 데이터량이 많지는 않아 기존 CRA로 작업을 하기로 하였습니다.

---
참고자료
- [Vite+React](https://velog.io/@mingle_1017/ViteReact)
- [Vite-React-프로젝트-생성하기](https://velog.io/@tkdals0978/WASITMS-Vite-React-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%83%9D%EC%84%B1%ED%95%98%EA%B8%B0)
- [왜 Create React App 대신 Vite일까](https://velog.io/@jaewoneee/%EB%A6%AC%EC%95%A1%ED%8A%B8-%EB%B3%B4%EC%9D%BC%EB%9F%AC%ED%94%8C%EB%A0%88%EC%9D%B4%ED%8A%B8-Create-React-App-vs-Vite)
