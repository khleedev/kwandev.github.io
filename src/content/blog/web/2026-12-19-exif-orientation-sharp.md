---
title: "원본은 멀쩡한데 sharp 썸네일만 누울 때: EXIF Orientation"
description: "세워 찍은 폰 사진의 원본은 똑바른데 sharp 썸네일만 눕는 이유와 .autoOrient()로 고친 과정을 정리합니다."
date: 2026-12-19
tags:
  - Web
  - Image
  - sharp
  - EXIF
---

폰을 세워서 찍은 사진을 앱에 가져왔더니 원본은 똑바른데 썸네일만 옆으로 누워 있었습니다. 어떤 사진은 거꾸로 뒤집혀 있기도 했습니다. 가로로 들고 찍은 사진은 썸네일도 멀쩡했고, 원본을 열면 세로 사진도 모두 똑바로 보였습니다.

같은 파일에서 만든 썸네일인데 한쪽만 돌아가 있으니 처음에는 썸네일 코드가 이미지를 잘못 돌린다고 생각했습니다. 확인해 보니 반대였습니다. 썸네일 코드가 아무것도 돌리지 않아서 누운 것이었습니다.

폰 사진은 픽셀을 가로로 저장하고 회전 정보는 EXIF Orientation 태그에 따로 적습니다. 브라우저는 이 태그를 읽고 돌려서 보여 주지만, `sharp`는 기본 설정으로 저장할 때 태그를 버리고 픽셀은 그대로 둡니다. 리사이즈 전에 `.autoOrient()`를 넣으면 방향이 픽셀에 적용되면서 문제가 해결됩니다.

<!-- 이미지 1: 같은 사진의 원본(똑바름)과 썸네일(누움)을 나란히. 실제 촬영 사진 대신 테스트용 사진으로 -->

## 방향은 픽셀이 아니라 EXIF 태그에 있다

세워서 찍은 사진에서만 문제가 생긴다는 게 힌트였습니다.

폰 카메라 센서는 보통 가로 방향으로 이미지를 읽습니다. 폰을 세워서 찍어도 파일에 저장되는 픽셀 자체는 가로 이미지입니다. 대신 카메라 앱이 사진의 촬영 정보를 담는 메타데이터인 **EXIF**(Exchangeable Image File Format)의 `Orientation` 태그에 표시 방향을 적어 둡니다.

폰 사진에서 주로 나오는 값은 네 가지입니다.

| Orientation 값 | 표시할 때 적용할 변환 |
| -------------- | --------------------- |
| 1              | 그대로 표시           |
| 3              | 180도 회전            |
| 6              | 시계 방향 90도 회전   |
| 8              | 반시계 방향 90도 회전 |

