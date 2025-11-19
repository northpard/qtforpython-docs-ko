# 4장. 시그널과 슬롯

## 4.1 시그널/슬롯이란?

Qt의 핵심 기능 중 하나는 "시그널과 슬롯"입니다. 시그널은 이벤트(예: 버튼 클릭)가 발생했을 때 자동으로 발생하는 신호이고, 슬롯은 그 신호를 받아 실행되는 함수(메서드)입니다.

- 시그널: 위젯에서 발생하는 이벤트(클릭, 값 변경 등)
- 슬롯: 시그널이 연결된 함수(동작)
- 연결: `위젯.시그널.connect(슬롯)`

## 4.2 기본 사용법

아래 코드는 버튼 클릭 시 텍스트가 바뀌는 예제입니다.

```python
from PySide6.QtWidgets import QApplication, QWidget, QVBoxLayout, QPushButton, QLabel

app = QApplication([])
window = QWidget()
window.setWindowTitle('시그널/슬롯 예제')
layout = QVBoxLayout()

label = QLabel('아직 클릭하지 않았어요')
button = QPushButton('클릭!')

# 시그널과 슬롯 연결
button.clicked.connect(lambda: label.setText('버튼이 클릭되었습니다!'))

layout.addWidget(label)
layout.addWidget(button)
window.setLayout(layout)
window.show()
app.exec()
```

### 코드 설명
- `button.clicked.connect(...)`: 버튼 클릭 시 실행할 동작(슬롯) 연결
- `lambda: label.setText(...)`: 라벨의 텍스트를 변경하는 함수

## 4.3 다양한 시그널/슬롯 활용

- QLineEdit의 `textChanged` 시그널: 입력값이 바뀔 때마다 동작
- QCheckBox의 `stateChanged` 시그널: 체크 상태가 바뀔 때 동작

### 예시: 입력값 실시간 반영
```python
from PySide6.QtWidgets import QApplication, QWidget, QVBoxLayout, QLineEdit, QLabel

app = QApplication([])
window = QWidget()
window.setWindowTitle('실시간 입력 반영')
layout = QVBoxLayout()

edit = QLineEdit()
label = QLabel('입력값: ')

edit.textChanged.connect(lambda text: label.setText(f'입력값: {text}'))

layout.addWidget(edit)
layout.addWidget(label)
window.setLayout(layout)
window.show()
app.exec()
```

## 4.4 실습: 여러 위젯 연결하기

- 버튼 클릭, 입력값 변경, 체크박스 상태 변화 등 다양한 시그널/슬롯 실습
- 직접 코드를 수정하며 동작 확인

## 4.5 요약 및 팁
- 시그널/슬롯은 위젯 간 상호작용의 핵심
- 다양한 이벤트에 맞춰 동작을 연결할 수 있음
- 람다, 함수, 클래스 메서드 등 다양한 방식으로 슬롯 작성 가능

---

다음 장에서는 Qt Designer를 활용한 UI 제작과 .ui 파일 연동 방법을 배웁니다.
