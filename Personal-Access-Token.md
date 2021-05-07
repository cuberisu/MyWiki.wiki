GitHub repository에 접근하려면 해당 repository를 읽고 쓸 수 있는 권한을 가진 사용자임을 확인하기 위한 사용자 인증 과정이 필요하다.  
일반적으로 GitHub의 계정 정보인 ID와 Password를 제공하거나 서버에 등록된 SSH키를 사용하여 인증할 수 있지만,  
첫 번째 암호 인증에서 계정의 Password 대신 Personal Access Token(개인 액세스 토큰)을 사용하여 인증할 수 있다.  

이 방법은 주로 계정이 2FA(Two-Factor Authentication) 사용자 인증을 사용하는 경우에 활용된다.  
2FA란 OTP, SMS인증과 같이 추가 인증을 요구하는 방법을 뜻한다.  

### Personal Access Token 생성하기
Sign In >> 우측 상단 프로필 >> Settings >> Developer settings >> Personal access tokens >> Generate new token >>  
Confirm password >> Token 생성을 위한 창이 생성됨.  
*Note: 간단한 설명  
*Select scopes: 부여한 권한 설정  