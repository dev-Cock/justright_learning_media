# JRL 미디어 (공개)

**JRL(Just Right Learning) | 연구로 보는 유아교육** 인스타그램 게시물에 쓰는 이미지·영상의 공개 저장소예요.
Instagram Graph API는 공개 주소에서만 이미지를 가져갈 수 있어서, **게시가 승인된 최종 파일만** 이곳에 올려요.

- 인스타그램: [@justright_learning](https://www.instagram.com/justright_learning/)
- 연구 자료, 근거 지도, 초안, 현장 메모는 비공개 저장소에서 관리해요. **이 저장소에는 올리지 않아요.**

## 구조

```
posts/
  <시리즈>/
    part<번호>/
      01.jpg … NN.jpg   캐러셀 이미지 (게시 순서, 1080×1080 JPEG)
      reel.mp4          릴스 영상 (1080×1920, 무음 — 음악은 인스타 앱에서 추가)
      reel_cover.jpg    릴스 표지
brand/
  profile.jpg           프로필 이미지
```

## 게시물 목록

| 시리즈 | 편 | 제목 | 폴더 | 게시 |
|---|---|---|---|---|
| 영어유치원 | 1 | 영어, 유치원 때 꼭 시작해야 할까? | `posts/english-kindergarten/part1` | 2026-11-04 |
| 영어유치원 | 2 | 영어유치원, 놀이식이면 괜찮을까? | `posts/english-kindergarten/part2` | 2026-11-04 |
| 영어유치원 | 3 | 그럼 영어, 집에서는 어떻게 할까? | `posts/english-kindergarten/part3` | 2026-11 |
| 7세 고시 | 1 | 7세 고시, 도대체 뭐길래? | `posts/7se-gosi/part1` | 2026-12-02 |

## 규칙
1. **게시가 승인된 최종 파일만** 올려요. 초안·작업 파일은 올리지 않아요.
2. **이미 게시한 파일은 덮어쓰거나 지우지 않아요.** 게시 기록과 주소가 그대로 남아야 해요. 고친 버전은 새 폴더(예: `part1-v2`)로 올려요.
3. 파일 이름은 두 자리 순번(`01.jpg`)으로, 캐러셀 순서와 같게 해요.
4. 특정 학원·기관을 알아볼 수 있는 이미지, 아이 사진, 개인정보는 올리지 않아요.
5. 이미지 공개 주소 형식: `https://raw.githubusercontent.com/dev-Cock/justright_learning_media/main/<경로>`
