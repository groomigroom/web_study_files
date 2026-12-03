Tailwind CSS에서는 text-left, text-center, text-right, text-justify, text-start, text-end 유틸리티 클래스를 사용해서 텍스트를 정렬해요. 자세한 클래스 목록과 반응형 적용법은 Tailwind CSS text-align 문서에서 확인할 수 있어요. [1] (https://tailwindcss.com/docs/text-align)

기본 정렬 클래스

• text-left: text-align: left; (왼쪽 정렬)
• text-center: text-align: center; (가운데 정렬)
• text-right: text-align: right; (오른쪽 정렬)
• text-justify: text-align: justify; (양쪽 정렬)
• text-start: text-align: start; (문서 방향 기준 시작점 정렬)
• text-end: text-align: end; (문서 방향 기준 끝점 정렬) [1] (https://yslifenotes.tistory.com/94), [2] (https://tailwindcss.com/docs/text-align)

사용 예시

html
<p class="text-left">왼쪽 정렬 텍스트</p>
<p class="text-center">가운데 정렬 텍스트</p>
<p class="text-right">오른쪽 정렬 텍스트</p>
<p class="text-justify">양쪽 정렬 텍스트</p>
코드를 사용할 때는 주의가 필요합니다.

반응형 적용

md:, lg: 같은 브레이크포인트 접두사를 붙이면 화면 크기에 따라 정렬을 바꿀 수 있어요. [1] (https://tailwindcss.com/docs/text-align)
html
<p class="text-center md:text-left">모바일은 가운데, 중간 화면 이상은 왼쪽 정렬</p>
코드를 사용할 때는 주의가 필요합니다.
정렬하려는 대상이 일반 텍스트(인라인/블록 문장)인지, 아니면 div 박스나 버튼 같은 요소 자체인지 알려주시면 딱 맞는 방법(예: mx-auto나 flex)으로 안내해 드릴게요.
