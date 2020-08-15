위의 세가지 모두 키(key)에서 값(value)으로의 대응 관계가 있고 키를 기준으로 순회할 수 있다. 이 클래스들의 가장 큰 차이점은 시간복잡도와 키가 놓이는 순서에 있다.

## Hashmap
검색과 삽입에 O(1)의 시간이 소요된다. 그렇지만 키를 기준으로 순회할 때 키의 순서는 무작위로 섞여 있다. 그리고 이 클래스의 구현은 연결리스트로 이루어진 배열로 되어있다. 

## TreeMap
검색과 삽입에 O(log N)의 시간이 소요된다. 키는 정렬되어 있으므로 정렬된 순서로 키를 순회할 수 있다. 즉, 키는 반드시 Comparable 인터페이스를 구현하고 있어야한다.

## LikedHashMap
검색과 삽입에 O(1)의 시간이 소요된다. 키는 삽입된 순서대로 정렬되어 있고, 양방향 연결 버킷(double-linked bucket)으로 구현되어 있다.

아래의 함수에 HashMap, LinkedHashMap, TreeMap을 인자로 넘긴다고 생각했을때,
~~~java
void insertAndPrint(AbstractMap<Integer, String> map){
    int[] array = {1, -1, 0};
    for(int x : array){
        map.put(x, Integer.toString(x));
    }
    for(int k: map.keySet()){
        System.out.print(k + " , ");
    }
}
~~~

다음과 같은 결과가 출력된다.<br/>
HashMap : 임의의 순서<br/>
LinkedHashMap : 1, -1, 0<br/>
TreeMap : -1, 0, 1<br/>
<br/>
<br/>
일반적으로 별다른 이유가 없으면 HashMap을 사용하는 것이 빠르고 오버헤드가 적다. 삽입한 순서대로 키 정보를 얻고 싶다면 LinkedHashMap을 사용하면 되고, 실제적인 순서대로 키 정보를 얻고 싶다면 TreeMap을 사용하면 된다.
