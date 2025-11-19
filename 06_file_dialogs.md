# 6장. 파일 입출력과 대화상자

## 6.1 파일 대화상자란?

파일 대화상자는 사용자가 파일을 열거나 저장할 때 사용하는 표준 창입니다. Qt에서는 `QFileDialog` 클래스를 통해 쉽게 구현할 수 있습니다.

- 파일 열기/저장, 폴더 선택 등 다양한 기능 제공

## 6.2 파일 열기/저장 대화상자 예제

아래 코드는 파일을 열고, 내용을 표시하는 간단한 예제입니다.

```python
from PySide6.QtWidgets import QApplication, QWidget, QVBoxLayout, QPushButton, QTextEdit, QFileDialog

app = QApplication([])
window = QWidget()
window.setWindowTitle('파일 열기 예제')
layout = QVBoxLayout()

text_edit = QTextEdit()
open_button = QPushButton('파일 열기')

# 파일 열기 동작
open_button.clicked.connect(lambda: open_file())

def open_file():
    file_path, _ = QFileDialog.getOpenFileName(window, '파일 선택', '', '텍스트 파일 (*.txt)')
    if file_path:
        with open(file_path, 'r', encoding='utf-8') as f:
            text_edit.setText(f.read())

layout.addWidget(open_button)
layout.addWidget(text_edit)
window.setLayout(layout)
window.show()
app.exec()
```

## 6.3 메시지 박스와 사용자 입력

- `QMessageBox`: 정보, 경고, 질문 등 다양한 메시지 창 제공
- `QInputDialog`: 사용자에게 값을 입력받는 창

### 예시: 메시지 박스
```python
from PySide6.QtWidgets import QApplication, QMessageBox

app = QApplication([])
msg = QMessageBox()
msg.setText('작업이 완료되었습니다!')
msg.exec()
```

### 예시: 입력 대화상자
```python
from PySide6.QtWidgets import QApplication, QInputDialog

app = QApplication([])
value, ok = QInputDialog.getText(None, '입력', '이름을 입력하세요:')
if ok:
    print('입력값:', value)
```

## 6.4 실습: 파일 저장 기능 추가

아래 코드를 참고해 파일 저장 버튼을 추가해보세요.

```python
save_button = QPushButton('파일 저장')
save_button.clicked.connect(lambda: save_file())

def save_file():
    file_path, _ = QFileDialog.getSaveFileName(window, '파일 저장', '', '텍스트 파일 (*.txt)')
    if file_path:
        with open(file_path, 'w', encoding='utf-8') as f:
            f.write(text_edit.toPlainText())
layout.addWidget(save_button)
```

## 6.5 요약 및 팁
- 파일 열기/저장, 메시지 박스, 입력 대화상자 등 실전 기능 익히기
- 실습을 통해 사용자와 상호작용하는 GUI 구현

---

다음 장에서는 프로젝트 구조화와 모듈화 방법을 배웁니다.
