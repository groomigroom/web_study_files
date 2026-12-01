Tailwind CSS에서는 z-* 유틸리티 클래스를 사용해 요소의 z-index를 설정합니다. 자세한 내용은 Tailwind CSS 공식 문서에서 확인할 수 있습니다. [1] (https://tailwindcss.com/docs/z-index), [2] (https://dev-astra.tistory.com/609)

1. 기본 클래스

• 숫자 값: z-0, z-10, z-20, z-30, z-40, z-50 등 (z-<number> 형태)
• 음수 값: 앞에 -를 붙입니다. 예: -z-10, -z-50
• 자동 값: z-auto (z-index: auto) [1] (https://v3.tailwindcss.com/docs/z-index), [2] (https://uxdev.org/blog/298-tailwindcss-z-index/), [3] (https://tailwindcss.com/docs/z-index)
html
<div class="relative z-10">앞에 배치</div>
<div class="relative -z-10">뒤에 배치</div>
<div class="relative z-auto">자동 순서</div>
코드를 사용할 때는 주의가 필요합니다.

2. 임의의 값 (Arbitrary Value)

기본 목록에 없는 숫자를 쓰려면 대괄호 []를 사용합니다. [1] (https://v3.tailwindcss.com/docs/z-index)
html
<div class="relative z-[100]">z-index: 100</div>
<div class="relative z-[9999]">z-index: 9999</div>
코드를 사용할 때는 주의가 필요합니다.
CSS 변수를 쓸 때는 z-(<custom-property>) 형태도 지원됩니다 (예: z-(--my-z)). [1] (https://tailwindcss.com/docs/z-index)

3. 반응형 및 상태 접두사

브레이크포인트나 상태 접두사를 앞에 붙일 수 있습니다. [1] (https://tailwindcss.com/docs/z-index), [2] (https://v3.tailwindcss.com/docs/z-index)
html
<div class="relative z-10 md:z-50 hover:z-30">반응형·호버 z-index</div>
코드를 사용할 때는 주의가 필요합니다.
참고: z-index는 position이 static이 아닌 요소(relative, absolute, fixed, sticky 등)나 플렉스·그리드 아이템, 스태킹 컨텍스트(stacking context) 상황에서 의도대로 동작합니다. [1] (https://www.youtube.com/watch?v=iLLRIFtVvP0), [2] (https://velog.io/@myday0827/CSS-%EC%9A%94%EC%86%8C-%EA%B2%B9%EC%B9%98%EA%B8%B0)
원하시는 Tailwind 버전(v3 또는 v4)이나 사용하려는 상황(모달·헤더 겹침, 커스텀 테마 설정 등)을 알려주시면 더 구체적인 예시를 보여드릴 수 있습니다.
