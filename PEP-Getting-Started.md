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
>  rufus를 사용하여 SD카드에 os를 설치한다. 설정은 아래의 그림을 따른다.  
> <kbd>![rufus](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/PEP%20Wiki/use%20rufus.PNG?raw=true)  

>  SD카드에 설치가 완료되면 아래의 그림과 같은 상태가 된다. (용량이 작다고 실패한것은 아님)
> <kbd>![ImageComplte](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/PEP%20Wiki/image%20complete.PNG?raw=true)  

> * [rufus download](https://rufus.akeo.ie/)  
> * [win32diskimager download](https://sourceforge.net/projects/win32diskimager/)
> * [라즈베리기본설정](http://kkokkal.tistory.com/1288) : 라즈베리 기본설정에 대한 블로그

***

#### 1-2. 외부 접속을 위한 라즈베리파이 환경 설정
> 1. SSH 접속 설정  
> 터미널에서 **sudo raspi-config** 명령어를 입력하여 라즈베리파이 설정화면으로 이동  
> 외부 터미널 접속을 위한 SSH 설정 및 원격 화면제어를 위해 VNC 설을 Enable로 설정  
> <kbd>![SSHVNC](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/PEP%20Wiki/sshvncsetting.png?raw=true)
> 2. IP 확인 및 설정  
> ip 확인 - 터미널에서 ifconfig 명령어 입력으로 확인  
> 외부접속을 위해 고정ip로 설정하는 것을 추천  
> *[고정ip설정](http://www.rasplay.org/?p=1516) - 고정ip설정 블로그 글
> 3. PUTTY 접속  
> PUTT실행 후 port80 ip를 입력후 접속 - 별도의 변경이 없었다면 **ID : pi / Password : raspberry**  
> *[PUTTY접속](http://blog.naver.com/elepartsblog/221046153806)  
> 4. Windows 원격접속  
> 원격제어를 위해서는 realvnc 프로그램을 삭제해야 사용이 가능 - **sudo apt-get purge realvnc-vnc-server** 후 y눌려서 삭제  
> **sudo apt-get update** 후 **sudo apt-get instal xrdp**  
> Window에서 접속하는 과정 (시작메뉴에서 원격으로 검색만 해도 결과에 나옴)  
> <kbd>![remote](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/PEP%20Wiki/window%20remote.PNG?raw=true)  

> <kbd>![remote1](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/PEP%20Wiki/remote1.PNG?raw=true)  

> <kbd>![remote2](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/PEP%20Wiki/remote2.PNG?raw=true)  

> <kbd>![remote3](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/PEP%20Wiki/remote3.PNG?raw=true)  

> * [설정 블로그 글](http://blog.naver.com/PostView.nhn?blogId=elepartsblog&logNo=221048055360&parentCategoryNo=&categoryNo=34&viewDate=&isShowPopularPosts=false&from=postView)  

> vnc 설정이 막혀서 다른 경로의 방법으로 다시 vnc 연결
> 1. x11vnc 설치
> 라즈베리파이에 x11vnc 패키지를 설치 (SSH접속으로 가능)
> 명령어 : sudo apt-get install x11vnc xinetd
> 2. 해상도 변경
> /boot/config.txt 파일에서 해상도 변경 가능
> \# uncomment to force a console size. By default it will be display's size minus
> \# overscan.
> \#framebuffer_width=1280
> \#framebuffer_height=720
> 3. 설정 적용 재부팅
> 명령어 : sudo reboot
> 4. vnc 연결 비밀번호 설정
> 명령어 x11vnc -storepasswd
> 5. VNC Server x11vnc 실행
> 명령어 : x11vnc -display 0: -auth ~/.Xauthority -usepw
> 6. REALVNC 윈도우에 설치
> 경로 : https://www.realvnc.com/download/viewer/
> [설정 블로그 글](http://webnautes.tistory.com/549)

***

#### 1-3. 웹서버 구축 APACHE + MySQL + PHP)
> 권한 설정 귀찮으니 터미널에서 sudo su 슈퍼유저로 진행
> 1. 아파치 서버 설치  
>    **apt-get install apache2** 설치 후 http://localhost 로 실행되는지 확인  
> 2. MySQL 설치  
>    **apt-get install mysql-server mysql-client**  
> 3. PHP 설치  
>    **apt-get install php5-common php5 libapache2-mod-php5** / **apt-get install phpmyadmin**  
>    phpinfo 와 phpmyadmin 확인 **sudo vim/var/www/phpinfo.php** 로 php의 정보 확인 가능  
>    (아파치 서버는 var/www/ 경로 아래에 파일을 저장해야한다)
> <kbd>![phpinfocode](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/PEP%20Wiki/phpinfocode.png?raw=true)  

> <kbd>![phpinfo](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/PEP%20Wiki/phpinfo.png?raw=true)   

> <kbd>![phpmyadmin](https://github.com/SELab-IoT/IoT-Documents/blob/master/Wiki%20Resource/PEP%20Wiki/phpmyadmin.png?raw=true)  

>*[서버환경설정](http://www.rasplay.org/?p=72
***

#### 1-4. 디바이스 조정을 위한 GPIO 설정 (추후 업데이트)
>
