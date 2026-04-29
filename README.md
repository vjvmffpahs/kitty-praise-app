# 🎀 키티 칭찬 포도판 — 배포 패키지

## 📁 파일 구성

```
kitty-praise-app/
├── public/
│   └── index.html          ← Firebase Hosting 배포용 (자동 Firebase 연동)
├── index_local.html        ← Firebase 없이 브라우저에서 바로 열기용
├── firebase.json           ← Hosting 설정
├── .firebaserc             ← 프로젝트 ID 설정 (수정 필요)
├── firestore.rules         ← Firestore 보안 규칙
└── README.md
```

---

## 🚀 Firebase 배포 (5단계)

### 1단계 — Firebase CLI 설치
```bash
npm install -g firebase-tools
```

### 2단계 — 로그인
```bash
firebase login
```

### 3단계 — `.firebaserc` 수정
```json
{
  "projects": {
    "default": "여기에-본인-프로젝트-ID"
  }
}
```

### 4단계 — `public/index.html` 상단에 Firebase 설정 추가

`<head>` 바로 아래에 삽입:
```html
<script>
  const __firebase_config = JSON.stringify({
    apiKey: "AIza...",
    authDomain: "your-app.firebaseapp.com",
    projectId: "your-app",
    storageBucket: "your-app.appspot.com",
    messagingSenderId: "123456789",
    appId: "1:123...:web:abc..."
  });
  const __app_id = "kitty-praise-v2";
</script>
```

### 5단계 — 배포
```bash
firebase deploy
```

---

## 🌐 로컬에서 바로 쓰기

Firebase 설정 없이 사용하려면 `index_local.html` 을 브라우저에서 열면 돼요.
데이터는 브라우저 localStorage에 저장됩니다.

---

## ✅ Firebase Console 체크리스트

- [ ] Authentication → **익명 로그인** 사용 설정
- [ ] Firestore Database → **프로덕션 모드**로 생성
- [ ] Hosting → 새 사이트 연결
- [ ] Firestore 보안 규칙 배포: `firebase deploy --only firestore:rules`

---

## 🔒 Firestore 보안 규칙

`firestore.rules` 내용:
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /artifacts/{appId}/users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

---

## 🎯 주요 기능

| 기능 | 내용 |
|------|------|
| 포도알 30개 | 클릭으로 채우기, 팝 애니메이션 + 스파클 |
| 진행도 바 | 실시간 달성률 표시 |
| 상장 | 30개 완성 시 자동 팝업, PNG 저장 |
| 갤러리 | 완성된 상장 보관 |
| Firebase | 실시간 동기화 (익명 인증) |
| localStorage | Firebase 미설정 시 자동 fallback |

---

🎀 키티 칭찬 위원회
