# Shell Commands Lecture Note

## 기본 개념
- **Kernel**: OS의 핵심, 하드웨어 자원 제어  
- **Shell**: 사용자 ↔ Kernel 인터페이스 (bash, zsh 등)  
- **CLI (Command Line Interface)**  
  - 키보드 입력, 빠름, 자동화 가능  
  - 개발자 환경 필수  
- **GUI (Graphical User Interface)**  
  - 마우스 중심, 직관적  
  - 반복작업엔 비효율적  

---

## 터미널 실행
- **Linux/MacOS** → 앱에서 `Terminal` 검색 후 실행  
- **Windows** → [Git Bash 설치](https://git-scm.com/) 후 실행  

---

## 주요 Shell Commands

### 현재 위치 확인
```bash
pwd
현재 디렉토리 경로 출력

디렉토리 이동 & 목록 확인
bash
코드 복사
cd [directory]
ls [options]
cd : 디렉토리 이동

ls : 파일/디렉토리 목록 확인

Arguments

/ : 루트

. : 현재 디렉토리

.. : 상위 디렉토리

~ : 홈 디렉토리

/dir : 절대 경로

./dir : 상대 경로

Options

-l : 상세 정보 표시

-lh : 사람이 읽기 쉬운 단위 표시

화면 정리
bash
코드 복사
clear
파일 & 디렉토리 조작
bash
코드 복사
cp source target
mv source target
rm file
mkdir dirname
cp : 복사

mv : 이동/이름 변경

rm : 삭제 (주의: 영구 삭제)

mkdir : 새 디렉토리 생성

와일드카드
* : 모든 문자열 매칭

? : 한 글자 매칭

도움말
bash
코드 복사
help command
man command
help : 간단 설명

man : 매뉴얼 페이지

터미널 종료
bash
코드 복사
exit
꿀팁
Tab → 자동완성

↑ (up arrow) → 지난 명령어 불러오기
