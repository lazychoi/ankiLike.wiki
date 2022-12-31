
map()은 배열의 각 요소를 함수에 전달하고 반환받은 결과를 모아 새로운 배열을 만든다. 

`배열.map( 콜백함수(요소) );`

## 예제

### 배열의 각 숫자의 제곱근 구하기

```html
<div class="display"></div>
<script>
    let numbers = [1, 4, 9];
    let roots = numbers.map(Math.sqrt);
    for(let i=0; i<roots.length; i++)
    {
        document.querySelector(".display").innerText = roots[i];
    }
</script>
```
<div class="display"></div>
<script>
    let numbers = [1, 4, 9];
    let roots = numbers.map(Math.sqrt);
    for(let i=0; i<roots.length; i++)
    {
        document.querySelector(".display").innerText = roots[i];
    }
</script>