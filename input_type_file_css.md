```
<input type="file"> 태그는 브라우저마다 기본 디자인이 고정되어 있어 직접 CSS를 입히기 어렵습니다.
기존 input 태그는 화면에서 숨기고, <label> 태그를 버튼처럼 꾸민 뒤 자바스크립트로 파일명을
띄우는 방식을 가장 많이 사용합니다.
```
# 1. HTML 구조

* 파일명을 보여줄 영역(.file-name), 버튼 역할을 할 <label>, 그리고 실제로 파일을 받을 <input>을 묶어줍니다.

```html
<div class="file-box">
  <span class="file-name">선택된 파일 없음</span>
  <label for="file-upload" class="file-btn">파일 찾기</label>
  <input type="file" id="file-upload" class="file-input">
</div>
```
* for속성과의 id` 값을 똑같이 맞춰야 라벨을 클릭했을 때 파일 창이 열립니다.

# 2. CSS 스타일링

* input을 display: none으로 숨기고, 나머지 요소들을 원하는 디자인으로 꾸밉니다.
```css
.file-box {
  display: inline-flex;
  align-items: center;
  gap: 10px;
}

/* 파일명이 표시될 영역 */
.file-name {
  display: inline-block;
  width: 220px;
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 6px;
  background-color: #f9f9f9;
  color: #555;
  font-size: 14px;
  /* 파일명이 길어질 경우 말줄임(...) 처리 */
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

/* 커스텀 업로드 버튼 */
.file-btn {
  padding: 8px 16px;
  background-color: #4f46e5;
  color: #fff;
  font-size: 14px;
  font-weight: 500;
  border-radius: 6px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.file-btn:hover {
  background-color: #4338ca;
}

/* 기본 input 숨기기 */
.file-input {
  display: none;
}
```
# 3. JavaScript (파일명 표시)

* 기본 input을 숨기면 선택한 파일 이름도 같이 안 보이게 되므로, 파일이 선택될 때마다 이름을 읽어와 화면에 띄워줍니다.

```javascript
const fileInput = document.getElementById('file-upload');
const fileNameDisplay = document.querySelector('.file-name');

fileInput.addEventListener('change', function(event) {
  const files = event.target.files;
  
  if (files.length > 0) {
    // 선택한 파일의 이름을 텍스트로 삽입
    fileNameDisplay.textContent = files[0].name;
    fileNameDisplay.style.color = '#111';
  } else {
    // 파일 선택을 취소했을 때
    fileNameDisplay.textContent = '선택된 파일 없음';
    fileNameDisplay.style.color = '#555';
  }
});
```

# 💡 팁: JS 없이 버튼만 간단히 꾸미고 싶다면?
```
파일명 표시 영역을 따로 만들지 않고 기본 파일명 텍스트를 그대로
쓰면서 버튼 디자인만 바꾸고 싶다면 최신 CSS의
::file-selector-button 가상 요소를 사용할 수도 있습니다.
```
```css
input[type="file"]::file-selector-button {
  padding: 8px 16px;
  background-color: #4f46e5;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  margin-right: 10px;
}
```
# html 틀
```html
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    #imgFile::file-selector-button {
      height: 30px; 
      border: 5px solid #333;
      border-radius: 5px;
    }
  </style>
</head>
<body>
  <input type="file" name="imgFile" id="imgFile">
</body>
</html>
```
