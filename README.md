# cafelog-privacy

카페로그(`com.oneg.cafelog`) 앱의 **개인정보처리방침 공개 페이지**입니다.

- 공개 URL: `https://<GitHub사용자명>.github.io/cafelog-privacy/`
- 원본(수정은 여기서 먼저): 앱 저장소의 `cafe-log/docs/PRIVACY_POLICY.md`

## ⚠️ 이 저장소만 공개할 것

앱 저장소(`d:\cafe-log`)에는 `api연동/api_remark` 안에
**Supabase service_role 키·카카오 REST 키·네이버 시크릿**이 들어 있습니다.
그 저장소를 public 으로 올리면 즉시 자격증명이 유출됩니다.
**이 폴더만** 별도 저장소로 올리세요.

## 올리는 방법

GitHub 에서 **public** 저장소 `cafelog-privacy` 를 만든 뒤, 이 폴더에서:

```bash
git init
git add .
git commit -m "Add privacy policy page"
git branch -M main
git remote add origin https://github.com/<GitHub사용자명>/cafelog-privacy.git
git push -u origin main
```

## GitHub Pages 켜기

저장소 → **Settings → Pages**
- Source: `Deploy from a branch`
- Branch: `main` / `/ (root)` → **Save**

1~2분 뒤 `https://<GitHub사용자명>.github.io/cafelog-privacy/` 로 열립니다.

## 켠 다음 해야 할 일

1. 앱의 `screens/SettingsScreen.tsx` 의 `PRIVACY_URL` 을 실제 주소로 교체
2. Google Play Console → 앱 콘텐츠 → 개인정보처리방침 URL 입력
3. App Store Connect → 앱 정보 → 개인정보처리방침 URL 입력

## 고칠 때

`cafe-log/docs/PRIVACY_POLICY.md`(원본)와 이 폴더의 `index.html` 은 **같은 내용이어야 합니다.**
한쪽만 고치지 마세요.
