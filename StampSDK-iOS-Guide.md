### 최신버전은 1.0.2 입니다.

# 지원 환경
- 최신버전의 Xcode (Xcode 15 / Swift 5.8)
- iOS Deployment Target : iOS 14.0 이상

# SDK 설치

StampSDK 는 Swift Package Manager 를 지원합니다.

- Project > Package Dependencies 탭 이동
- 버튼 클릭 후 'https://github.com/adbcsdk/stamp-ios-spm.git' 주소 입력

# info.plist 설정

ATT(App Tracking Transparency) 앱 추적 투명성 프레임워크를 사용하여 사용자에게 앱의 추적 권한을 요청합니다.
<pre>&lt;key&gt;Privacy - Tracking Usage Description&lt;/key&gt;
&lt;string&gt;스탬프 적립을 위해 iOS 기기의 광고식별자를 수집합니다.&lt;/string&gt;</pre>

Http 방식의 광고랜딩 지원을 위해 ATS 처리를 추가합니다.
<pre>&lt;key&gt;NSAppTransportSecurity&lt;/key&gt;
&lt;dict&gt;
   &lt;key&gt;NSAllowsArbitraryLoads&lt;/key&gt;
   &lt;/true&gt;
&lt;/dict&gt;</pre>

# StampSDK 사용법

### Stamp 실행

스탬프 호출 시 아래의 코드를 호출하여 SDK 를 초기화 및 스탬프 화면을 표시합니다.

<pre>@ Params
- String mKey (발급받은 mKey)
- String mcKey (발급받은 mcKey)
- String userID (매체에서 가입한 사용자의 ID)</pre>

<pre>import StampSDK

private lazy var stampSDK = StampSDK()

stampSDK.initialize(mkey: "mkey", mckey: "mckey", userID: "userID") { result, msg in
    if(result) {
        self.stampSDK.show(on: self)
    }
}</pre>
