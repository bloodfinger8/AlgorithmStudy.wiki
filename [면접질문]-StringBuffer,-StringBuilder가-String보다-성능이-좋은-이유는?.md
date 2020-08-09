## String, StringBuffer, StringBuilder의 특징

<table>
    <tr>
        <td width=100 ></td>
        <td width=200 style="text-align:center">String</td>
        <td width=200>StringBuffer</td>
        <td width=200>StringBuilder</td>
    </tr>
    <tr>
        <td>공통점</td>
        <td colspan="3">문자열을 처리하기 위한 클래스</td>
    </tr>
    <tr>
        <td rowspan="3">차이점</td>
        <td>String 객체는 immutable하다. 즉 한번 생성이 되면 변경이 불가능하다. </td>
        <td colspan="2"> 가변크기의 배열을 사용한다. </td>
    </tr>
    <tr>
        <td>-</td>
        <td>동기화를 지원하므로 멀티스레드 환경에서 권장한다.</td>
        <td>동기화를 지원하지 않으므로 단일스레드 환경에서 권장한다.</td>
    </tr>
</table>
<br/>

## String이 상대적으로 성능이 떨어지는 이유
String 클래스는 덧셈연산에서 연산을 수행할 때마다 두 문자열을 모두 읽고 새로운 메모리를 할당하기 때문에 상대적으로 성능이 떨어진다.<br/>
~~~java
String a = "a";
String b = "b";
a = a + b;
~~~ 
위의 연산을 수행했을 때 String은 a가 참조하고 있는 메모리에 a+b의 연산 결과를 저장하는 것이 아니라 새로운 String 인스턴스를 생성하여 a가 참조하게 한다. 
이전의 a가 참조하던 공간은 무용지물이 되고 후에 가비지 컬렉션에 의해 처리된다. 문자열 연산이 많을 수록 String을 사용하는 것이 비효율적이다.<br/>
<br/>

StringBuffer, StringBuiler 클래스는 append()메소드를 사용하여 남아있는 공간에 문자열이 들어갈 크기가 있다면 그대로 삽입한다. 

![참조](https://cjh5414.github.io/why-StringBuffer-and-StringBuilder-are-better-than-String/)