## [[CUnit|http://cunit.sourceforge.net/documentation.html]] 설치 및 테스트
CUnit을 클릭하여 코드 다운로드 및 문서 확인 가능함.
```shell
$ tar -xvf Unit-2.1-3.tar.bz2
$ vim bootstrap
$ glibtoolize --force --copy
$ ./bootstrap
$ ./configuration
$ make
$ sudo make install
```
위의 과정에 성공했다면 [[예제코드|http://cunit.sourceforge.net/example.html]]를 컴파일해보세요.

## Git 자주 쓰는 명령어
[[GitProBook|https://git-scm.com/book/ko/v2]] - 빛과 소금같은 책이니 많이 읽읍시다.
```sh
$ git branch -r # remote 브랜치를 볼 수 있음.
```