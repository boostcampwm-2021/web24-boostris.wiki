# What did we do yesterday?

- 전용후
    - 사용되지 않는 파일, 주석, console.log 삭제
    - socket.io namespace를 /로 수정
    - socket.ts 내용을 lobbyUserSocket.ts와 tetrisSocket.ts로 분리
    - 공통된 type들 socketType.ts로 분리
    - lobbyUserSocket.ts에서 자주 사용되는 함수 userUtil.ts로 분리
    - roomList를 constant로 분리하여 관리
     
- 채호경
    - 회원 가입 / 로그인 테스트 및 디버깅
    - Oauth (naver,google) 공식문서와 현재 코드 대조
    - 알림센터 모달 관련 UI 작업 완료
    - 클라이언트 로그인 error catch

- 한찬호
    - 랭킹 코드 리팩토링
        - 기존 이름 수정. rank -> ranking으로 이름 수정
        - fetch 함수 별도 파일로 분리
        - 왼쪽 프로필 컴포넌트 분리
        - width: 100% 속성값 부여. 버튼은 min-width로 대처함
    - swagger 초기 세팅

- 황정빈
    - 모달로 사용할 미니 프로필 제작
    - 다른 플레이어의 프로필 접속 가능하도록 구현 (-ing)
    - 프로필 코드 리팩토링
    
# What are we doing today?

- 전용후
    - 테트리스 게임 방 기능 마무리
    - 엔딩 처리
    - 플레이어 이름 배치
    - 등등
    
- 채호경
    - 가상스크롤 컴포넌트 작업
    - 클라이언트 리팩토링 및 type 선언/분리
    - redis 적용 방안에 대한 고민
    - 친구 api 나오는대로 요청 / 수락 / 리스트 / 온라인 유무 처리

- 한찬호
    - swagger 작업 마무리
    - 랭킹 관련 디비 수정, 쿼리문 수정
    - 친구 DB, 쿼리문 작성.
    - 최신으로 업데이트된 DB 스키마 sql만들어서 팀원에게 전송

- 황정빈
    - 프로필 모달을 제거하고, 기존에 있던 컴포넌트를 활용하기
    - 플레이어 닉네임 변경 기능 추가를 위한 DB 수정
    - 다른 플레이어의 프로필로 접속 가능하도록, URL로 변경
    - 프로필 이미지 사진 작업

# Testimonial
- 전용후 : 리팩토링 하느라 작업을 많이 못한 것 같아 오늘은 많이 하겠습니다. ㅎㅎ
- 채호경 : 저도 어제 작업을 솔직히 많이는 못했는데 그럼에도 계속 기술적으로 고민은 계속하겠습니다..
- 한찬호 : 오늘도 화이팅입니다 ㅎㅎㅎㅎㅎ
- 황정빈 : 오랜만에 밖에 나가네요.. 헤헤ㅔ 설렌당 사진 호다닥 잘 찍고 돌아오겠습니다!


# Album

![](https://i.imgur.com/s8bmEA3.png)
(어제 무물보를 들으면서 들었던 생각!)