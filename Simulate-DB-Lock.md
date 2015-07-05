본문서는 간단하게 DB에 update lock이 걸렸을때 어떻게 모니터링 되는지를 시뮬레이션한다.
기본적인 환경구성은 [Getting Start Profile SQL](./Getting-Start-Profile-SQL)을 참조한다.

### 환경구성하기
1. JDK7설치 
   [Getting Started](./Getting-Started) 참고
2. HSQLDB설치
   [Getting Start Profile SQL](./Getting-Start-Profile-SQL) 참고
3. Tomcat설치
   [Getting Started](./Getting-Started) 참고
4. JMeter설치
   [Getting Start Profile SQL](./Getting-Start-Profile-SQL) 참고
5. Scouter설치
   [Getting Started](./Getting-Started) 참고
6. Tomcat환경구성
   [Getting Start Profile SQL](./Getting-Start-Profile-SQL) 참고
   - DataSource설정
   - Sample jsp설치
   - Scouter Agent설정
7. 모두 기동
   - HSQLDB
   - Tomcat
   - Scouter Server
   - Scouter Client
8. Scouter Client 모니터링
9. JMeter실행(부하발생)

### Lock 유발시키기

