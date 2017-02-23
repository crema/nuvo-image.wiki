#### lossy(image, filename, format: :jpeg, quality: 95, min: 55, max: 95, search: 5)

이미지를 손실 포맷으로 압축하여 저장한다

- `image`: 저장할 이미지. read, crop, resize 의 반환값을 사용가능하다
- `filename`: 저장할 파일이름
- `format`: 저장할 파일 포맷, `:jpeg`, `:webp`
- `quality`: jpeg 퀄리티 파라메터로 3가지 모드가 있다
  - symbol
    - `:low` ssim 0.90
    - `:medium` ssim 0.93
    - `:high` ssim 0.96
    - `:very_high` ssim 0.99
  - `0.0 ~ 1.0`: ssim 값을 직접 지정한다
  - `1 ~ 99`: jpeg 퀄리티를 직접 지정한다
- `min`: jpeg 퀄리티 최소값. jpeg 퀄리티가 직접 설정될 경우 무시된다
- `max`: jpeg 퀄리티 최대값. jpeg 퀄리티가 직접 설정될 경우 무시된다
- `search`: 퀄리티 검색을 할 경우 최대 검색 횟수. 퀄리티가 직접 설정될 경우 무시된다

```ruby
NuvoImage.process do |process|
    image = process.read('test.png')
    jpeg = process.lossy(image, 'test.png', format: :jpeg, quality: :high, search: 3)
end
```

### SSIM

> The structural similarity (SSIM) index is a method for predicting the perceived quality of digital television and cinematic pictures, as well as other kinds of digital images and videos - [Structural similarity](https://en.wikipedia.org/wiki/Structural_similarity)

- http://www.cns.nyu.edu/~lcv/ssim/