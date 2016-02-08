## [[CUnit|http://cunit.sourceforge.net/documentation.html]] 설치 및 테스트
CUnit을 클릭하여 코드 다운로드 및 문서 확인 가능함.
```shell
$ tar -xvf Unit-2.1-3.tar.bz2
$ vim bootstrap
# libtoolize --force --copy -> -> glibtoolize --force --copy && 로 수정하기
$ ./bootstrap
$ ./configure
$ make
$ sudo make install
```
위의 과정에 성공했다면 [[예제코드|http://cunit.sourceforge.net/example.html]]를 컴파일해보세요.

## Git 자주 쓰는 명령어
[[Git Pro Book|https://git-scm.com/book/ko/v2]] - 빛과 소금같은 책이니 많이 읽읍시다.

Git 명령어는 저도 자주 까먹으므로 생각날 때마다 여기에 올립니다. 다른 분들도 같이 올려주시면 :heart: 
```sh
# remote 브랜치를 볼 수 있음.
$ git branch -r 

# 이런 식으로 긴 명령을 적은 타이핑으로 쓸 수 있음'
$ git config --global alias.log2 'log -2 --oneline'

# 우분투를 깔면 git 기본 편집기가 nano인데 vim 으로 바꾸는 법
$ git config --global core.editor vim
```

## [[How do you attach a new pull request to an existing issue on github?|http://stackoverflow.com/questions/4528869/how-do-you-attach-a-new-pull-request-to-an-existing-issue-on-github]]
https://github.com/github/hub 를 이용해서 git과 github를 좀더 잘 연동해서 쓸 수 있는 것 같네요.