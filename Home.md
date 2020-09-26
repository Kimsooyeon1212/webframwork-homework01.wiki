Register 기능 추가를 위해서 다음과 같은 코딩을 진행했습니다.

1. Customer 모델에 생성자 추가
2. registerForm.jsp 파일 추가
3. DoRegister에 registerForm을 통해 입력받은 값들을 넘겨 받아 새로운 Customer instance 추가 
4. Customer service에 add customer함수와 연결
5. registerSuccess.jsp 로딩