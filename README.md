# GameDev

Unity로 진행하는 게임 개발 실습 프로젝트입니다.

## 프로젝트 열기

1. Unity Hub에서 Unity Editor **6000.3.14f1**을 설치합니다.
2. 저장소를 내려받은 뒤 Unity Hub의 프로젝트 추가 기능으로 저장소 루트 폴더를 선택합니다.
3. 프로젝트를 열고 패키지 설치와 에셋 임포트가 끝날 때까지 기다립니다.
4. `Assets/Scenes/SampleScene.unity`를 열고 Play 버튼으로 실행합니다.

에디터 버전은 `ProjectSettings/ProjectVersion.txt`, 패키지 목록은 `Packages/manifest.json`에서 확인할 수 있습니다.

## 변경 사항 저장

- `Assets`의 에셋을 추가하거나 이동할 때는 연결된 `.meta` 파일도 함께 커밋합니다.
- `Packages`와 `ProjectSettings`의 설정 변경도 함께 확인합니다.
- 자동 생성되는 `Library`, `Temp`, `Logs`, `UserSettings` 폴더는 `.gitignore` 규칙으로 제외됩니다.
