## PEP개발 환경설정
#### 아두이노를 대신 라즈베리파이를 사용 이유
> 1. 아두이노의 낮은 사양  
> 2. 아두이노는 디바이스의 설정 혹은 정보를 저장할 메모리가 없다  
> 3. 아두이노는 네트워크 사용을 위해 별도의 킷 구매 필요 - 라즈베리파이3 은 유무선 및 블루투스 기본 탑재  
### 1. 라즈베리파이 환경설정
#### 1-1. 라즈베리파이 OS설치 및 기본 환경 구축
> 1. 라즈베리파이의 디스크로 사용할 MicroSD Card(이하 SD카드) 필요  
> 2. 라즈베리파이의 OS인 라즈비안OS 다운로드  
> * [라즈비안OS download](http://www.raspberrypi.org/downloads/raspbian)  
> 3. SD카드에 OS이미지를 씌울 rufus 혹은 win32diskimager 다운로드(다른 프로그램 사용해도 무방함)  
> ![ImageComplte](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/PEP%20Wiki/image%20complete.PNG?raw=true)
> * [rufus download](https://rufus.akeo.ie/)  
> * [win32diskimager download](https://sourceforge.net/projects/win32diskimager/)

***

#### 1-2. 외부 접속을 위한 라즈베리파이 환경 설정
> 1. SSH 접속 설정  
> 2. IP 설정  
> 3. PUTTY 접속
> 4. Windows 원격접속 환경 설정

***

#### 1-3. 웹서버 구축 APACHE + MySQL + PHP)
> 권한 설정 귀찮으니 터미널에서 sudo su 슈퍼유저로 진행
> 1. 아파치 서버 설치  
>    apt-get install apache2 설치 후 http://localhost 로 실행되는지 확인
> 2. MySQL 설치
>    apt-get install mysql-server mysql-client  
> 3. PHP 설치  
>    apt-get install php5-common php5 libapache2-mod-php5  
>    apt-get install phpmyadmin

***

#### 1-4. 디바이스 조정을 위한 GPIO 설정 (추후 업데이트)
>
