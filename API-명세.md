# API 명세

### GET /
메인 페이지입니다. 현재 구독하고 있는 소스의 목록을 보여줍니다.

### GET /{`sourceId`}
`sourceId`에 해당하는 소스의 글들을 불러옵니다.

### DELETE /{`sourceId`}
`sourceId`에 해당하는 소스를 구독 목록에서 삭제합니다.

### GET /all
구독중인 전체 소스의 글들을 불러옵니다.

### POST /add
#### request parameter
- `String url`: 소스의 URL입니다. 특정 카테고리의 URL을 지정하면 해당 카테고리의 글들을 불러옵니다.
- `String sampleTitle`: url에서 글을 불러오기 위해, 샘플이 되는 글이 필요합니다. 샘플 글의 제목을 넣어주세요.
- `String sampleContentStart`: sampleTitle에 해당하는 글 본문의 첫 문장을 넣어주세요.
- `String sampleContentEnd`: sampleTitle에 해당하는 글 본문의 마지막 문장을 넣어주세요.

#### response
- 200: 요청이 정상적으로 처리되었습니다.
- 400: 올바르지 못한 요청입니다.(파라미터 누락 등)
- 500: 서버 내부 오류입니다.