EXIF 규격에는 좌우 반전이 포함된 2, 4, 5, 7도 있습니다. 전면 카메라 미러링이나 이미지 편집기를 거친 파일에서 볼 수 있고, 전체 목록은 [ExifTool EXIF 태그 문서](https://exiftool.org/TagNames/EXIF.html)에 정리돼 있습니다.

같은 파일이라도 이 태그를 읽느냐에 따라 보이는 방향이 달라집니다.

원본은 `<img>`로 화면에 그렸습니다. Chromium을 비롯한 최신 브라우저는 CSS [`image-orientation`](https://developer.mozilla.org/en-US/docs/Web/CSS/image-orientation) 속성의 기본값이 `from-image`(Chrome 81부터 지원)여서, EXIF 태그를 읽고 자동으로 돌려서 보여 줍니다.

반면 썸네일은 `sharp`로 크기를 줄여 새 JPEG로 저장했습니다. `sharp`는 [기본 설정으로 저장할 때](https://sharp.pixelplumbing.com/api-output#tofile) EXIF를 포함한 메타데이터를 모두 지웁니다. 태그는 사라지고 픽셀은 돌리지 않은 가로 상태 그대로 남으니, 썸네일은 누운 채로 보일 수밖에 없습니다.

![원본 JPEG의 가로 픽셀과 EXIF Orientation 6 태그가 브라우저 img에서는 회전해 똑바로 보이지만, sharp 기본 리사이즈에서는 태그가 제거돼 누워 보이는 흐름](/imgs/exif-orientation-sharp/browser-vs-sharp.svg)

## 리사이즈 전에 `.autoOrient()` 추가하기

기존 썸네일 생성 코드는 이랬습니다. `import`와 경로 변수는 생략했습니다.

```js
await sharp(srcPath)
  .resize(200, null, { fit: "inside", withoutEnlargement: true })
  .jpeg({ quality: 60 })
  .toFile(thumbPath);
```

여기에 `.autoOrient()` 한 줄을 넣었습니다.

```diff
 await sharp(srcPath)
+  .autoOrient()
   .resize(200, null, { fit: "inside", withoutEnlargement: true })
   .jpeg({ quality: 60 })
   .toFile(thumbPath);
```

[`.autoOrient()`](https://sharp.pixelplumbing.com/api-operation#autoorient)는 EXIF Orientation 태그를 읽어 픽셀을 실제로 회전·반전한 뒤 결과 파일에서 태그를 지웁니다.

태그까지 같이 지워 주는 게 중요합니다. 픽셀을 돌려 놓고 태그를 남겨 두면 브라우저가 한 번 더 돌려서 이번엔 반대로 눕습니다. 반대로 픽셀은 놔두고 `.keepExif()`로 태그만 남기는 방법도 있지만, 썸네일에 메타데이터가 붙어 용량이 커지고 EXIF를 무시하는 뷰어에서는 여전히 누워 보입니다. 썸네일을 만들 때 아예 픽셀을 돌려 두는 편이 낫습니다.

`.autoOrient()`는 `sharp` 0.34.0에서 [추가됐습니다](https://sharp.pixelplumbing.com/changelog). 이전 버전을 쓰고 있다면 인자 없이 `.rotate()`를 호출하면 같은 일을 합니다. 제가 사용한 `sharp` 0.34.4에서도 `rotate()`를 인자 없이 부르면 내부에서 `autoOrient()`를 호출합니다. 다만 `.rotate(90)`처럼 숫자를 넘기면 EXIF와 상관없이 고정 각도로 돌아가니, 0.34.0 이상에서는 의도가 바로 드러나는 `.autoOrient()`를 썼습니다.

참고로 `.autoOrient()`는 EXIF `Orientation` 태그만 읽고 XMP(`tiff:Orientation`) 같은 다른 메타데이터 영역의 방향 정보는 무시합니다. 일반 폰 카메라는 EXIF를 쓰지만 편집 도구나 별도 장비를 거친 이미지라면 방향 정보가 어디에 저장되는지도 같이 보는 게 좋습니다.

## 코드로 직접 재현해 보기

실제 폰 사진 없이도 Node.js(ESM)와 `sharp` 0.34.0 이상만 있으면 바로 재현할 수 있습니다. 가로 800×400 이미지에 `orientation: 6` 태그를 붙여 세워 찍은 사진을 흉내 낸 뒤, 수정 전후의 크기와 태그를 비교하는 스크립트입니다.

```js
// exif-orientation-demo.mjs
// 실행: npm i sharp && node exif-orientation-demo.mjs
import sharp from "sharp";

// 1. 세워 찍은 폰 사진 흉내: 픽셀은 가로(800×400), 태그는 시계 방향 90도
const photo = await sharp({
  create: { width: 800, height: 400, channels: 3, background: "#4a90d9" },
})
  .withMetadata({ orientation: 6 })
  .jpeg()
  .toBuffer();

console.log(
  "원본",
  await sharp(photo)
    .metadata()
    .then(({ width, height, orientation }) => ({ width, height, orientation })),
);

// 2. 수정 전: 리사이즈 후 저장만 실행
const before = await sharp(photo)
  .resize(200, null, { fit: "inside" })
  .jpeg()
  .toBuffer();

// 3. 수정 후: 방향을 픽셀에 적용하고 리사이즈
const after = await sharp(photo)
  .autoOrient()
  .resize(200, null, { fit: "inside" })
  .jpeg()
  .toBuffer();

for (const [label, buf] of [
  ["before", before],
  ["after", after],
]) {
  const { width, height, orientation } = await sharp(buf).metadata();
  console.log(label, { width, height, orientation });
}
```

`sharp` 0.34.4에서 실행한 결과입니다.

```text
원본 { width: 800, height: 400, orientation: 6 }
before { width: 200, height: 100, orientation: undefined }
after { width: 200, height: 400, orientation: undefined }
```

`before`는 가로 800×400이 그대로 줄어 200×100이 됐고 태그도 사라졌습니다. `after`는 픽셀이 먼저 400×800으로 돌아간 뒤 가로 200px에 맞춰 줄어들어 200×400이 됐습니다. 태그도 없어서 어디서 열어도 같은 방향으로 보입니다. 실제로 고칠 때는 단색 대신 위아래 색이 다른 이미지를 써서 위쪽이 뒤집히지 않았는지도 함께 확인했습니다.

부작용과 속도도 확인했습니다. `orientation` 태그가 없거나 1인 사진은 `sharp` 0.34.4에서 수정 전후 버퍼가 바이트 단위로 같았습니다. 4032×3024 사진의 썸네일 생성 시간도 수정 전후 모두 약 60ms로 차이가 없었습니다.

<!-- 이미지 3: 수정 후 앱 화면 — 세워 찍은 사진의 썸네일이 똑바로 보이는 모습(테스트 사진) -->

## 이미 만들어진 썸네일은

코드를 고치기 전에 만든 썸네일은 누운 채로 남습니다. 기존 파일을 다시 만들지 고민했는데, 이번 작업에서는 필요 없었습니다. 썸네일은 촬영 직후 목록에서만 잠깐 쓰고, 화면을 다시 열면 원본 이미지로 그렸기 때문입니다.

썸네일을 오래 보관하고 계속 서빙하는 구조라면 사정이 다릅니다. 전체를 다 다시 만들기보다 원본 메타데이터에서 `orientation`이 1이 아닌 파일만 골라 재생성하면 됩니다.

세워서 찍은 사진만 썸네일이 돌아가 있다면, 리사이즈 코드가 이미지를 잘못 돌린 게 아니라 EXIF Orientation 태그가 빠진 채 픽셀이 그대로 저장됐을 가능성이 큽니다. 다음에도 비슷한 증상을 만나면 Orientation 태그부터 먼저 보게 될 것 같습니다.
