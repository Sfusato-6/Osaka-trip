# 살 것 목록 공유 DB(Firebase) 설정 — 약 5분
1. https://console.firebase.google.com 접속 → 프로젝트 추가(이름 예: osaka-trip, 애널리틱스 끔)
2. 왼쪽 메뉴 빌드 → Firestore Database → 데이터베이스 만들기 → 위치 asia-northeast3(서울) → 프로덕션 모드로 시작
3. 규칙(Rules) 탭에 아래 내용을 붙여넣고 게시:

rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /items/{id} {
      allow read: if true;
      allow create, update: if request.resource.data.title is string
        && request.resource.data.title.size() < 100
        && request.resource.data.keys().size() < 14
        && request.resource.data.get('photo','').size() < 900000;
      allow delete: if true;
    }
  }
}

4. 프로젝트 설정(톱니바퀴) → 일반 → 내 앱 → 웹(</>) 앱 등록 → firebaseConfig의 projectId, apiKey 두 값을 알려주세요.
