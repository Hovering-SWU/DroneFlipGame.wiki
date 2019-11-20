# Mysql 설치 및 PHP와 연동
`sudo apt update && sudo apt upgrade` 패키지 목록 업데이트 & 업그레이드<br>
`sudo apt install mysql-server` Mysql 서버 설치<br>
`sudo apt install php-mysql` php-mysql 패키지 설치<br>

### PHP, Apache 오류 확인
* php 코드 맨 윗줄에 아래 코드를 추가한다. 웹페이지상에 오류메시지가 출력된다.
```
error_reporting(E_ALL);
ini_set("display_errors", 1);
```
* `tail -f /var/log/apache2/error.log` 를 사용하면 터미널에서 실시간으로 에러 로그를 확인할 수 있다.<br>

### call to undefined function mysqli_connect()
PHP 코드에서 Mysql에 접근하려고 할 때 `call to undefined function mysqli_connect()` 등등의 오류가 난다면
`php.ini` 파일을 찾아 `extension=php_mysqli.dll` `extension=php_mysql.dll` `extension=mysqli.so` 등등을 추가한다. 그래도 오류가 난다면 `php.ini` 파일에서 `extension_dir` 를 찾아 해당 경로에 위의 파일들이 존재하는지 확인한다. 없으면 그냥 다시 설치하는 방법을 추천함..

# 타이머
버튼을 누르면 1초 간격으로 msg_time()함수를 호출하여 타이머 출력<br>
`<button class="start button" onClick="tid=setInterval('msg_time()',1000)">시작</button>`<br>
```
var SetTime = 10; //10초 설정
function msg_time() {
   m = (SetTime % 60); //남은 시간
   var msg = m;
   document.getElementById("sec").innerHTML = msg; //id="sec"인곳에 msg를 뿌려줌(m(초))
					
   SetTime--; //-1초
			
   if (SetTime < 0) { //타이머 종료
      clearInterval(tid); //타이머 해제
      msg = "종료";
      document.getElementById("sec").innerHTML = msg; //id="sec"인곳에 msg를 뿌려줌(종료)
   }
}
```

# Mysql 설정
`create database game_data;` 데이터베이스 생성<br>
`use game_data` 데이터베이스 선택<br><br>

웹서버 등 외부에서 root 권한으로 mysql에 접속하는 것은 좋은 방법이 아니기 때문에 사용자를 추가한다<br>
`create user '사용자이름'@'%' identified by '비밀번호';` 로컬접속만 허용하려면 localhost, 혹은 특정 IP에서만 사용 가능하게 하려면 해당 IP를 입력, %로 지정하면 어디에서나 접근 가능<br><br>

`grant all privileges on game_data.* to '사용자이름'@'%';` 사용자에게 game_data 데이터베이스의 모든 테이블에 대한 모든 권한 부여 ( \*.* -> 모든 데이터베이스의 모든 테이블 )<br>
`FLUSH privileges;` 변경된 내용을 메모리에 반영<br><br>

```
create table score ( //테이블 생성
timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP, //값이 저장될때의 날짜와 시간을 자동으로 저장
score1 int,
score2 int,
score3 int,
score4 int
);
```
`insert into score(score1,score2,score3,score4) values(1,1,0,4);` 값 추가

| timestamp | score1 | score2 | score3 | score4 |
|:-:|:-:|:-:|:-:|:-:|
| 2019-11-21 05:16:19 | 1 | 1 | 0 | 4 |
| 2019-11-21 05:18:17 | 7 | 5 | 1 | 3 |
| 2019-11-21 05:28:43 | 0 | 1 | 9 | 1 |

# PHP를 이용해 Mysql에 저장된 값 출력
```
(생략)

$sql = "SELECT * FROM score order by timestamp desc limit 1"; //가장 최근 데이터 1행만 가져옴
$result = mysqli_query($conn, $sql);
$row = mysqli_fetch_array($result);
echo $row['score1']+$row['score2']+$row['score3']+$row['score4']; //각 필드값을 더하여 출력

(생략)
```

# PHP를 이용해 Mysql에 데이터 저장
```
(생략)

$num=$_GET["num"]; //GET 방식으로 전달된 num값을 변수에 저장
$sql = "INSERT INTO score(score1) VALUES($num)"; //받아온 num값을 score 테이블의 score1 필드 값으로 저장

(생략)
```
예) https://hovering.run.goorm.io/hovering/insert_score1.php?num=12 에 접속하면 12가 score1의 값으로 저장됨<br><br>
아두이노에서는 `hovering.run.goorm.io` `GET /hovering/insert_score1.php?num=(숫자) HTTP/1.1` 이용해 접속<br>
참고: https://turtleshell.kr/53