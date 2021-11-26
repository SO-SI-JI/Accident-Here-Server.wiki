### PM2 설치

    npm install pm2 -g

### 서버 시작

    cd [디렉터리 명]
    pm2 start bin/www

### 서비스로 등록

    pm2 startup


    pm2 save

### PM2 사용법

#### 현재 실행 중인 프로세스 확인

    pm2 ls

실제 운용 환경에서는 www 하나만 표시되어야 한다.

#### 웹서버 중단

    pm2 stop www

#### 웹서버 재시작

소스 코드를 수정하는 등 서버를 재시작해야 할 때,

    pm2 restart www

#### 웹서버 프로세스 모니터링

    pm2 monitor www

#### 웹서버 로그 확인

pm2 모니터링 콘솔을 사용하여 프로세스 상태와 로그를 확인할 수 있다.

    pm2 monit

로그만 확인하고 싶을 때는 다음 명령을 사용한다.

    pm2 log www
