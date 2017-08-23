![](https://user-images.githubusercontent.com/23037916/29605646-a7d554f0-8826-11e7-8fdb-f7fb582c2d5f.jpg)
Update test to migrate away from the now deprecated FileSystemUtils.
org.springframework.util.FileSystemUtils 클래스가 더 이상 사용되지 않아 java.nio.file.FileVisitOption, Files, Path와 java.util.Comparator 클래스를 이용하도록 수정