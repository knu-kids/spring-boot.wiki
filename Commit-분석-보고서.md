### 1
![](https://user-images.githubusercontent.com/23037916/29605646-a7d554f0-8826-11e7-8fdb-f7fb582c2d5f.jpg)
- 사용 X : org.springframework.util.FileSystemUtils 클래스가 더 이상 사용되지 않는 클래스가 되어 삭제

- 수정 : java.nio.file.FileVisitOption, Files, Path와 java.util.Comparator 클래스로 대체

### 2

![https://user-images.githubusercontent.com/22855079/29605941-a10b4f2a-8827-11e7-9ef1-798d8d5b0d4c.jpeg](https://user-images.githubusercontent.com/22855079/29605941-a10b4f2a-8827-11e7-9ef1-798d8d5b0d4c.jpeg)

- 사용 X : PooledConnectionFactory의 지원을 확장하였기 때문에 제 3자 객체를 바인딩하는 것이 필요 X

- 수정 : 모든 제 3 자 속성은 이제 명시 적 지원을 위해 더 이상 사용되지 않습니다.

3.
![https://user-images.githubusercontent.com/31262915/29606194-825982c6-8828-11e7-88fa-a9ed8c6bf0c4.PNG](https://user-images.githubusercontent.com/31262915/29606194-825982c6-8828-11e7-88fa-a9ed8c6bf0c4.PNG)

이 커밋은 HttpStatus에 대한 참조 제거하였습니다.
이 class가 Jersey만 사용되었기 때문에(즉, "spring-web"이 classpath 안에 존재하지 않기 때문데)"spring-web"에 있는 한 class의 import를 제거하였습니다.

