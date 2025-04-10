# 코딩 컨벤션
## 명명 규칙
1. DB를 제외한 모든 변수명, 함수명, 파일명은 CamelCase로 적용한다.
2. user와 product의 pk를 각각 Id와 Code로 한다. 나머지는 idx라고 한다.
3. DTO 명명 규칙은 {POST / GET / PATCH / DELETE} + {작업내용} + {Req / Res} 로 한다.
4. 모든 엔티티는 BaseEntity를 상속 받아 구현한다.
5. CreateAt을 생성하기 위해서는 @Transactional 태그가 달린 메소드 안에서 save를 한다.