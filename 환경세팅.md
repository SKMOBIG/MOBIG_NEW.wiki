# 환경설정(c9기준)  
1. blank 프로젝트 생성 & clone from github 입력 : https://github.com/SKMOBIG/MOBIG.git    
  
  
2. c9 console에서 실행
* npm install
  
  
3. nodemon 설치(옵션)
* npm install -g nodemon
(nodemon 설치후에는 nodemon 명령으로 서버실행 가능하고 소스변경사항이 자동으로 reload 되어 편리)
  
  
# git 사용
1. 로컬 git 세팅  
* git config --global user.name "[github name]"
* git config --global user.email "[github email]"
* git init
  
  
2. 원격 git 연결  
* git remote add origin git@github.com:[github url]  
  (새로만든 repository: git@github.com:SKMOBIG/MOBIG_NEW.git)   
    : remote를 origin 이름으로 등록
* git remote -v  
    : remote 확인가능
* git remote rm origin  
    : remote 제거
  
  
3. 소스커밋
* git add .  
    : 현재 경로의 파일을 모두 로컬깃에 등록  
* git commit -m "[comment]"   
    : 로컬git에 커밋  
* git status  
    : git 상태확인    
* git pull origin master  
    : 원격 git소스를 로컬로 당겨옴  
* git push -u origin master  
    : 로컬 git소스를 원격에 올림  
  
  
# UI
1. Bootstrap // 기본구조 만들때 pingendo 툴을 사용해서 부트스트랩으로 구성
    : http://bootswatch.com
   
   
2. semantic UI // 버튼, 드롭다운 등 사용하기 좋은 컴포넌트들 이쁨
    : https://semantic-ui.com/
