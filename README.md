# 마디 루퍼

유튜브 영상을 마디 단위로 반복 연습하는 웹앱입니다.

- BPM·박자·1마디 시작 위치로 곡 전체를 마디로 나누기
- 마디 클릭/드래그로 구간 반복, 속도 0.25~2배
- 카운트인, 영상에 맞춘 메트로놈, 탭 템포
- 자동 속도 올리기, 구간 저장(브라우저)

사용: https://klimbim12.github.io/bar-looper/

버전 기록은 [CHANGELOG.md](CHANGELOG.md)를 보세요.

## 구글 로그인 자동 저장 설정 (Firebase, 무료)

한 번만 하면 됩니다. 로그인하면 작업한 곡(BPM·첫 박·구간 등)이 자동으로 저장되고, 다른 컴퓨터에서 로그인해도 그대로 나옵니다.

1. https://console.firebase.google.com 에서 **프로젝트 추가** → 이름 `bar-looper` → Google 애널리틱스는 꺼도 됨
2. 프로젝트 개요의 **웹 앱 추가(`</>`)** → 앱 닉네임 `bar-looper` → 나오는 `firebaseConfig` 값을 복사해서 `firebase-config.js`의 `null` 자리에 붙여넣기
3. **빌드 → Authentication → 시작하기 → Sign-in method → Google** 사용 설정 → 지원 이메일 선택 → 저장
4. **Authentication → 설정 → 승인된 도메인 → 도메인 추가** → `klimbim12.github.io`
5. **빌드 → Firestore Database → 데이터베이스 만들기** → 위치 `asia-northeast3 (Seoul)` → 프로덕션 모드
6. Firestore의 **규칙** 탭에 `firestore.rules` 내용을 붙여넣고 **게시**
