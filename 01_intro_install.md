# 1장. Qt for Python(Pyside6) 소개 및 설치

## 1.1 Qt for Python(Pyside6)란?

Qt for Python은 강력한 GUI 프레임워크인 Qt를 파이썬에서 사용할 수 있도록 만든 라이브러리입니다. PySide6는 Qt for Python의 공식 구현체로, 다양한 운영체제에서 동작하며, 데스크탑/임베디드 GUI를 쉽고 빠르게 개발할 수 있습니다.

- C++ 기반 Qt의 모든 기능을 파이썬에서 사용 가능
- 크로스 플랫폼(Windows, macOS, Linux)
- 다양한 위젯, 레이아웃, 이벤트 시스템 제공

## 1.2 왜 Qt for Python을 사용할까?

- 파이썬의 쉬운 문법과 Qt의 강력한 UI 기능 결합
- 빠른 프로토타이핑 및 실전 앱 개발 가능
- 오픈소스 및 상용 라이선스 지원

## 1.3 개발 환경 준비

### 1.3.1 파이썬 설치

- 공식 사이트(https://python.org)에서 최신 버전 설치
- Linux/Mac: 대부분 기본 설치됨
- Windows: 설치 후 PATH 환경변수 등록 필요

### 1.3.2 가상환경 만들기

가상환경은 프로젝트별로 독립적인 파이썬 패키지 관리가 가능합니다.

```bash
python3 -m venv ~/venv/PyQt_venv
source ~/venv/PyQt_venv/bin/activate
```

### 1.3.3 PySide6 설치

가상환경 활성화 후 아래 명령으로 설치합니다.

```bash
pip install PySide6
```

설치가 완료되면 아래 명령으로 정상 설치 확인:

```bash
python -c "import PySide6; print(PySide6.__version__)"
```

## 1.4 첫 번째 Qt 애플리케이션 실행

아래 코드를 `helloqt.py`로 저장 후 실행해보세요.

```python
from PySide6.QtWidgets import QApplication, QLabel

app = QApplication([])
label = QLabel('Hello, Qt for Python!')
label.show()
app.exec()
```

실행 결과: "Hello, Qt for Python!"라는 창이 뜨면 성공입니다.

## 1.5 요약 및 실습

- Qt for Python의 개념과 장점 이해
- 가상환경 및 PySide6 설치 실습
- 첫 GUI 프로그램 실행

---

이 장을 마치면, Qt for Python 개발을 위한 기본 환경이 준비됩니다. 다음 장에서는 다양한 위젯과 레이아웃을 배워봅니다.
