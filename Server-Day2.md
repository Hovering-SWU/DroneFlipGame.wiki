# 포트포워딩
**외부에서 접속 시 어떤 호스트의 어떤 서비스 포트에 연결을 할 것인지 설정하는 것**<br>
* iptables 포트 열기
```
iptables -I INPUT 1 -p tcp --dport 80 -j ACCEPT
iptables -I OUTPUT 1 -p tcp --dport 80 -j ACCEPT
```
* iptables 포트 포워딩 설정
```
// 80 포트를 52859로 포워딩
iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 52859
```
* iptables 포트 포워딩 삭제
```
iptables -t nat -D PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 52859
```
* iptables 확인
```
iptables -t nat -L
```

### 아파치서버 에러 로그 확인
```
tail -f /var/log/apache2/error.log
```
### 아파치서버 접속 로그 확인
```
tail -f /var/log/apache2/access.log
```

# 타이머 종료시 점수페이지로 이동
```
if (SetTime < 0) {
	clearInterval(tid);
	msg = "종료";
        document.getElementById("sec").innerHTML = msg;
        location.href="score.php"; //점수를 계산하여 보여주는 score.php페이지로 이동
}
```

# PHP - Mysql 데이터 저장 방식 수정
```
(생략)

$num=$_GET["num"]; //GET 방식으로 전달된 num값을 변수에 저장
$sql = "Update score set score1=$num where id=1"; //INSERT대신 UPDATE사용하여 기존의 점수가 갱신되는 방식으로 대체 

(생략)
```
예) https://hovering.run.goorm.io/hovering/insert_score1.php?num=12 에 접속하면 score1의 값이 12로 갱신됨<br><br>
아두이노에서 IP: **13.125.125.79**, Port: **52859**, **"GET /hovering/insert_score1.php?num=(숫자) HTTP/1.1"** 이용