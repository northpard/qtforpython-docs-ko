# 8장. 실전 예제: 계산기와 TODO 리스트 앱 만들기

## 8.1 실전 예제의 목적

지금까지 배운 Qt for Python의 핵심 기능을 활용해, 실제로 동작하는 간단한 앱을 만들어봅니다.

---

## 8.2 예제 1: 간단한 계산기 만들기

### 기능
- 두 숫자를 입력받아 덧셈 결과를 표시

### 코드 예시
```python
from PySide6.QtWidgets import QApplication, QWidget, QVBoxLayout, QLineEdit, QPushButton, QLabel

app = QApplication([])
window = QWidget()
window.setWindowTitle('계산기')
layout = QVBoxLayout()

edit1 = QLineEdit()
edit2 = QLineEdit()
button = QPushButton('더하기')
result_label = QLabel('결과: ')

layout.addWidget(edit1)
layout.addWidget(edit2)
layout.addWidget(button)
layout.addWidget(result_label)
window.setLayout(layout)

# 버튼 클릭 시 덧셈 수행
button.clicked.connect(lambda: result_label.setText(f'결과: {int(edit1.text()) + int(edit2.text())}'))

window.show()
app.exec()
```

### 실습 팁
- 입력값 검증(숫자만 입력) 추가해보기
- 빼기/곱하기/나누기 기능 확장

---

## 8.3 예제 2: TODO 리스트 앱 만들기

### 기능
- 할 일을 입력하고, 리스트에 추가/삭제

### 코드 예시
```python
from PySide6.QtWidgets import QApplication, QWidget, QVBoxLayout, QLineEdit, QPushButton, QListWidget, QMessageBox

app = QApplication([])
window = QWidget()
window.setWindowTitle('TODO 리스트')
layout = QVBoxLayout()

edit = QLineEdit()
add_button = QPushButton('추가')
list_widget = QListWidget()
delete_button = QPushButton('삭제')

layout.addWidget(edit)
layout.addWidget(add_button)
layout.addWidget(list_widget)
layout.addWidget(delete_button)
window.setLayout(layout)

# 할 일 추가
add_button.clicked.connect(lambda: list_widget.addItem(edit.text()) if edit.text() else None)
# 선택된 항목 삭제
delete_button.clicked.connect(lambda: list_widget.takeItem(list_widget.currentRow()) if list_widget.currentRow() >= 0 else QMessageBox.information(window, '알림', '삭제할 항목을 선택하세요'))

window.show()
app.exec()
```

### 실습 팁
- 항목 더블클릭 시 수정 기능 추가
- 리스트 저장/불러오기 기능 확장

---

## 8.4 요약 및 확장
- 실전 예제를 통해 Qt for Python의 핵심 기능을 종합적으로 익힘
- 다양한 기능을 직접 추가/수정하며 실습

다음 장에서는 추가 학습 자료와 자주 쓰는 팁을 정리합니다.
