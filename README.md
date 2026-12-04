# webserv

nginx 형식의 설정 파일을 읽어 정적 파일 제공, 파일 업로드, CGI 실행을 처리하는 HTTP/1.1 서버다.

42 과제로 만들었다. 리스닝 소켓, 클라이언트 연결, CGI 프로세스의 입출력을 모두 하나의 이벤트 루프(`epoll`/`kqueue`)에서 논블로킹으로 처리한다.

| 항목 | 내용 |
|---|---|
| 유형 | 42 과제 (팀) |
| 기간 | 2023.09 ~ 2023.12 |
| 인원 | 3명 |
| 언어 | C++98, Make |

## 과제 개요

C++98로 HTTP 서버를 구현하는 과제다.

- 모든 입출력은 논블로킹이어야 하고, 읽기와 쓰기를 하나의 멀티플렉싱 호출로 감시해야 한다.
- 포트, 경로별 허용 메서드, 요청 본문 크기 제한, 에러 페이지, 리다이렉트, 디렉터리 목록, CGI를 설정 파일로 지정할 수 있어야 한다.
- 정적 파일 제공, 파일 업로드, `GET`/`POST`/`DELETE` 메서드, CGI 실행을 지원해야 한다.
- 보너스 항목인 여러 종류의 CGI 지원도 구현했다.

## 팀 구성과 내 역할

