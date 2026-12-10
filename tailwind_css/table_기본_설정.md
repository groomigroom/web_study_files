Tailwind CSS에서 border-collapse: separate; border-spacing: 0;을 설정하려면<br>
border-separate와 border-spacing-0 클래스를 함께 사용하면 됩니다.
```html
<table class="border-separate border-spacing-0">
  <!-- ... -->
</table>
```
* border-separate: border-collapse: separate;를 적용합니다.
* border-spacing-0: border-spacing: 0px; (또는 0)을 적용합니다.
테이블 셀 모서리에 border-radius를 줄 때 border-collapse 대신 이 조합을 많이 쓰게 되는데,<br>
border-separate와 border-spacing-0을 같이 넣어주면 셀 간격 없이 깔끔하게 붙으면서 모서리 둥글기도 잘 먹힙니다.
