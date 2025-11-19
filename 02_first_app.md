# 2장. 첫 번째 Qt 애플리케이션 만들기

## 2.1 기본 구조 이해하기

Qt for Python 애플리케이션은 크게 아래와 같은 구조로 이루어집니다:
- QApplication: 프로그램 전체의 이벤트 루프와 환경을 관리
- QWidget/QMainWindow: 실제로 화면에 표시되는 창(위젯)

## 2.2 코드 예제: Hello, Qt!

아래 코드를 `helloqt.py`로 저장 후 실행해보세요.

```python
from PySide6.QtWidgets import QApplication, QLabel

app = QApplication([])
label = QLabel('Hello, Qt for Python!')
label.show()
app.exec()
```

### 코드 설명
- `QApplication([])`: Qt 애플리케이션 객체 생성
- `QLabel(...)`: 텍스트를 표시하는 위젯 생성
- `label.show()`: 위젯을 화면에 표시
- `app.exec()`: 이벤트 루프 시작(프로그램이 종료될 때까지 대기)

## 2.3 주요 위젯 살펴보기

- QLabel: 텍스트 표시
- QPushButton: 버튼
- QLineEdit: 한 줄 입력창
- QMainWindow: 메뉴/상태바/중앙위젯을 포함하는 기본 창

## 2.4 실습: 버튼과 입력창 추가

아래 코드를 `simple_ui.py`로 저장 후 실행해보세요.

```python
from PySide6.QtWidgets import QApplication, QWidget, QVBoxLayout, QPushButton, QLineEdit

app = QApplication([])
window = QWidget()
window.setWindowTitle('간단한 UI')
layout = QVBoxLayout()

edit = QLineEdit()
button = QPushButton('클릭!')
layout.addWidget(edit)
layout.addWidget(button)
window.setLayout(layout)
window.show()
app.exec()
```

### 실습 결과
- 입력창과 버튼이 세로로 배치된 창이 나타납니다.

## 2.5 요약 및 팁
- Qt 애플리케이션의 기본 구조와 실행 원리 이해
- 주요 위젯을 직접 추가해보며 실습
- 앞으로 다양한 위젯과 레이아웃을 활용할 수 있음

---

다음 장에서는 위젯을 더 다양하게 배치하고, 레이아웃을 활용하는 방법을 배웁니다.
