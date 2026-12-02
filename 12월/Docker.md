# Docker 오류
  - ## 설치할 때 오류
    -  Docker를 설치할 때 발생하는 문제는 대부분
      1. wsl 미설치
      2. Windows Virtual Machine 비활성화
      3. 기존에 깔았던 Docker 파일 때문

  - ## 1. WSL 미설치
    - Docker는 wsl이 설치되어있지 않아도 wsl 2로 따로 설치가 됩니다.
    - 하지만 설치 중에 Unexpected WSL error이라는 오류가 발생하면
    - 제어판 -> 프로그램 -> 프로그램 및 기능 -> 왼쪽 메뉴에 Windows 기능에 들어가서 아래 기능들을 켜놓으면 된다.
      1. Linux용 Windows 하위 시스템
      2. Windows 하이퍼바이저 플랫폼
      3. 가상 머신 플랫폼
      (2026-12-01 기준)

https://dnjfdlfdlr.tistory.com/111 그냥 이거보면 될듯


### 이미지(Image)
  - 애플리케이션을 실행하는 데 필요한 코드, 런타임, 시스템 도구, 라이브러리 등을 포함한 읽기 전용 템플릿

### 컨테이너(Container)
  - 이미지를 실행한 상태로, 격리된 공간에서 독립적으로 동작하는 프로세스입니다. 하나의 이미지로 여러 개의 컨테이너 생성 가능

