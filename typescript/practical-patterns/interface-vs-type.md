# interface vs type 사용 기준

## interface가 적합한 경우

- 객체/클래스의 형태(shape)를 정의할 때
- 확장 가능성이 있거나 OOP 스타일 설계
- 라이브러리가 export하는 타입 (사용자가 선언 병합으로 확장 가능하게)
- 팀이 OOP 출신이 많을 때

## type이 적합한 경우

- 유니온, 튜플, 원시 타입 alias
- Mapped Type, 조건부 타입 등 타입 조작
- 함수 타입을 간결하게 쓰고 싶을 때
- 팀이 함수형/유틸리티 타입 선호

## 현대 TS 커뮤니티의 일반적 관점

- React 컴포넌트 props 같은 경우 둘 다 흔하게 사용됨. TS 공식 문서도 일관적이지 않음
- 많은 팀이 "type 먼저 쓰고, 확장이나 선언 병합이 필요할 때 interface로" 가는 추세
- ESLint 규칙 `@typescript-eslint/consistent-type-definitions`로 프로젝트 내 통일 가능
