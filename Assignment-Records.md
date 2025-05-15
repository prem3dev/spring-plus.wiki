# Spring Plus

## Level.1

### 1. 코드 개선 퀴즈 - @Transactional의 이해

**A. [문제 인식 및 정의]**

@Transactional을 클래스 위에 붙이는 경우, 해당 클래스의 모든 public 메서드에 트랜잭션이 자동으로 적용된다. 이는 의도하지 않게 모든 메서드가 트랜잭션 내에서 실행되버린다. readOnly = true는 JPA의 변경 감지 기능을 비활성화해 성능을 향상시키는 대신, 쓰기 작업(저장, 수정, 삭제)을 허용하지 않는다. 그런데 클래스 전체에 이 옵션이 적용되면, 저장이나 삭제가 필요한 메서드에서도 readOnly = true가 적용되어, 내부에서 save나 delete 같은 작업을 시도할 경우 예외가 발생하거나 의도한 대로 작동하지 않게 된다.

**B. [해결 방안]**

트랜잭션은 클래스 단위가 아닌, 메서드 단위로 명시적으로 설정 해야 한다. 조회 메서드에는 @Transactional(readOnly = true)를, 변경이 일어나는 메서드에는 @Transactional을 붙여 사용하는 방식이 안전하고 명확하다.	

**C. [해결 완료]**

package org.example.expert.domain.todo.service.TodoService;

