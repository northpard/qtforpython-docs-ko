# 3장. 주요 위젯과 레이아웃

## 3.1 주요 위젯 소개

Qt for Python에서는 다양한 위젯을 제공합니다. 자주 쓰는 기본 위젯은 다음과 같습니다:

- QLabel: 텍스트 또는 이미지 표시
- QPushButton: 버튼
- QLineEdit: 한 줄 입력창
- QTextEdit: 여러 줄 입력창
- QCheckBox: 체크박스
- QRadioButton: 라디오 버튼
- QComboBox: 드롭다운 목록

## 3.2 레이아웃 관리

여러 위젯을 보기 좋게 배치하려면 레이아웃을 사용해야 합니다.

- QVBoxLayout: 위젯을 세로로 배치
- QHBoxLayout: 위젯을 가로로 배치
- QGridLayout: 격자(행/열) 형태로 배치

### 예시: 세로/가로 레이아웃
```python
from PySide6.QtWidgets import QApplication, QWidget, QVBoxLayout, QHBoxLayout, QLabel, QPushButton

app = QApplication([])
window = QWidget()
window.setWindowTitle('레이아웃 예제')

v_layout = QVBoxLayout()
h_layout = QHBoxLayout()

label = QLabel('아래 버튼을 눌러보세요')
button1 = QPushButton('버튼1')
button2 = QPushButton('버튼2')

h_layout.addWidget(button1)
h_layout.addWidget(button2)
v_layout.addWidget(label)
v_layout.addLayout(h_layout)
window.setLayout(v_layout)
window.show()
app.exec()
```

## 3.3 실습: 다양한 위젯 배치하기

아래 코드를 `widgets_layout.py`로 저장 후 실행해보세요.

```python
from PySide6.QtWidgets import QApplication, QWidget, QVBoxLayout, QLineEdit, QPushButton, QCheckBox, QComboBox

app = QApplication([])
window = QWidget()
window.setWindowTitle('위젯과 레이아웃 실습')
layout = QVBoxLayout()

edit = QLineEdit('텍스트 입력')
button = QPushButton('확인')
checkbox = QCheckBox('동의합니다')
combo = QComboBox()
combo.addItems(['선택1', '선택2', '선택3'])

layout.addWidget(edit)
layout.addWidget(button)
layout.addWidget(checkbox)
layout.addWidget(combo)
window.setLayout(layout)
window.show()
app.exec()
```

### 실습 결과
- 입력창, 버튼, 체크박스, 콤보박스가 세로로 배치된 창이 나타납니다.

## 3.4 요약 및 팁
- 다양한 위젯을 직접 배치하며 실습
- 레이아웃을 활용해 보기 좋은 UI 구성
- 위젯의 속성/메서드 활용법 익히기

---

다음 장에서는 위젯 간 상호작용(시그널/슬롯)을 배웁니다.
