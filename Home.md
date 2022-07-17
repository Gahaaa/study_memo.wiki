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











