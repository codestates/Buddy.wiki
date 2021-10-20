|Topic|URL|
|---|---|
|CloudFront + S3 Bucket 콘텐츠 즉각 갱신을 위한 조치(Header와 Footer를 고정하려면 _app.tsx에서 컴포넌트를 import해야한다.)|https://penguingoon.tistory.com/256|
|[Next.js] 공유된 컴포넌트 사용하기|https://geonlee.tistory.com/182|

## [Next.js] S3 배포 자동화 시 'Cannot find module next/Link, next/Image' 빌드 실패 해결 방법
- `import Link from 'next/Link';` 를 `import Link from 'next/link';` 로 변경
- `import Link from 'next/Image';` 를 `import Link from 'next/image';` 로 변경

## [Next.js] Build 후, Link 사용 시 서버에서 주소를 찾지 못할 때 해결 방법
- 'Link' 태그에 'as' element를 다음과 같이 추가해야 함.
```typescript
              <Link href="/chat" as="/chat.html">
                <a>채팅</a>
              </Link>
```