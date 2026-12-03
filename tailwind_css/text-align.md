```
Tailwind CSS에서는 text-left, text-center, text-right, text-justify, text-start, text-end
유틸리티 클래스를 사용해서 텍스트를 정렬해요.
자세한 클래스 목록과 반응형 적용법은 Tailwind CSS text-align 문서에서 확인할 수 있어요.
[1] (https://tailwindcss.com/docs/text-align)
```

# 기본 정렬 클래스

* text-left: text-align: left; (왼쪽 정렬)
* text-center: text-align: center; (가운데 정렬)
* text-right: text-align: right; (오른쪽 정렬)
* text-justify: text-align: justify; (양쪽 정렬)
* text-start: text-align: start; (문서 방향 기준 시작점 정렬)
* text-end: text-align: end; (문서 방향 기준 끝점 정렬)

# 사용 예시

```html
<p class="text-left">왼쪽 정렬 텍스트</p>
<p class="text-center">가운데 정렬 텍스트</p>
<p class="text-right">오른쪽 정렬 텍스트</p>
<p class="text-justify">양쪽 정렬 텍스트</p>
```

# 반응형 적용
```
md:, lg: 같은 브레이크포인트 접두사를 붙이면 화면 크기에 따라 정렬을 바꿀 수 있어요.
html
<p class="text-center md:text-left">모바일은 가운데, 중간 화면 이상은 왼쪽 정렬</p>
```
