# 2022년 7월 스터디

## section2
> 예제1<br>
### **addEventListener()**


***
ele.addEventListener('click', callback, false)<br>
* 이벤트 타입
* 콜백함수
* 이벤트 버블(false), 이벤트 캡처(true)<br><br>

_Capturing : 이벤트가 발생한 target element의 최상위 부모부터 target element까지 순차적으로 내려오면서 이벤트가  전달_<br>
_Bubbling : 이벤트가 발생한 target element부터 최상위 부모까지 순차적으로 올라가면서 이벤트가 전달되는 방식_<br>

> 예제2<br>
### **Array.from()**


***
### **forEach문**


***
foreach 반복문은 오직 Array 객체에서만 사용가능<br>
3개의 인수를 가지는 콜백 함수가 존재<br><br>
array.forEach(callback(**currentElement, index, array**) {
//...로직 작성
});<br>
* **currentElement** : 현재 배열의 요소
* **index** : 현재 배열 요소의 인덱스
* **array** : 반복되는 배열(forEach문을 호출한 배열)<br><br>





## section4
> 예제1<br>

### **Javascript 높이, 너비**

***
1. **offsetWidth, offsetHeight**<br>
padding, border 값을 포함한 컨텐츠의 높이(margin 포함x)<br><br>
2. **clientWidth, clientHeight**<br>
컨텐츠 높, 너비과 padding 값만 적용한다.(offsetWidth, offsetHeight에서 border만 포함x) <br><br>
3. **scrollWidth, scrollHeight**<br>
컨텐츠 안에 숨겨진 스크롤 영역까지 계산한다.<br><br>
![img](https://cdn.filestackcontent.com/sb1RfRCsSUSvviKubjsU)



<br><br>



### Javascript ClassList

***
1. 추가
**Element.classList.add**


2. 삭제
**Element.classList.remove**


3. 토글
**Element.classList.toggle**


4. hasClass()
=**.classList.contains**




[classList 더 보기](https://velog.io/@moonsemi1230/%EC%9E%90%EB%B0%94%EC%8A%A4%ED%81%AC%EB%A6%BD%ED%8A%B8-%EC%8A%A4%ED%84%B0%EB%94%94Review-classList)
<br>
<br>

### **node list**

***


노드 리스트는 **queryselectorAll()** 메소드나 childNode 프로퍼티의 값으로 반환되는 객체

이 객체는 HTML 문서와 같은 순서로 문서 내의 모든 노드를 리스트 형태로 저장

_***queryselectorAll**():동일하며 선택자를 선택하여 배열과 비슷한 객체인 nodeList를 반환합니다. 반환객체가 nodeList이기에 for문 또는 forEach문을 사용합니다._

<br>
<br>

## section5   [*참고](https://chpofo.tistory.com/44)
<br>

### getBoundingClientRect()

***

뷰포트를 기준으로 요소의 크기와 위치를 반환한다.(위치 정보를 [DOMRect] 객체로 제공)

<br>
<br>

### addEventListener() wheel이벤트와 scroll이벤트

***
**wheel이벤트**
<br>

1. 사용자가 마우스 휠을 돌릴때 이벤트를 발생시킨다.
2. 현재 파이어폭스 브라우저를 제외한 모든 브라우저가 mousewheel 이라는 이름으로 이벤트를 지원한다.
파이어폭스는 DOMMouseScroll 이벤트가 대신한다.
3. DOM level 3에서는 wheel 이라는 이름으로 이벤트를 제안한다.
4. mousewheel 이벤트 핸들러의 이벤트 객체에는 wheelDelta 프로퍼티가 존재한다.
5. wheelDelta 프로퍼티는 마우스휠이 얼마나 회전했는지 나타낸다.
6. 윗쪽으로 한칸 돌리면 wheelDelta의 값은 120 delta, 아랫쪽으로 한칸 돌리면 -120 delta
7. 사파리와 크롬은 wheelDeltaX, wheelDeltaY(회전축이 두개일때 가로로 휠을 돌렸을때, 세로로 돌렸을때)를 지원한다. wheelDelta == wheelDeltaY
8. 파이어폭스에서는 wheelDelta를 대신하여 detail 프로퍼티를 사용한다. detail에 -30을 곱해야 wheelDelta와 값이 같아진다.
9. Dom level 3의 wheel 이벤트 핸들러의 이벤트 객체는 deltaX, deltaY, deltaZ 프로퍼티를 갖는다. mouseWheel 이벤트의 값과 부호 방향을 맞추려면 프로퍼티 값에 -120을 곱해야 한다.
10. mouseWheel 이벤트를 사용하여 문서를 컨트롤 할 경우, 스크롤 양이나 방향을 컨트롤 할 수 있는 장점이 있으나, 현 시점에서 브라우저 별 분기처리가 필요하고, 향후 DOM level 3에서 이벤트 이름이 바뀔 가능성이 있다.
<br>
<br>

**스크롤 이벤트**
<br>

1. 뷰포트와 문서의 크기의 차이로 인해 스크롤바가 발생한다.
2. scrollLeft, scrollTop 프로퍼티가 있다.
3. 위의 두 프로퍼티는 요소의 스크롤바의 위치를 반환한다.
4. document.documentElement에서 scrollLeft, scrollTop 프로퍼티를 이용하려면 문서의 "body" 요소에서 불러와야 한다.
5. 문서의 위치를 이동해야 할때 window객체의 scrollTo() 혹은 scroll() 메서드를 이용하여 스크롤바를 컨트롤 할 수 있다.
6. window 객체에는 scrollBy(), scrollTo(), scroll(), scrollWidth(), scrollHeight(), scrollIntoVIew()등의 메서드가 있다.
7. scrollBy() : scroll() 혹은 scrollTo()와 비슷하지만, 전달인자를 현재 스크롤바 오프셋에 더하여 이동시킨다.
8. scroll(),scrollTo() : 전달인자의 오프셋으로 스크롤바를 이동시킨다.
9. scrollWidth(), scrollHeight() : 요소에 내용 영역과 패딩, overflow:hidden 되어 가려진 내용을 합친 크기 [scrollWidth()](https://developer.mozilla.org/en-US/docs/Web/API/Element.scrollWidth), [scrollHeight()](https://developer.mozilla.org/en-US/docs/Web/API/Element.scrollHeight)
10. scrollIntoView() : 호출한 요소가 뷰포트 안에 노출되도록 보장한다. 전달인자는 true, false 이며, 기본값은 true 이다. 뷰포트 상단에 요소의 상단 가장자리를 가능한 붙인다. false는 하단 가장자리를 붙인다. 앵커 링크를 이용하는 경우와 동작이 비슷하다.

## section6
> step2
<br>

### string()

***
**sting** 문자열 선언

`let todayDate = String(date.getFullYear()) + String(date.getMonth() + 1) + String(date.getDate());`

**string.indexOf(searchvalue, position)**

* 찾는 문자열이 없으면 -1을 리턴합니다.
* 문자열을 찾을 때 대소문자를 구분합니다.

```
const str = "abab";

document.writeln(str.indexOf('ab')); // 0
document.writeln(str.indexOf('ba')); // 1
document.writeln(str.indexOf('abc')); // -1
document.writeln(str.indexOf('AB')); // -1
```
<br>


**string.split(separator, limit)**

문자열을 'separator'로 잘라서, 'limit' 크기 이하의 배열에 잘라진 문자열을 저장하여 리턴합니다.

<br>

1. 파라미터 입력 안 했을시
* 문자열 전체를 length 1인 배열에 담아서 리턴

2. separator=" "
* eparator로 " "(스페이스)를 지정하면, 문자열을 구분자로 잘라서각각의 잘라진 조각들을 배열에 저장하여 리턴

3. separator=""
* 문자열을 각각의 문자별로 잘라서, 한 글자씩(공백 포함) 배열에 저장하여 리턴

4. 특정 구분자로 잘라서 배열에 담기
* .split(","); ,기준으로 배열에 저장하여 리턴

<br>

### transition
*** 

**transition:property duration delay timing-function**

|트렌지션 속성|설명|
|------|---|
|transition-property|변화를 적용할 CSS속성을 지정 <br> transition-property 로 지정된 CSS 속성은 이후 변화가 있을 때마다 transition 조건에 영향을 받음|
|transition-duration|변화가 시작된 시점부터 끝날 시점까지의 시간을 지정|
|transition-delay|변화를 시작할 시간 지정|
|transition-timing-function|변화 속도의 패턴을 지정|


![property](https://t1.daumcdn.net/cfile/tistory/2513394A54FE935B26)
![property](https://t1.daumcdn.net/cfile/tistory/21698F4A54FE935B0A)

<br>

### 접두사(prefix)
***

transition/transform/border-radius/text-shadow/box-shadow/background:linear-gradient 등에 사용

|접두사|설명|
|------|---|
|-webkit-|사파리, 크롬 - 웹키트 방식 브라우저용|
|-moz-|모질라, 파이어폭스 - 게코 방식 브라우저용|
|-o-|오페라 브라우저|
|ms-|마이크로소프트 인터넷 익스플로러|

**사용 순서** <br>
각 브라우저 접두사를 붙인 속성을 먼저 쓰고 표준이 정해진 후 사용할 **표준 속성을 맨 마지막**에 사용한다.

**접두사 자동 붙이기**

[prefix-free](https://projects.verou.me/prefixfree/)

[autoprefixer](https://autoprefixer.github.io/)

<br>
<br>

### JavaScript typeof연산자
*** 

`typeof(variable)`
`typeof variable`

ariable에는 데이터 또는 변수가 들어감

* undefined : 변수가 정의되지 않거나 값이 없을 때
* number : 데이터 타입이 수일 때
* string : 데이터 타입이 문자열일 때
* boolean : 데이터 타입이 불리언일 때
* object : 데이터 타입이 함수, 배열 등 객체일 때
* function : 변수의 값이 함수일 때
* symbol : 데이터 타입이 심볼일 때

## section7


### CSS : Position sticky
***

sticky 영역의 x 또는 y 위치값이 설정한 위치에 도달하기 전까지는 **static**, 도달 이후에는 **fixed**처럼 행동

<br>

`필수설정`

`1. top, bottom, left, right들 중에 하나이상`
<br>
`2. Safari에서 -webkit-sticky 속성을 추가`

<br>

`작동 안 되는 이유`

`1. overflow: hidden, overflow: scroll,overflow: auto 들어가 있으면 안 됨`
<br>
`2. sticky 속성을 갖는 엘리먼트의 부모 노드는 반드시 height가 설정(% 동작 안 함)`


## section9

### toFixed
***

`numObj.toFixed([소수 부분의 자릿수])`

소수점 뒤에 나타날 자릿수. 0 이상 100 이하의 값을 사용가능, 
<br>
구현체에 따라 더 넓은 범위의 값을 지원할 수도 있음. 값을 지정하지 않으면 0을 사용함.

<br>
<br>

### Canvas
***

**Canvas 화면 지우기**
<br>
clearRect :캔버스안에서 특정 영역을 지울 때 사용하는데, x = 0, y = 0, w = width, h = height로 설정하면 캔버스의 전체영역을 지울 수 있게됨
`.clearRect(0, 0, imgWidth, imgHeight);`

<br>

**Cnavas 이미지 그리기**
<br>
drawImage : 이미지를 그려주기 위해 먼저 new Image 로 객체를 생성한 뒤 onload로 이미지를 로딩한 후에 캔버스에서 이미지를 그릴 수 있음
`.drawImage(image ,canvas_x, canvas_y,canvas_width,canvas_height)`

<br>

## section10






























