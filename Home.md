# Build & Run

```shell
git clone https://github.com/hd132506/syspro_2019.git
cd syspro_2019
make
./yshell
```

# Code structure

### [yshell.c](#) 

메인 로직(프롬프트 라인 출력, 유저로부터 입력받은 명령어 파싱&실행)

### [init.c](#)

쉘이 시작할 때 돌아가야 할 기능들

- 시그널 블록(^C를 입력받아도 쉘이 종료하지 않음)
- 유저, 호스트, 현재 디렉토리 정보 찾아 저장
- History파일 생성[^1] (이미 존재하는 경우 파일사이즈를 0으로 자름(O_TRUNC))
- ㅇ



[^1]: History는 파일을 하나만 두고 쉘이 시작할때마다 초기화되게 하였으나  MacOS의 bash에서 