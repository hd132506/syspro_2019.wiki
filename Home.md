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
- 입력한 명령어와 입력된 시간을 기록하는 History파일 생성(이미 존재하는 경우 파일사이즈를 0으로 자름(O_TRUNC))
- clear 프로그램 실행

### [prompt.c](#)

프롬프트 입출력과 관련한 기능들

- init()함수로 저장해둔 유저이름, 호스트이름, 디렉토리 경로를 가져와 적절한 포맷으로 출력. 포맷은 맥북과 리눅스의 bash를 합쳤음. (username@host:current directory(!=path))
- 사용자로부터 command를 읽어와 .yhistory 파일에 저장

### [parser.c](#)

command를 구분자("&", ";", "&&", "<" 등)에 따라 나눠 exec 함수가 실행할 수 있는 적절한 형태로 변환하고 실행여부 및 순서, 파이프, 리다이렉션 등을 제어하며 실행

- 빈 명령어, exit 명령어 처리
- 구분자에 따라 나뉜 명령어를 차례대로 토큰화하고 실행 제어

### [executer.c](#)

cd, history 등의 쉘에 종속적인 명령어 처리 또는 파라미터로 들어온 프로그램 실행

- cd: chdir(), 뒤의 파라미터가 비었으면 home 디렉토리로 이동
- history: 인자가 없다면 현재 히스토리 출력. 포맷: "(명령 번호)(입력된 시간):(명령어)" 인자로 "refresh"가 들어온다면 .yhistory 파일 재생성



# Scratch Paper



# Other discussions

시간/개념 부족으로 개발하지 못했거나 떠오르는 생각들

### 설정파일

### 텍스트 컬러/굵기 등 UI 보정

### read_command에서 fgets 대신 getc 사용 

### History 보완

- 입력된 시간이 오버헤드가 커서 파일 생성시각 + 입력할때까지 경과된 시간으로 계산하는 방법도 좋을 듯하다.