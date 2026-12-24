# KoyomiTube

<img src="icon.png" width="96" alt="KoyomiTube">

Android 8.0 이상에서 사용하는 YouTube 웹 플레이어입니다. 재생 화면을 아래로 쓸어내리면 오른쪽 아래에 미니 플레이어가 표시됩니다. 확대 버튼은 가로 전체화면으로 전환합니다.

## 설치

[**최신 APK 다운로드**](https://github.com/Kwangshin-Roh/KoyomiTube/releases/latest/download/KoyomiTube.apk) · [버전 정보와 소스](https://github.com/Kwangshin-Roh/KoyomiTube/releases/latest)

`KoyomiTube.apk`를 내려받아 설치하세요. 이전 Floe와 앱 ID가 같습니다. 테스트 서명된 개인용 배포본입니다.

새 버전을 배포할 때는 최신 릴리스에 `KoyomiTube.apk`라는 이름으로 설치 파일을 첨부해야 위 다운로드 주소가 유지됩니다.

## 빌드

Windows PowerShell 7에서 Android SDK Platform 37.0, Build Tools 36.0.0, JDK를 준비하고 해당 버전의 `KoyomiTube-버전-source.zip`을 풀어 그 폴더에서 아래 명령을 실행합니다.

~~~powershell
./build.ps1
~~~

결과 파일은 build/Floe.apk입니다. 첫 빌드에서 새 테스트 키가 생성되므로 이 빌드로 기존 배포본을 덮어쓰려면 원래 서명 키가 필요합니다. 서명 키는 저장소에 포함하지 않습니다.

YouTube 웹페이지가 변경되면 일부 기능이나 광고 필터가 동작하지 않을 수 있습니다.
