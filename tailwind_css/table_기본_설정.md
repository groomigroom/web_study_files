Tailwind CSS에서 border-collapse: separate; border-spacing: 0;을 설정하려면 border-separate와 border-spacing-0 클래스를 함께 사용하면 됩니다. [1] (https://tailwindcss.com/docs/border-collapse), [2] (https://www.geeksforgeeks.org/html/tailwind-css-border-collapse/)
html
<table class="border-separate border-spacing-0">
  <!-- ... -->
</table>
코드를 사용할 때는 주의가 필요합니다.
• border-separate: border-collapse: separate;를 적용합니다.
• border-spacing-0: border-spacing: 0px; (또는 0)을 적용합니다. [1] (https://rudaks.tistory.com/entry/Tailwind-CSS-%EB%B2%88%EC%97%AD-border-collapse), [2] (https://tailwindcss.com/docs/border-collapse)
테이블 셀 모서리에 border-radius를 줄 때 border-collapse 대신 이 조합을 많이 쓰게 되는데, border-separate와 border-spacing-0을 같이 넣어주면 셀 간격 없이 깔끔하게 붙으면서 모서리 둥글기도 잘 먹힙니다. [1] (https://www.geeksforgeeks.org/html/tailwind-css-border-collapse/), [2] (https://tailwindcss.com/docs/border-collapse)
테이블 모서리 라운드(border-radius)나 셀 테두리(border)까지 함께 잡으려는 상황이라면 어떤 스타일을 원하시는지 알려주세요. 전체 코드 예시로 바로 맞춰드릴 수 있습니다.
