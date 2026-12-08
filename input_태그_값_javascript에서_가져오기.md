<form> 태그 없이도 DOM 선택자로 <input> 요소를 찾은 뒤 .value 속성을 읽으면 입력값을 바로 가져올 수 있습니다. [1] (https://ludeno-studying.tistory.com/77), [2] (https://wonisdaily.tistory.com/153)

1. id로 가져오기 (가장 흔함)

html
<input type="text" id="username">
<button type="button" id="btn">확인</button>

<script>
  const btn = document.getElementById("btn");
  btn.addEventListener("click", () => {
    const value = document.getElementById("username").value;
    console.log(value);
  });
</script>
코드를 사용할 때는 주의가 필요합니다.

2. querySelector로 가져오기

CSS 선택자를 그대로 쓸 수 있어 편합니다.
javascript
// id가 username인 요소
const byId = document.querySelector("#username").value;

// class가 user-input인 첫 번째 요소
const byClass = document.querySelector(".user-input").value;

// name 속성이 email인 요소
const byName = document.querySelector('input[name="email"]').value;
코드를 사용할 때는 주의가 필요합니다.

3. 여러 개를 한 번에 가져올 때 (querySelectorAll)

javascript
const inputs = document.querySelectorAll(".score-input");
const values = Array.from(inputs).map((el) => el.value);
코드를 사용할 때는 주의가 필요합니다.

주의할 점

• 실행 시점: <script>가 <input>보다 위에 있다면 DOMContentLoaded 안에서 실행하거나 <script defer>를 써야 요소를 찾습니다.
• 체크박스/라디오: 선택 여부를 보려면 .value 대신 .checked를 확인해야 합니다.
• 입력 중 실시간 반영: 버튼 클릭이 아니라 타이핑할 때마다 값을 읽으려면 input 이벤트(addEventListener("input", ...))를 쓰면 됩니다.
원하시는 동작 시점 (버튼 클릭, 실시간 입력, 포커스 벗어남 등)이나 input 타입 (텍스트, 체크박스, 숫자 등)을 알려주시면 상황에 딱 맞는 코드를 바로 짜드릴게요.
