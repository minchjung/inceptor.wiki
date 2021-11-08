# 동영상 재생 기능
1. data quota   
유투브 API에 의존시 data 정량제 의한 한도 초과 발생 가능 우려성       
계정당 data 사용정량이 있고,영상 데이터 100개정도의 조회시 API사용 제한이 있는 것 같숩니다.       
[data quota API](https://developers.google.com/youtube/v3/determine_quota_cost)  

2. 스트리밍 서버 제작  
유투브 API로 동영상 스트리밍 전송을 해결하지 못하면,   
스트리밍을 제공하는 스트리밍 서버,   
또는, HTTP TTL(Time To Live) : 브라우저가 request 후 서버와의 연결을 kill 하지 않는 통신 형태     
또는 PSEUDO 스트리밍
등으로 서버 API를 제공 해야 하지 않을까..
자세히는 모르겠지만 ㅠ    
요점은 동영상을 다운 받아서 실행 시킬 수 있을때 까지,   
reqeust 한 해당 브라우저와 서버가 통신을 persist하게 연결 하고 있거나,   
아니면 끊기지 않게 지속적으로 영상 다운로드 request를 보내는(Pulling)   
액션을 취해야 하는것은 분명해 보여요.       
https://blog.naver.com/signcast/221177871251

3. client - 라이브러리 API사용   
반면에 서버가 아니라 클라이언트 측에서   
단순히 유투브 리소스를 사용하는 것은 매우 간단한것 같숩니다..    
특정영상을 웹브라우저, 자바스크립트로 이용하는것은  Library를 제공해 주면서 편하게 사용이 가능해 보여요  
https://github.com/google/google-api-javascript-client/blob/master/docs/samples.md  

단순히 클라이언트에서 영상을 가져다 쓰는것은 어려워 보이지 않는데..  
저희가 유투브와 유사한 동영상 제공 서비스를 제작 한다면..   
서버-db 구현하는게 여간 쉬운일은 아닐것 같아 보입니다 흑흑 ㅠ 
