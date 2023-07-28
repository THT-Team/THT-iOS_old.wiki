## Motivation ⍰

- AdMob 광고 뷰 구현
- SPM 및 Pod으로 팩키지 추가
- GoogleService-Info.plist파일 추가
- info.plist파일에 AdMob App ID 추가 및 SKAdNetworkItems 추가
- AppDelegate에서 Firebase 및 GADMobileAds 설정 코드 추가
- SelectTypeView에서 광고 적재
- RecommandOrNotView에서 버튼 클릭 시, 광고 띄우기
- UIApplication 확장으로 첫 번째 window 가져오기
- 아이폰 크기로만 지원되도록 수정
- 런치 스크린에 필요없는 코드 삭제
- 질문 좋아요 선택 화면에서 버튼 클릭 시, 전면광고가 나타나도록 구현
- 그 이유는 현재 띄워져 있는 뷰에서 전면광고가 나타나면 NavigationView(화면전환)이 동작 하지 않음.
- 광고가 사라진 것을 확인하기 위한 isDismiss @Published 변수 구현
- isDismiss가 true이면 다시 질문 스코어 뷰의 id를 갱신
- 마지막 화면 뒤로가기 없앰
- 런치 스크린 없앰

<br>

## Key Changes 🔑

- 전면광고 클래스 구현을 통해서 전면광고를 띄우기 위한 AdMob Unit ID, Request를 설정해서 전면광고를 적재하는 load()함수, 전면광고를 띄우는 show()함수 구현.
- GADFullScreenContentDelegate 델리게이트를 통해서 현재 전면광고가 현재 띄워짐, 사라짐, 에러를 콜백
<img src="https://github.com/Dream-Catch/Balance-Catch-iOS/assets/68800789/deaaa179-5ada-45bb-8e26-113d0748f5d1" width=60%> 

- 앱이 시작됐을 때 AppDelegate에서 Firebase와 GADMobileAds 설정. 이는 GMA 설정 및 네트워크 연결에 따른 콜백을 하기 위함.
<img src="https://github.com/Dream-Catch/Balance-Catch-iOS/assets/68800789/432865e8-e7e2-4389-94e1-2c6e9730c938" width=60%>

<br>

## To Reviewers 🙏🏻

- [x] 질문 좋아요 화면에서 좋아요 또는 싫어요 또는 스킵 버튼 클릭 시, 전면광고가 정상적으로 띄워지는지 확인해주세요
- [x] 대중픽 뷰가 띄워졌을 때, 애니메이션이 잘 작동하는지 확인해주세요.
- [x] 리플레이를 했을 때도 동일하게 동작하는지 확인해주세요.

<br>

## Linked Issue 🔗

- [x] #58 
