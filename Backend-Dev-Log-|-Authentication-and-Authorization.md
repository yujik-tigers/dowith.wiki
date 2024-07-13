# dowith의 인증 방식
dowith의 인증 방식에 사용한 기술과 기술을 선택한 이유를 설명하겠습니다.

## 세션과 JWT
대표적인 인증 방식 두 가지를 고르라면 쿠키를 동반한 세션방식과 JWT를 Access Token으로 사용하는 방식이 있습니다. <br/>
dowith 인증 방식은, 그 중 JWT를 Access Token으로 사용하는 방식을 채택하였습니다. <br/>
<br/>
쿠키를 동반한 세션방식은 세션을 저장하기 위한 메모리가 필요합니다. <br/>
EC2의 t2 micro는 1G의 작은 메모리를 갖기 때문에 메모리 사용량을 최대한 줄이고 싶었습니다. <br/>
또한 서버에서 사용자를 실시간으로 추적해야 하는 요구사항이 없기에 세션 방식 대신 stateless한 JWT를 Access Token으로 사용하는 방식을 채택하였습니다.<br/>
<br/>
## Refresh Token 도입 <br/>
클라이언트는 인증을 위해 서버에게 Access Token을 전달합니다. <br/>
서버는 로그인한 사용자에게 리소스에 대한 접근 권한을 주기 위해 클라이언트에게 Access Token을 전달합니다.<br/>
이러한 전달 과정에서 Access Token은 언제든지 악의적인 사용자에게 탈취될 수 있습니다.<br/>
그렇기에 Access Token은 일반적으로 짧은 시간동안만 유효하도록 합니다. dowith에서는 이를 30분으로 정하였습니다.<br/>
하지만 사용자가 30분 이상 서비스를 사용하면, 사용자는 서비스 이용 도중에 다시 로그인을 해야하는 불편함을 겪습니다.<br/>
이를 해결하기 위해 유효 기간이 긴 Refresh Token을 함께 사용합니다.<br/>
Access Token이 만료된 클라이언트는 Refresh Token을 서버에 전송함으로써 유효한 Access Token을 재발급받습니다. <br/>
이를 통해 사용자는 Access Token이 만료되었다고 해서 다시 로그인을 하는 불편함을 겪지 않아도 됩니다. <br/>
<br/>
## Refresh Token Rotation 방식 채택<br/>
Refresh Token은 서버와 주고 받는 빈도는 낮지만 이 또한 탈취될 수 있습니다.<br/>
Refresh Token의 유효 기간은 2주로 Access Token보다 상대적으로 유효 기간이 길어 탈취되었을 때 더욱 위험합니다.<br/>
또한 사용자가 사이트를 이용하는 도중에 Refresh Token의 2주라는 유효 기간이 만료될 가능성 또한 있습니다.<br/>
이 경우 사용자는 사이트 사용 도중 다시 로그인을 해야 하는 불편함을 겪습니다.<br/>
이러한 문제점들을 해결하기 위해 Refresh Token 교환 방식인 Refresh Token Rotation 방식을 사용합니다.<br/>
서버는 memberId와 Refresh Token을 하나로 묶은 튜플을 DB에 저장합니다.  <br/>
클라이언트가 보낸 Refresh Token이 DB에 저장된 Refresh Token과 일치하는 경우에만 서버는 해당 요청을 정상 요청이라고 판단합니다.<br/>
이 경우에만 새로운 Refresh Token을 만들고, 이를 DB에 저장함으로써 이전의 Refresh Token을 무효화시킵니다. <br/>
<br/>
이 방식은 Refresh Token을 DB에 저장해야 한다는 단점이 있지만, Access Token이 만료된 경우에만 DB 조회가 일어나므로 작은 오버헤드라 생각했습니다.<br/>
만약 쿠키를 사용한 세션 방식에서 세션을 메모리 대신 DB에 저장했다면 매 요청마다 DB 조회가 일어나므로 이에 비하면 낫다고 할 수 있습니다.<br/>
<br/>
RTR 방식을 적용하면, 클라이언트가 보낸 Refresh Token이 악의적인 사용자에게 탈취되었더라도 서버가 응답하는 시점에 탈취된 Refresh Token이 무효화되므로 악의적으로 재사용할 수 없습니다.<br/>
서버가 클라이언트에게 보낸 Refresh Token이 탈취된 경우에는 유효한 토큰이므로 사용될 수 있지만 클라이언트가 Access Token이 만료되어 요청을 하는 시점엔 탈취된 Refresh Token이 무효화되므로 상대적으로 안전합니다. <br/>
사용자가 사이트를 사용하는 동안에 Refresh Token의 유효 기간이 계속해서 갱신되기에 사용 도중 로그인을 다시 해야하는 불편함이 없습니다.<br/>

