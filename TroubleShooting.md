|Topic|URL|
|---|---|
|CloudFront + S3 Bucket 콘텐츠 즉각 갱신을 위한 조치(Header와 Footer를 고정하려면 _app.tsx에서 컴포넌트를 import해야한다.)|https://penguingoon.tistory.com/256|
|[Next.js] 공유된 컴포넌트 사용하기|https://geonlee.tistory.com/182|

## [Next.js] S3 배포 자동화 시 'Cannot find module next/Link, next/Image' 빌드 실패 해결 방법
- `import Link from 'next/Link';` 를 `import Link from 'next/link';` 로 변경
- `import Link from 'next/Image';` 를 `import Link from 'next/image';` 로 변경

## [Next.js] Build 후, 사이트에서 새로고침 시 404 에러 해결 방법
- `Link` 태그에 `as` element를 다음과 같이 추가해야 함.
```html
<Link href="/chat" as="/chat.html">
  <a>채팅</a>
</Link>
```

## [Next.js] 타입스크립트로 useState를 props 넘기는 방법
- 부모 컴포넌트
```typescript
import { useState } from 'react';

export default function Parents() {
  const [test, setTest] = useState<string>('초깃값');
  return (
    <>
      <Child test={test} setTest={setTest} />
    </>
  )
}

```

- 자식 컴포넌트
```typescript
import React, { Dispatch, SetStateAction } from 'react';


export default function Child(props: { test: string; setTest: Dispatch<SetStateAction<string>> }) {
  return (
    <>
      <span>{props.test}</span>
      <span>{props.setTest}</span>
    </>
  )
}
```