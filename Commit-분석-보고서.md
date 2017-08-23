### 1
![](https://user-images.githubusercontent.com/23037916/29605646-a7d554f0-8826-11e7-8fdb-f7fb582c2d5f.jpg)
- 사용 X : org.springframework.util.FileSystemUtils클래스
- 수정 : java.nio.file.FileVisitOption, Files, Path와 java.util.Comparator 클래스를 이용

### 2

![https://user-images.githubusercontent.com/22855079/29605941-a10b4f2a-8827-11e7-9ef1-798d8d5b0d4c.jpeg](https://user-images.githubusercontent.com/22855079/29605941-a10b4f2a-8827-11e7-9ef1-798d8d5b0d4c.jpeg)

- 이 커밋은 PooledConnectionFactory의 지원을 확장하여
제 3 자 객체를 바인딩하는 것이 더 이상 필요하지 않습니다. 
- 모든 제 3 자
속성은 이제 명시 적 지원을 위해 더 이상 사용되지 않습니다.

이 변경의 주된 이유는 '연결 팩토리'와
`properties` 속성이 노출되었습니다. 전자는
`ConnectionFactory`와 키로 이해가되지 않습니다. 후자는
각 호출시 기본 ActiveMQConnectionFactory를 다시 빌드
기존 설정을 재사용하지 않아도됩니다.

3.
![https://user-images.githubusercontent.com/31262915/29606194-825982c6-8828-11e7-88fa-a9ed8c6bf0c4.PNG](https://user-images.githubusercontent.com/31262915/29606194-825982c6-8828-11e7-88fa-a9ed8c6bf0c4.PNG)

이 커밋은 HttpStatus에 대한 참조를 변경하였습니다.
이 class가 Jersey만 사용되었기 때문에 (즉, "spring-web"이 classpath 안에 존재하지 않기 때문에)"spring-web"에 있는 한 class에서 해당 import를 제거하였습니다.
