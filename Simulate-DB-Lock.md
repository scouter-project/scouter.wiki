본문서는 간단하게 DB에 update lock이 걸렸을때 어떻게 모니터링 되는지를 시뮬레이션한다.
기본적인 환경구성은 [Getting Start Profile SQL](./Getting-Start-Profile-SQL)을 참조한다.

### 환경구성하기
1. HSQLDB설치
2. Tomcat설치
3. JMeter설치
4. Scouter설치
5. Tomcat환경구성
   - DataSource설정
   - Sample jsp설치
   - Scouter Agent설정
6. 모두 기동
   - HSQLDB
   - Tomcat
   - Scouter Server
   - Scouter Client
7. Scouter Client 모니터링
8. JMeter실행(부하발생)

### Lock 유발시키기


