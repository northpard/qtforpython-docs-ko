# 9장. 추가 학습 자료 및 자주 쓰는 팁

## 9.1 공식 문서와 참고 자료

- [Qt for Python 공식 문서](https://doc.qt.io/qtforpython-6/index.html)
- [PySide6 API 문서](https://doc.qt.io/qtforpython-6/PySide6/index.html)
- [Qt Designer 사용법](https://doc.qt.io/qt-6/qtdesigner-manual.html)
- GitHub, Stack Overflow 등 커뮤니티 활용

## 9.2 자주 쓰는 위젯/메서드 정리

- QLabel: 텍스트/이미지 표시
- QPushButton: 버튼 클릭 이벤트
- QLineEdit: 입력값 읽기/설정
- QTextEdit: 여러 줄 입력
- QListWidget: 리스트 항목 추가/삭제
- QFileDialog: 파일 열기/저장
- QMessageBox: 정보/경고/질문 메시지

## 9.3 실전 개발 팁

- 가상환경 사용으로 프로젝트별 패키지 관리
- Designer로 UI 설계 후 코드 연동
- 시그널/슬롯을 활용한 위젯 간 상호작용
- 프로젝트 구조화로 유지보수성 향상
- 예외 처리(try/except)로 오류 방지

## 9.4 자주 발생하는 문제와 해결법

- UI가 안 뜨는 경우: `app.exec()` 호출 확인
- 시그널 연결이 안 될 때: connect 문법, 함수 인자 확인
- 한글 입력/출력 문제: 파일 인코딩(utf-8) 사용
- Designer에서 만든 .ui 파일 경로 확인

## 9.5 추가 학습을 위한 실습 아이디어

- 이미지 뷰어 만들기
- 간단한 메모장 앱
- 데이터 시각화(차트, 그래프)
- 여러 창/다이얼로그 관리

## 9.6 요약
- 공식 문서와 커뮤니티 자료 적극 활용
- 자주 쓰는 위젯/메서드, 실전 팁 정리
- 실습을 통해 다양한 기능을 직접 구현해보기

---

이로써 Qt for Python 입문 핵심 강의가 마무리됩니다. 실습과 프로젝트를 통해 더욱 깊이 있는 GUI 개발자로 성장하세요!
