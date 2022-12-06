# BE 코딩 컨벤션

1. 매퍼 → 빌더패턴 지향
2. 엔티티 클래스에서 `@Setter` 사용 지양
    1. 꼭 필요하면 목적에 맞는 메서드 명으로 생성해서 사용하기
3. 엔티티 클래스 *`@NoArgsConstructor*(access = AccessLevel.PROTECTED)` 사용
    1. JPA에서 프록시를 생성하기 위해서 기본 생성자생성을 강제하는데 이 때 `AccessLevel`을 설정하지 않으면 외부에서 생성자에 쉽게 접근 할 수 있음
    2. 유지보수성 ⬆️ 접근가능성 ⬇️ ⇒ `ACCESSLEVEL = PROTECTED` 이하로 설정 
4. `@AllArgsConstructor` 지양
    1. 필드 변수의 순서에 의해 에러 발생 가능성
    2. 접근할 필요 없는 필드 값에 접근할 수 있음
    3. 필요한 필드들은 생성자를 만들어서 사용
5. *`@Builder`* 는 클래스레벨  생성자 메서드 레벨에서사용
6. 컨트롤러, 서비스 클래스에서 CRUD 메서드는 동사형으로 사용
7. [https://github.com/cheese10yun/spring-guide/blob/master/docs/directory-guide.md](https://github.com/cheese10yun/spring-guide/blob/master/docs/directory-guide.md)
    1. 디렉토리 구조
8. DTO ↔ Entity 매핑은 서비스 로직에서