
# F1 한눈에 보기 — 정적 웹사이트

입문자를 위한 F1 소개 단일 페이지입니다. `index.html` 하나만으로 동작하며, GitHub → Vercel로 몇 분 안에 배포할 수 있습니다.

## 로컬 미리보기
아무 브라우저로 `index.html`을 열면 끝입니다.

## 배포 (GitHub → Vercel)
```bash
git init
git add index.html
git commit -m "Add F1 intro page"
git branch -M main
git remote add origin https://github.com/<your-id>/<repo>.git
git push -u origin main
```
Vercel에서 **New Project** → GitHub 저장소 연결 → Framework Preset은 **Other**로 둔 채 배포하세요.

## 커스텀
- 색상/폰트/섹션 수정은 `index.html`만 업데이트 후 커밋/푸시하면 자동 재배포됩니다.
- 필요 시 `vercel.json`에서 옵션을 조정할 수 있습니다.
