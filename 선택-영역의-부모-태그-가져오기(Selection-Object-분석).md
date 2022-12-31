# 선택 영역의 부모 태그 가져오기(Selection Object 분석)

텍스트 모양을 바꾸려면 선택 영역의 위치를 파악하는 게 중요하다. 선택한 텍스트를 감싸고 있는 태그를 가져와야 이를 활용해 원하는 모양으로 바꿀 수 있다. 이 때 사용되는 메소드는 `window.getSelection()`이다. `document.getSelection()`과 같다.

- [mdn 문서 정의](https://developer.mozilla.org/ko/docs/Web/API/Selection) : 사용자가 선택한 범위나 현재 위치를 나타내는 `Selection` object를 반환한다. 매개변수는 없다.

아래 코드는 텍스트를 선택하고 Selection object의 여러 속성을 출력하는 예제다.

```html
<div class="container">
    <div class="item">입력 화면</div>
    <button class="item">결과 화면</button>
    <div class="input item" contenteditable="true">
        나 보기가 역겨워 가실 때에는 말 없이 고이 보내 드리오리다.<br>
        영변에 약산 진달래꽃 아름 따다 가실 길에 뿌리오리다.
    </div>
    <div class="display item"></div>
</div>
<script>
    const input = document.querySelector(".input");
    const display = document.querySelector(".display");
    const btn = document.getElementsByTagName("button");
    let selected = window.getSelection();
    btn[0].addEventListener("click", () => 
    {
        console.log(selected);
        display.innerHTML = '부모 태그 => ' + selected.anchorNode.parentElement.tagName + '<br>';
        display.innerHTML += 'anchorNode => ' + selected.anchorNode + '<br>';
        display.innerHTML += 'anchorNode.data => ' + selected.anchorNode.data + '<br>';
        display.innerHTML += 'anchorNode.nextSibling => ' + selected.anchorNode.nextSibling + '<br>';
        display.innerHTML += 'focusNode => ' + selected.focusNode + '<br>';
        display.innerHTML += 'focusNode.data => ' + selected.focusNode.data + '<br>';
        display.innerHTML += 'anchorOffset => ' + selected.anchorOffset + '<br>';
        display.innerHTML += 'focusOffset => ' + selected.focusOffset + '<br>';
        display.innerHTML += 'isCollapsed => ' + selected.isCollapsed + '<br>';
    });
</script>
```
<img width="1129" alt="Screenshot 2022-12-31 오후 3 06 26" src="https://user-images.githubusercontent.com/8787919/210126973-b50f36a0-6c5d-4064-ae52-9f2f737c8aa8.png">

selection object는 아래처럼 구성되어 있다.

```
> anchorNode: text     // 선택 시작 지점의 노드를 반환한다. 선택하지 않으면 null을 반환한다. 
  anchorOffset: 37     // 선택 시작 지점을 숫자로 반환한다. anchorNode가 텍스트일 경우 선택 시작 지점보다 앞에 있는 문자의 개수를 반환한다. anchorNode가 element일 경우 선택 시작 지점보다 앞에 있는 childNode의 개수를 반환하다.
> baseNode: text       // anchorNode와 같다.(MDN 페이지에서는 삭제되었다)
  baseOffset: 37
> extentNode: text     // focusNode와 같다.(MDN 페이지에서는 삭제되었다)
  extentOffset: 12
> focusNode: text      // 선택 끝 지점의 노드를 반환한다. 선택하지 않으면 null을 반환한다. 
  focusOffset: 12      // 
  isCollapsed: false   // anchorNode와 focusNode가 다르면 false, 같으면 true
  rangeCount: 1        // Selection object가 갖고 있는 Range 객체의 개수
  type: "Range"        // 선택 이벤트가 없으면 None, isCollapsed(true -> Caret, false -> Range)
> [[Prototype]]: Selection
```

이상하게 anchorOffset의 위치가 37이다. selection을 콘솔에서 확인하니 아래처럼 앞에 9개의 문자가 입력되어 있다(\n은 한 글자로 계산되었다).

`"\n        나 보기가 역겨워 가실 때에는 말 없이 고이 보내 드리오리다."`

영문을 몰라 html 코드를 자세히 보니 가독성 좋게 하려고 엔터키와 들여쓰기한 게 원인이란 걸 알았다. 아래처럼 html 코드를 수정하니 anchorOffset은 28, focusOffset은 3으로 출력된다.

`<div class="input item" contenteditable="true">나 보기가 역겨워 가실 때에는 말 없이 고이 보내 드리오리다.<br>영변에 약산 진달래꽃 아름 따다 가실 길에 뿌리오리다.</div>`
