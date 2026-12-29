# 쿼드와이 골프노트 콘텐츠 등록 가이드

1. GitHub 저장소에서 `content.json` 파일을 엽니다.
2. 연필(Edit) 버튼을 누르고 `items` 배열에 아래 예시 형식의 항목을 추가합니다.
3. **Commit changes**를 누르면 Cloudflare Pages에 자동 배포됩니다.
4. https://quad-y-golf-note.pages.dev/content.html 에서 확인합니다.

예시 (실제 게시물이 아닌 입력 양식입니다):

```json
{
  "items": [
    {
      "category": "레슨",
      "format": "쇼츠",
      "title": "드라이버 슬라이스 교정",
      "summary": "클럽 페이스와 스윙 경로를 확인합니다.",
      "videoUrl": "https://www.youtube.com/watch?v=실제영상ID",
      "articleUrl": "",
      "productUrl": "",
      "affiliate": false
    }
  ]
}
```

category: 레슨 / 과학 / 실험 / 스타일 / 기어
format: 쇼츠 / 3분 레슨 / 블로그 / 비교 등 자유 입력

**주의:** 영상 URL은 실제 공개 영상 주소로 바꾸세요. 제휴 상품 링크를 사용할 때는 `affiliate: true`로 설정하고 게시물에 광고·제휴 사실을 명확히 표시하세요. 이 시스템은 콘텐츠 링크를 공개하는 기능이며 유튜브 영상 자동 업로드나 제휴 가입 기능은 아닙니다.
