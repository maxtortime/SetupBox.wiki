## CUnit 설치 및 테스트
http://cunit.sourceforge.net/documentation.html 에서 Code 다운로드 및 Documentation 확인가능.

tar -xvf Unit-2.1-3.tar.bz2
vim bootstrap

libtoolize --force --copy && \

 -> glibtoolize --force --copy && \ 로 수정

bootstrap 실행

configuration 실행

make 실행

sudo make install 실행

성공적으로 설치가 완료되었다면,
예제코드 - (http://cunit.sourceforge.net/example.html) 컴파일

## Git 자주 쓰는 명령어
[[GitProBook|https://git-scm.com/book/ko/v2]] - 빛과 소금같은 책이니 많이 읽읍시다.
```sh
$ git branch -r # remote 브랜치를 볼 수 있음.
```