![image](https://github.com/user-attachments/assets/e4a12992-6f31-4569-becb-d0e3911828df)

### 2. 코드 추가 퀴즈 - JWT의 이해

**A. [요구 사항]**

- User의 정보에 nickname이 필요
    
  - User 테이블에 nickname 컬럼을 추가
    
  - nickname은 중복 가능

- JWT claim에 User nickname 추가

**B. [해결 완료]**

package org.example.expert.domain.user.entity.User;

package org.example.expert.domain.auth.service.AuthService;

package org.example.expert.domain.auth.dto.request.SignupRequest;

package org.example.expert.config.JwtUtil;

package org.example.expert.config.JwtFilter;

![image](https://github.com/user-attachments/assets/41222911-a777-4255-9105-07fc64e0eac8)

**C. [수정 후 문제 발견]**

userNIckName 필드가 빠져있는 생성자를 이용한 메서드를 발견하였다.

![image](https://github.com/user-attachments/assets/f70ca8ce-80d6-48d8-a65b-485bfd749d28)

실제로 다양한 엔티티 들에서 UserRepository에서 영속화된 User를 연관 지어 저장하지 않고 인증 정보로 만들어진 임시 User 객체로 이를 수행하고 있다.

![image](https://github.com/user-attachments/assets/cc02ee11-d049-4bf0-b0c4-e2af251a2e85)

여기서 드는 의문과 불안함은, 예를 들어 이런 관계로 영속화된 Todo Entity에서 getUser().getNickName()을 하면 관연 정상적인 값이 들어있냐는 것이다.

Todo를 단건 조회 후 이를 확인해보았다.
 
![image](https://github.com/user-attachments/assets/d43b6f39-6fd8-4c6e-820e-f156c633f14c)

정상적으로 tester라는 nickname이 출력되었다.

이는

- 첫째, Todo.user 필드가 @ManyToOne(fetch = LAZY)이고 CascadeType.PERSIST나 MERGE가 없음

이 경우 JPA는 User 객체를 저장하려고 하지 않기 때문. 대신 user_id만 꺼내서 Todo의 외래 키로 사용한다.

따라서 User가 영속 상태가 아니더라도 예외 없이 insert가 일어날 수 있습니다.

- 둘째, user.getId() 값이 들어간 상태이므로 JPA는 해당 User가 이미 존재한다고 가정

이때 User 객체는 JPA 입장에서는 Detached 또는 Transient한 객체지만, @JoinColumn(name = "user_id")에 들어갈 외래 키 값(id)만 존재하므로 쿼리를 날릴 필요가 없다.

즉, @ManyToOne 관계에서 외래 키 ID만 채워져 있으면 JPA는 참조 객체 전체가 필요하지 않다고 보고 insert를 생략할 수 있다.

- 셋째, lazy 로딩에 의해 Todo를 조회하면서 연관된 User를 DB에서 새로 조회함에 따라 위와 같이 정상적으로 출력 되었다.

**fromAuthUser() 사용이 현재 구조에서는 실질적인 문제가 없지만, 주의가 필요한 이유는 다음과 같다.**

- 팀원이 연관 관계를 양방향으로 확장했을 때의 문제이다.

예를 들어, 현재는 Todo → User 단방향이지만, 이후 유지보수 중에 User → List<Todo> 양방향으로 변경되면서 cascade = PERSIST, cascade = MERGE 설정이 추가될 가능성이 있다.

이렇게 되면 Todo 저장 시 연관된 User까지 같이 저장하려고 시도하게 되고 이때 fromAuthUser()로 생성한 비영속 User 객체는 필드가 일부 비어 있을 수 있기 때문에, nickName 등의 NOT NULL 제약 조건을 위반하여 예외가 발생할 수 있다.

**D. [사견]**

인증 정보를 이용하여 영속화된 엔티티로 연관 관계를 형성 하게 끔 수정하는 것이 옳다고 생각한다.

### 3. 코드 개선 퀴즈 -  JPA의 이해

**A. [요구 사항]**

- 할 일 검색 시 `weather` 조건으로도 검색가능

    - `weather` 조건은 있을 수도 있고, 없을 수도 있다.

- 할 일 검색 시 수정일 기준으로 기간 검색이 가능

    - 기간의 시작과 끝 조건은 있을 수도 있고, 없을 수도 있다.

- JPQL을 사용하고, 쿼리 메소드명은 자유롭게 지정하되 너무 길지 않아야 한다.

**B. [해결 방안]**

검색 조건을 nullable하게 받을 수 있는 dto를 새로 생성 후 각 조건을 파라미터로 @Query의 WHERE절에서 'IS NULL OR'을 사용하여 동적 조회

**C. [해결 완료]**
package org.example.expert.domain.todo.dto.request.PagingCond;

package org.example.expert.domain.todo.service.TodoService;

package org.example.expert.domain.todo.repository.TodoRepository;

Dto 생성, Jpql 수정 후 조회
![image](https://github.com/user-attachments/assets/363a9f9f-30dc-4174-98f7-3653aa4c4156)

**D. [수정 후 문제 발견]**

응답 dto로 변환하는 가운데, todo.getUser로 lazy로딩에 따른 N+1 문제가 발생 하였다.

![image](https://github.com/user-attachments/assets/6422c635-cc26-47a5-ae33-667144202fe7)

**E. [문제 해결]**

@BatchSize 적용

![image](https://github.com/user-attachments/assets/e237e837-6701-4668-b3cd-07dbdd7cb377)

### 4. 테스트 코드 퀴즈 - 컨트롤러 테스트의 이해

**A. [문제 인식 및 정의]**

해당 예외를 다루는 RestControllerAdvice의 Exceptionhandler에서는 HttpStatus를 BAD_REQUEST로 응답하고 있다.

![image](https://github.com/user-attachments/assets/60d3fde9-32dc-4f78-885a-92c0670b4315)

**B. [해결 방안]**

mockMvc.perform(get("/todos/{todoId}", todoId)).andExpect() 부분을 이에 맞게 수정 해주어야 한다.

**C. [해결 완료]**

TestCode 수정

![image](https://github.com/user-attachments/assets/afe8f8ed-1470-4405-bf9c-7d2057fe4665)

**D. [개선 사항]**

기존 when(...).thenThrow(...)는 BDD 방식이 아니라 Mockito의 기본 mock 설정 방식이며,  
'예외를 던진다'는 가정은 when이 아닌 given에 두는 것이 BDD 맥락에 더 적합하다고 판단하여,  
BDD 스타일의 given(...).willThrow(...)로 변경하였다.

![image](https://github.com/user-attachments/assets/6db42401-cc10-4a48-b8d7-4d699214ae05)

### 5. 코드 개선 퀴즈 - AOP의 이해

**A. [문제 인식 및 정의]**

해당 문제는 요구 사항과는 다르게 아래와 같이 UserAdminController 클래스의 changeUserRole()가 아닌 UserController의 유저 단건 조회 이후의 시점에 적용되고 있다.

포스트맨

![image](https://github.com/user-attachments/assets/ba971892-bd11-4f1e-ab96-bb1013f2feff)

로그

![image](https://github.com/user-attachments/assets/8869a4f4-386d-4e34-82d9-b166fa631327)

**B. [해결 완료]**

package org.example.expert.aop.AdminAccessLoggingAspect;

@Before로 수정 후 로그

![image](https://github.com/user-attachments/assets/07b5fae9-9a50-4e49-a682-381fcd068dd1)

aop 대상 메서드 변경

![image](https://github.com/user-attachments/assets/f1357400-c1e8-4748-abc1-225e41cf57bb)

## Level.2

### 6. JPA Cascade

**A. [문제 인식 및 정의]**

this.managers.add(new Manager(user, this))만으로는 managers 테이블에 insert 쿼리가 발생하지 않는다. 이를 영속화하려면 해당 컬렉션 필드에 Cascade 설정이 필요하다.

**B. [해결 방안]**

해당 컬렉션 필드 상단에 @OneToMany(mappedBy = "todo", cascade = CascadeType.PERSIST)로 설정해야 한다. 

**C. [해결 완료]**

package org.example.expert.domain.todo.entity.Todo;

![image](https://github.com/user-attachments/assets/604d0350-623d-4fba-bdde-ca6ae7c9a287)

### 7. N+1

**A. [문제 인식 및 정의]**

CommentRepository의 findByTodoIdWithUser()는 관련 User를 JOIN으로 조회하는데, comment Entity에서 user 필드는 FetchType.LAZY로 설정되어 있어
comment.getUser() 호출 시 n+1 문제가 발생한다.

**B. [해결 방안]**

JOIN을 JOIN FETCH로 수정한다.

**C. [해결 완료]**

package org.example.expert.domain.comment.repository.CommentRepository;

아래와 같이 commets와 users 두 테이블의 컬럼이 한 쿼리로 SELECT 되고 c.user가 Lazy 대신 즉시 로딩된다.

![image](https://github.com/user-attachments/assets/a0dab6c6-62c8-461d-9bfd-81a509fb44be)

### 8. QueryDSL

**A. [요구 사항]**

- JPQL로 작성된 `findByIdWithUser` 를 QueryDSL로 변경

- N+1 문제가 발생하지 않도록 유의

**B. [해결 완료]**

fetch join이 추가된 querydsl 단건 조회 구현

package org.example.expert.config.QuerydslConfig;

package org.example.expert.domain.todo.service.TodoService;

조회시 발생한 쿼리

![image](https://github.com/user-attachments/assets/3495b897-6b46-4af1-98f7-f101e6fa84bb)

### 9. Spring Security

**A. [요구 사항]**
- 기존 `Filter`와 `Argument Resolver`를 사용하던 코드들을 Spring Security로 변경
    - 접근 권한 및 유저 권한 기능은 그대로 유지
    - 권한은 Spring Security의 기능을 사용
- 토큰 기반 인증 방식은 유지할 거예요. JWT는 그대로 사용

**B. [해결 과정]**

- 요구 사항에서 Jwt를 유지하기 때문에 SecurityConfig의 SecurityFilterChain() 에서 csrf는 disable로 설정하고 session 또한 SessionCreationPolicy를 STATELESS로 설정했다.

- requestMatchers("auth/**").permitAll().anyRequest().authenticated())를 이용하여 기존 jwt 내부의 whiteList 개념을 적용, SecurityContextHolder에 인증 객체가 존재하지 않아도 해당 url로 시작하는 경우 허용되도록 설정했다.

- SpringSecurity 기반에서 도메인에서 사용 중인 @Auth AuthUser를 그대로 사용하기 위해 AuthUserArgumentResolver의 resolveArgument()에서 인증 정보를 requset가 아닌 SecurityContextHolder에서 가져와 임시 인증 객체인 AuthUser를 생성하도록 변경하였다.

- Admin인 전용 Api의 경우 @PreAuthorize("hasAuthority('ADMIN')") 로직을 추가하였고

이를 위해

  - UserRole Enum에서 아래와 같은 메서드 추가

`public String getAuthority() {
        return "Role_" + name();
    }` 

  - CustomUserDetails에서 아래와 같이 이를 사용하였다.

` @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return List.of(new SimpleGrantedAuthority(user.getUserRole().getAuthority()));
    }`

**C. [해결 완료]**

package org.example.expert.config.SecurityConfig;

package org.example.expert.config.CustomUserDetails;

package org.example.expert.config.JwtFilter;

package org.example.expert.config.AuthUserArgumentResolver;

package org.example.expert.domain.user.service.CustomUserDetailsService;

- SecurityContextHolder에 인증 정보 존재 여부 확인

![image](https://github.com/user-attachments/assets/d3aca05d-9dab-4ce1-b464-070f1e353804)

- Token이 없이 permitAll()에 해당하지 않은 api 사용시 나오는 포스트맨 응답

![image](https://github.com/user-attachments/assets/040b8d3e-0813-4071-9e46-c27bdaaf2df6)