# 프로젝트에서의 TS 타입 활용 사례

TS를 프로젝트에 의식적으로 적용한 세 가지 사례.

## 1. BaseEntity로 도메인 엔티티 공통 구조 분리

`id`와 `createdAt`을 반복 선언하지 않기 위해 공통 구조를 `BaseEntity`로 분리했다. 엔티티가 많지 않아서 실용적 이득은 크지 않았지만, "이건 도메인 엔티티다"를 타입 이름으로 드러내는 컨벤션 효과가 있었다.

## 2. Omit으로 입력 타입을 엔티티에서 파생

`CreateJobPostInput`은 `JobPost`에서 서버가 생성하는 `id`, `createdAt`, `hourlyWage`를 뺀 타입이다. 엔티티가 변경되면 입력 타입도 자동으로 따라오기 때문에 동기화 실수가 사라졌다.

## 3. Record + 리터럴 유니온으로 필터 상태 잠금

필터 상태를 `Record<FilterKey, FilterValue>` + 리터럴 유니온으로 정의했다. `FilterKey`를 `'workTime' | 'hourlyWage'`로 제한해서, Dropdown의 `name` prop이나 `handleFilterChange` 호출에 잘못된 키가 들어가면 컴파일 타임에 잡혔다.

## 보충

CVA의 `VariantProps`나 react-hook-form의 타입도 사용했지만, 이는 라이브러리가 제공하는 컨벤션을 따른 것이라 TS 활용이라고 말하기는 어렵다.
