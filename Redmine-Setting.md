
**## 1. SSL certificate connection error**
***

   bundle install 실행 시 접속을 못하는 에러 발생 (3번 시도 후 error 출력)
   
   이럴 경우 

   $gem instatll bundler 실행 후

   다시 bundle install 실행



**## 2. Redmine plugin 설치 명령어**
***

    `redmine wiki : http://www.redmine.org/projects/redmine/wiki/Plugins`



**## 3. Redmine Plugin 을 이용한 Slack 연동**
***

   1) git 플러그인 이용하여 다운로드

      `git clone https://github.com/sciyoshi/redmine-slack.git redmine_slack `

   2) 플러그인 명칭은 redmine_slack 이어야 함 (redmine 이 plugin 찾는 방식)

   3) bitnami 의 경우 C:\Bitnami\redmine-2.5.2\apps\redmine\htdocs\plugins 로 복사

   4) bitnami stack tools 를 이용하여 명령 프롬프트 창 실행

   5) bundle exec rake redmine:plugins:migrate RAILS_ENV=production 실행 (2.X 버전 이상)