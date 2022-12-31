
map()은 배열의 각 요소를 함수에 전달하고 반환받은 결과를 모아 새로운 배열을 만든다. 

`배열.map( 콜백함수(요소) );`

## [기본 예제] 배열 각 숫자의 제곱근 구하기

```javascript
let numbers = [1, 4, 9];
let roots = numbers.map(Math.sqrt);
for(let i=0; i<roots.length; i++)
{
    console.log(roots[i]);
}
// 결과
// 1
// 2
// 3
```

## [프로젝트 활용] html 폰트 드롭다운 목록 만들기

html 파일에서 select >> option 태그를 넣지 않고 자바스크립트 코드로 만들어 넣으면 필요할 때마다 바꾸기 편리하다.

```html
<select name="" id="fontName" class="option-button"></select>
```

```javascript
// 드롭다운 목록에 넣을 폰트명을 배열에 담는다.(구글 웹폰트를 사용해 CSS 파일에 import 되어 있어야 한다.)
const fontList = [ "Dancing Script", "Dongle", "East Sea Dokdo", 
        "Kdam Thmor Pro", "Nanum Myeongjo", "Noto Sans KR", "Single Day", 
        "Arial", "Verdana", "Times New Roman", "Garamond", 
        "Georgia", "Courier New", "cursive"];

const fontName = document.getElementById("fontName");

fontList.map( (value) => 
{
    let option = document.createElement("option"); // <option></option>
    option.value = value;                          // <option value="Noto Sans KR"></option>
    option.innerHTML = value;                      // <option value="Noto Sans KR">Noto Sans KR</option>
    fontName.appendChild(option);                  // <select name="" id="fontName" class="option-button"><option...... </option> </select>
});
```

## [프로젝트 활용] html 폰트 사이즈 드롭다운 목록 만들기

```html
<select name="" id="fontSize" class="option-button"></select>
```

```javascript
const fontSizeRef = document.getElementById("fontSize");

// 폰트 크기 드롭다운 버튼에 숫자 크기(1~7) 추가
    for( let i=1; i<=100; i++){
    let option = document.createElement("option");
    option.value = i;
    option.innerHTML = i;
    fontSizeRef.appendChild(option);
}
// 기본 폰트 크기 설정
fontSizeRef.value = 16;
```