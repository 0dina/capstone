# Smart Window — Capstone Prototype

웹 화면과 창문 제어 API를 실험한 캡스톤 프로토타입입니다. Node.js/MySQL 서버와 별도의 Flask 예제를 포함합니다.

## 파일 안내

| 파일 | 역할 |
| --- | --- |
| [server.js](server.js) | 기본 Express 서버와 MySQL 조회·창문 제어 API |
| [serv.js](serv.js) | 별도 서버 실험본 |
| [flask_server.py](flask_server.py) | Flask 기반 창문 제어 예제 |
| [index.html](index.html), [index.css](index.css), [index.js](index.js) | 웹 화면 |
| [package.json](package.json) | Node.js 의존성과 실행 명령 |

## 실행 준비

기본 서버는 MySQL 연결이 준비되어 있어야 시작됩니다. `server.js`의 연결 설정과 필요한 테이블을 현재 환경에 맞춘 뒤 실행합니다.

```sh
npm ci
npm start
```

기본 API 포트는 `8080`입니다. `server.js`는 정적 웹 파일을 제공하지 않으므로 화면을 보려면 별도 정적 서버를 사용하고 API 주소를 확인하세요.

Flask 예제는 이름 충돌을 피하도록 기존 `flask.py`에서 `flask_server.py`로 이름을 바꿨습니다.

```sh
python -m pip install Flask
python flask_server.py
```

창문 제어 경로는 두 서버 모두 외부 `motorcontrol.py`를 호출합니다. 이 파일과 실제 모터 하드웨어는 저장소에 없으므로 제어 기능을 사용하기 전에 준비해야 합니다. `serv.js`는 별도 실험본이며 기본 실행 명령의 대상이 아닙니다.
