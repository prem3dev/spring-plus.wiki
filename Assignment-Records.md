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

**A. [문제 인식 및 정의]**

**B. [해결 방안]**

**C. [해결 완료]**

package org.example.expert.domain.user.entity.User;
package org.example.expert.domain.auth.service.AuthService;
package org.example.expert.domain.auth.dto.request.SignupRequest;
package org.example.expert.config.JwtUtil;
package org.example.expert.config.JwtFilter;

![image](https://github.com/user-attachments/assets/41222911-a777-4255-9105-07fc64e0eac8)

### 3. 코드 개선 퀴즈 -  JPA의 이해

Dto 생성, Jpql 수정 후 조회
![image](https://github.com/user-attachments/assets/363a9f9f-30dc-4174-98f7-3653aa4c4156)
user 쿼리가 1개?
![image](https://github.com/user-attachments/assets/2025dd0d-aa87-4567-8aff-9226330a5cf9)
N+1
![image](https://github.com/user-attachments/assets/6422c635-cc26-47a5-ae33-667144202fe7)
@BatchSize 적용
![image](https://github.com/user-attachments/assets/e237e837-6701-4668-b3cd-07dbdd7cb377)

### 4. 테스트 코드 퀴즈 - 컨트롤러 테스트의 이해
ControllerAdvice
![image](https://github.com/user-attachments/assets/60d3fde9-32dc-4f78-885a-92c0670b4315)
TestCode 수정
![image](https://github.com/user-attachments/assets/afe8f8ed-1470-4405-bf9c-7d2057fe4665)
BDD형식으로 변경
![image](https://github.com/user-attachments/assets/6db42401-cc10-4a48-b8d7-4d699214ae05)

### 5. 코드 개선 퀴즈 - AOP의 이해


포스트맨
![image](https://github.com/user-attachments/assets/ba971892-bd11-4f1e-ab96-bb1013f2feff)

로그
![image](https://github.com/user-attachments/assets/8869a4f4-386d-4e34-82d9-b166fa631327)

@Before 수정 후 로그
![image](https://github.com/user-attachments/assets/07b5fae9-9a50-4e49-a682-381fcd068dd1)

aop 대상 메서드 변경
![image](https://github.com/user-attachments/assets/f1357400-c1e8-4748-abc1-225e41cf57bb)


## Level.2

### 6. JPA Cascade

CascadeType = PERSIST는 연관된 Entity를 생성 후 영속화 하지 않으면 해당 Entity의 영속화 또한 불가능 하다는 제한이 아닌가? 생각하고 있었고 추가로 연관 Entity를 생성하고 편의 메서드를 통해 등록해 주어야 한다고 이해하고 있었다.  
![image](https://github.com/user-attachments/assets/eada2c69-aec0-4a3a-b874-7cf30ee080c6)
매니저 insert 쿼리가 두 번 날라가서 manager row가 중복으로 생김
![image](https://github.com/user-attachments/assets/29b283fe-a69e-4fd7-a995-355749bd90b6)
정상작동
![image](https://github.com/user-attachments/assets/604d0350-623d-4fba-bdde-ca6ae7c9a287)

### 7. N+1

![image](https://github.com/user-attachments/assets/a0dab6c6-62c8-461d-9bfd-81a509fb44be)

select ... from comments ... users ... | 🔹 두 테이블의 컬럼을 한 쿼리로 SELECT
user_id로 연결됨 연관 필드 c.user가 Lazy 대신 즉시 로딩됨

### 8. QueryDSL
![image](https://github.com/user-attachments/assets/3495b897-6b46-4af1-98f7-f101e6fa84bb)

### 9. Spring Security

![image](https://github.com/user-attachments/assets/d3aca05d-9dab-4ce1-b464-070f1e353804)

![image](https://github.com/user-attachments/assets/040b8d3e-0813-4071-9e46-c27bdaaf2df6)

