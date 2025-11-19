# 5장. Qt Designer 활용과 .ui 파일 연동

## 5.1 Qt Designer란?

Qt Designer는 GUI를 시각적으로 설계할 수 있는 툴입니다. 드래그 앤 드롭으로 위젯을 배치하고, 속성을 쉽게 설정할 수 있습니다.

- 복잡한 UI도 빠르게 설계 가능
- .ui 파일(XML 형식)로 저장
- 파이썬 코드에서 .ui 파일을 불러와 실행 가능

## 5.2 Qt Designer 설치 및 실행

- Linux: `sudo apt install qttools5-dev-tools` 후 `designer` 명령 실행
- Windows/Mac: Qt 공식 사이트에서 설치

## 5.3 .ui 파일 만들기

1. Designer에서 새 프로젝트 생성
2. 위젯 배치(버튼, 입력창 등)
3. 파일 > 저장(.ui 파일로 저장)

## 5.4 .ui 파일을 파이썬에서 사용하기

PySide6의 `QUiLoader` 또는 `loadUiType`을 사용해 .ui 파일을 불러올 수 있습니다.

### 예시: .ui 파일 불러오기
```python
from PySide6.QtWidgets import QApplication
from PySide6.QtUiTools import QUiLoader

app = QApplication([])
loader = QUiLoader()
window = loader.load('HelloQt.ui')
window.show()
app.exec()
```

- `HelloQt.ui`는 Designer에서 만든 UI 파일
- 위 코드를 실행하면 .ui에 정의된 창이 그대로 나타남

## 5.5 실습: Designer로 UI 만들고 실행하기

1. Designer에서 버튼, 입력창 등 배치 후 `MyApp.ui`로 저장
2. 아래 코드로 실행

```python
from PySide6.QtWidgets import QApplication
from PySide6.QtUiTools import QUiLoader

app = QApplication([])
loader = QUiLoader()
window = loader.load('MyApp.ui')
window.show()
app.exec()
```

## 5.6 .ui 파일을 파이썬 코드로 변환하기

`pyside6-uic` 명령을 사용하면 .ui 파일을 파이썬 코드로 변환할 수 있습니다.

```bash
pyside6-uic MyApp.ui -o myapp_ui.py
```
- 변환된 파이썬 파일을 import해서 직접 사용 가능

## 5.7 요약 및 팁
- Qt Designer로 UI를 빠르게 설계하고 .ui 파일로 저장
- .ui 파일을 파이썬에서 불러와 실행하거나, 코드로 변환해 사용 가능
- 실습을 통해 시각적 UI 설계와 코드 연동을 모두 경험

---

다음 장에서는 파일 입출력, 대화상자 등 실전 기능을 배웁니다.
