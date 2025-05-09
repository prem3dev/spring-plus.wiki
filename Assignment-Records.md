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

### 4. 테스트 코드 퀴즈 - 컨트롤러 테스트의 이해

### 5. 코드 개선 퀴즈 - AOP의 이해

## Level.2

### 6. JPA Cascade

### 7. N+1

### 8. QueryDSL

### 9. Spring Security

