# Quad-Y 골프노트

기존 Quad-Y 골프노트 사이트의 정적 HTML 원본입니다.

## 배포
- Netlify 배포 디렉터리: 저장소 루트 (`.`)
- 빌드 명령: 없음 (정적 HTML)
- 시작 파일: `index.html`

## GitHub → Netlify 자동 배포
1. 이 폴더의 파일을 GitHub 저장소 루트에 업로드합니다.
2. Netlify에서 기존 Quad-Y 사이트의 Site configuration → Build & deploy → Continuous deployment로 이동합니다.
3. GitHub 저장소를 연결하고 배포 디렉터리를 `.`로 지정합니다. 빌드 명령은 비워 둡니다.
4. 연결 후 GitHub의 기본 브랜치에 커밋할 때마다 Netlify가 자동 배포합니다.

주의: 기존 사이트에 이미 저장된 브라우저 localStorage 데이터는 소스 파일에 포함되지 않습니다. 사이트 연결 전에 현재 배포 상태와 사이트 주소를 확인하세요.
