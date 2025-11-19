# 7장. 프로젝트 구조와 모듈화

## 7.1 프로젝트 구조의 중요성

프로젝트가 커질수록 파일과 코드의 체계적인 관리가 필요합니다. 올바른 구조는 유지보수와 협업에 큰 도움이 됩니다.

- 파일 분리: 기능별로 파일을 나누어 관리
- 모듈화: 재사용성과 가독성 향상

## 7.2 기본 프로젝트 구조 예시

```
qtforpython-app/
├── main.py
├── ui/
│   └── mainwindow.ui
├── widgets/
│   └── custom_widget.py
├── resources/
│   └── images/
└── README.md
```
- `main.py`: 프로그램 진입점
- `ui/`: Designer로 만든 .ui 파일 저장
- `widgets/`: 직접 만든 위젯/클래스
- `resources/`: 이미지, 아이콘 등 리소스

## 7.3 모듈화와 import

여러 파일로 코드를 분리한 뒤, 필요한 부분을 import해서 사용합니다.

### 예시: custom_widget.py
```python
from PySide6.QtWidgets import QWidget, QLabel, QVBoxLayout

class CustomWidget(QWidget):
    def __init__(self):
        super().__init__()
        layout = QVBoxLayout()
        label = QLabel('커스텀 위젯')
        layout.addWidget(label)
        self.setLayout(layout)
```

### main.py에서 import
```python
from widgets.custom_widget import CustomWidget

widget = CustomWidget()
widget.show()
```

## 7.4 실습: 여러 파일로 나누어 관리하기

1. `main.py`, `widgets/custom_widget.py` 파일 생성
2. 각 파일에 예제 코드 작성 후 import해서 실행

## 7.5 프로젝트 관리 팁
- 기능별로 폴더/파일 분리
- 파일명, 클래스명, 함수명 일관성 유지
- README.md에 프로젝트 설명 추가

## 7.6 요약
- 프로젝트 구조화와 모듈화의 필요성 이해
- 실습을 통해 여러 파일로 나누어 관리하는 방법 익히기

---

다음 장에서는 실전 예제(계산기, TODO 리스트 등)를 만들어봅니다.
