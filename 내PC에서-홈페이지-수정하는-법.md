# 내PC에서 서비스 홈페이지 수정하기
## 사전준비사항1: Ruby 설치(Windows 기준. Mac은 이미 깔려있음)
- Ruby: http://rubyinstaller.org/downloads/ 에서 다운받아 설치
 - 현재기준 버전 2.2.3
- Ruby SDK: 같은 위치에서 다운받아 설치
 - "DevKit-mingw64-64-4.7.2-20130224-1432-sfx.exe"라고 돼있는 파일
 - 자동풀림 압축파일이므로, 위 Ruby를 설치한 디렉토리에 풀면 됨
 - 압축 푼 뒤에 아래 명령어 실행해줘야 함 (https://github.com/oneclick/rubyinstaller/wiki/Development-Kit 참조)
  - ruby dk.rb init
  - ruby dk.rb install

## 사전준비사항2: [Jekyll](http://jekyllrb.com/) 설치
- Ruby 언어로 만들어진 홈페이지 생성기
- Github Pages의 backend로 사용됨
- 설치방법
  - gem install jekyll

## 홈페이지 수정하기
- jekyll b
- jekyll s --watch
- 브라우저에서 http://localhost:4000

## 수정한 홈페이지를 서버에 올리기
- GitHub Desktop을 이용해서 sync