3명이 [world-famous-webserv/webserv](https://github.com/world-famous-webserv/webserv)에서 함께 개발했다. 이 저장소는 그 fork다.

| 구성원 | 맡은 부분 |
|---|---|
| 본인 | 빌드 환경과 저장소 설정, IO 멀티플렉싱, HTTP 요청/응답 처리, CGI 실행, tester 대응 버그 수정 |
| 팀원 A | 설정 파서, URI와 `location` 매칭, `POST` 파일 업로드, 테스트 환경과 CGI 예제 |
| 팀원 B | `DELETE`, `index`/`autoindex`, 쿠키와 세션 |

빌드 환경은 라이브러리(`libs/`)와 실행 파일(`src/`)이 `build/Rules.mk` 하나를 같이 쓰도록 잡았다. 그 위에 `epoll`과 `kqueue`를 같은 인터페이스로 감싼 이벤트 루프(`libs/multiplex`)를 올렸다.

HTTP 쪽에서는 요청 파서와 응답 생성, chunked 본문 수신, `return`과 `error_page` 처리, 메서드 인터페이스를 만들었다. CGI는 `socketpair`, `fork`, `execve`로 실행하고 입출력을 이벤트 루프에 등록해 처리했으며, timeout과 자식 프로세스 회수까지 넣었다.

막바지에는 42 tester를 돌리며 100MB 요청 본문, `SIGPIPE`, `client_max_body_size`에서 나온 버그를 고쳤다.

브랜치는 gitflow로 운영했고 feature 브랜치는 squash merge로 합쳤다. 메서드와 기능별 요구사항은 issue에 정리해 두고 작업했다.

## 주요 기능

- 이벤트 루프: Linux에서는 `epoll`, macOS에서는 `kqueue`로 모든 소켓의 읽기와 쓰기를 한곳에서 감시한다.
- 설정 파일: nginx 형식의 `http`, `server`, `location` 블록을 읽는다. `server` 블록마다 포트를 달리해 여러 서버를 함께 띄운다.
- 메서드: `GET`, `POST`, `PUT`, `DELETE`를 처리한다.
- 요청 본문: `Content-Length` 방식과 `Transfer-Encoding: chunked` 방식을 모두 받는다.
- 경로별 설정: `root`, `index`, `autoindex`, `limit_except`, `client_max_body_size`, `error_page`, `return`을 적용한다.
- CGI: `fastcgi_pass <확장자> <실행 파일>`로 확장자마다 실행 파일을 지정한다. CGI와 연결한 소켓에는 10초 송수신 timeout을 걸고, `Cgi` 객체를 정리할 때 아직 끝나지 않은 자식 프로세스는 종료시켜 회수한다.
- 쿠키: 요청의 `Cookie` 헤더를 CGI에 `HTTP_COOKIE`로 넘기고, CGI가 출력한 `Set-Cookie`를 응답에 싣는다. 예제 CGI는 `session_id` 쿠키를 읽는다.

## 기술 스택

- C++98 (`-Wall -Wextra -Werror -Wpedantic -std=c++98`)
- GNU Make
- `epoll` (Linux), `kqueue` (macOS)
- POSIX 소켓, `socketpair`, `fork`, `execve`
- Python 3, Bash (예제 CGI 스크립트)

## 빌드 및 실행

```bash
make            # libs와 src를 빌드하고 ./webserv 링크를 만든다
make conf       # data/webserv.conf.template에서 data/webserv.conf를 만든다
./webserv       # 인자가 없으면 data/webserv.conf를 읽는다
```

`make conf`는 템플릿 안의 경로를 현재 디렉터리와 `python3`, `bash`의 실제 위치로 바꿔 설정 파일을 만든다. 다른 설정 파일을 쓰려면 `./webserv <설정 파일>`로 실행한다.

기본 설정으로는 서버 두 개가 뜬다. 4242 포트는 42 tester용이고 8080 포트는 예제 페이지용이다. 서버를 띄워 두고 다른 터미널에서 `curl`로 확인한다.

```bash
curl -i http://localhost:8080/                      # 200, index.html
curl -i http://localhost:8080/nothing               # 404, error_page
curl -i http://localhost:8080/naver                 # 301, return
curl -i -X DELETE http://localhost:8080/            # 405, limit_except
curl -i http://localhost:8080/uploaded_files/       # 200, autoindex
curl -i -X POST -H "Transfer-Encoding: chunked" --data-binary @Makefile http://localhost:8080/uploaded_files/chunk.txt   # 201
curl -i -X DELETE http://localhost:8080/uploaded_files/chunk.txt   # 204
```

Ubuntu 24.04 (WSL2), g++ 13.3.0, GNU Make 4.3에서 실행해 확인한 결과다.

Linux(`epoll`)에서는 CGI 요청(`/cgi-bin/echo.sh` 등)이 응답 없이 대기 상태로 남는다 (issue #68).

## 아키텍처

```text
libs/multiplex   이벤트 루프(Multiplex)와 IOEvent 인터페이스
libs/config      nginx 형식 설정 파일 파서
src              Server(리스닝 소켓), Client(연결), main
src/http         요청 파서, 응답, CGI, 쿠키와 세션
src/http/method  GET, POST, PUT, DELETE, index/autoindex
build            공통 빌드 규칙 (Rules.mk)
data             설정 파일 템플릿
resources        예제 페이지, 예제 CGI, 42 tester용 파일
test             multiplex와 config 단독 테스트, 42 tester
```

멀티플렉싱과 설정 파서는 HTTP 코드 없이도 쓸 수 있게 정적 라이브러리(`libmultiplex.a`, `libconfig.a`)로 떼어 냈다. 둘 다 `test/` 아래에 따로 실행해 볼 수 있는 예제가 있다.

이벤트 루프에 올라가는 객체는 모두 `IOEvent`를 상속해 `Open`, `Read`, `Write`, `Update`를 구현한다. `Multiplex`는 어느 fd가 어느 `IOEvent`인지만 알고, 이벤트가 오면 그 객체의 `Read`나 `Write`를 호출한다.

| 클래스 | fd | 하는 일 |
|---|---|---|
| `Server` | 리스닝 소켓 | `Read`에서 `accept`한 뒤 `Client`를 만들어 루프에 등록한다 |
| `Client` | 연결 소켓 | `Read`에서 `recv`한 데이터를 입력 버퍼에 쌓고, `Write`에서 출력 버퍼의 내용을 `send`한다 |
| `Cgi` | `socketpair`의 한쪽 | `Write`에서 요청 본문을 CGI에 보내고, `Read`에서 CGI의 출력을 받는다 |

요청 하나가 처리되는 순서는 이렇다.

1. `Client::Read`가 받은 데이터를 입력 버퍼에 쌓는다.
2. 루프가 한 바퀴 돌 때마다 `Update`가 호출되고, `HttpRequest`가 시작 줄, 헤더, 본문(chunked라면 chunk 길이와 chunk 본문) 순으로 한 단계씩 파싱한다. 데이터가 아직 다 오지 않았으면 그 단계에 머문다.
3. 파싱이 끝나면 `Http::Execute`가 `location`을 찾고, `client_max_body_size`, `return`, `limit_except`를 차례로 검사한 뒤 메서드를 실행한다.
4. 대상 파일의 확장자에 `fastcgi_pass`가 지정되어 있으면 `Cgi`를 만들어 루프에 등록한다.
5. 응답이 완성되면 출력 버퍼에 쓰고, `Client::Write`가 보낼 수 있는 만큼씩 나눠 보낸다.

## 개발 과정

### 2023.12 CGI 안정화, tester 대응, 릴리스
- CGI 처리를 다시 작성하고 `PUT`을 추가했다 (PR #58).
- CGI 자식 프로세스가 좀비로 남는 문제를 고쳤다 (issue #57).
- 42 tester를 돌리며 100MB `POST`와 CGI 요청, `SIGPIPE`, `client_max_body_size`, 응답 헤더에서 나온 버그를 고쳤다.
- CGI timeout과 `Set-Cookie` 응답을 추가하고, 설정 파일과 리소스 디렉터리를 정리했다.
- WSL 환경에서 테스트하고 Linux에서 CGI가 끝나지 않는 현상을 기록했다 (issue #68).
- `release`를 `main`에 병합했다 (PR #69, #70).

좀비 프로세스는 `waitpid`를 호출할 틈이 없어서 생겼다. 자식 프로세스가 끝나면 소켓이 닫히고, 소켓이 닫히면 등록해 둔 이벤트도 함께 사라졌기 때문이다. `Cgi` 소멸자에서 `waitpid`로 회수하도록 고쳤다.

### 2023.12 메서드, 설정 지시어, chunked 요청
- `return`과 `error_page`를 처리했다 (PR #33).
- 메서드 인터페이스를 추가하고, `GET`, `POST`, chunked 요청의 요구사항을 issue로 정리했다 (PR #38, issue #40 ~ #42).
- chunked 요청 본문 수신을 구현했다 (PR #45).

### 2023.11 HTTP 모듈과 요구사항 정리
- HTTP 요청/응답 모듈을 추가하고 `Multiplex`에 `Update` 이벤트를 넣었다 (issue #14, PR #15).
- `DELETE`, 디렉터리 인덱스, URI 파싱의 요구사항을 issue로 정리했다 (issue #19, #20, #23).
- 헤더 이름의 대소문자를 구분하던 문제와, 이전 body 데이터가 남던 문제를 고쳤다 (issue #21, #27, PR #28).

body가 남은 것은 `std::stringstream`을 `clear()`로 비우려 했기 때문이다. `clear()`는 오류 플래그만 지우고 내용은 그대로 둔다. `str("")`로 바꿔 해결했다.

### 2023.11 IO 멀티플렉싱
- `epoll`/`kqueue` 이벤트 루프와 `IOEvent` 인터페이스를 구현하고, `test/multiplex`에 예제 서버와 클라이언트를 추가했다 (issue #8, PR #11).
- 소켓이 닫히면 `Multiplex`가 해당 `IOEvent`를 삭제하도록 했다.

### 2023.09 저장소와 빌드 환경 구성
- 저장소를 설정하고 issue와 PR 템플릿을 추가했다 (issue #1).
- Pitchfork layout을 따라 Makefile 구조를 구성했다 (issue #3, PR #5).
