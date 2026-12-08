# 이재연 202630125

## 12월8일(13주차)
### 정렬 알고리즘

#### 개념
퀵 정렬은 기준이 되는 값(Pivot)을 선택하고, 기준값보다 작은 데이터와 큰 데이터를 두 그룹으로 나누어 정렬하는 알고리즘입니다.
1. 구현
```py
def quick_sort(arr):
    n = len(arr)

    if n <= 1:
        return arr

    pivot = arr[n // 2]
    left = []
    right = []

    for num in arr:
        if num < pivot:
            left.append(num)
        elif num > pivot:
            right.append(num)

    return quick_sort(left) + [pivot] + quick_sort(right)


# 비정렬 데이터
data = [64, 34, 25, 12, 22, 11, 90, 80, 76, 50]

data_foo = data.copy()

sorted_data = quick_sort(data_foo)

print("before:", data)
print("after:", sorted_data)
```
2. 결과
```py
before: [64, 34, 25, 12, 22, 11, 90, 80, 76, 50]
after: [11, 12, 22, 25, 34, 50, 64, 76, 80, 90]
```

## 12월3일(12주차)
### 기본 정렬 알고리즘의 원리와 구현

#### 개념
1. 선택 정렬(Selection Sort)
배열에서 가장 작은 값을 찾아 현재 위치의 값과 교환하면서 정렬하는 방법이다. 배열의 앞에서부터 순서대로 정렬해 나간다.
2. 삽입 위치 찾기(Insertion Position)
새로운 데이터를 정렬된 배열의 어느 위치에 넣어야 하는지 찾는 방법이다. 새 데이터보다 큰 첫 번째 값의 인덱스를 반환하며, 없으면 배열의 맨 뒤 위치를 반환한다.
3. 삽입 정렬 (Insertion Sort)
개념: 배열의 데이터를 하나씩 꺼내 이미 정렬된 배열의 알맞은 위치에 삽입하는 방법이다. 새로운 데이터를 삽입할 때마다 정렬된 상태를 유지한다.

2.구현
```py
def selection_sort(arr):
    for i in range(len(arr)-1):
        min_idx = i

        for j in range(i+1, len(arr)):
            if arr[j] < arr[min_idx]:
                min_idx = j

        arr[i], arr[min_idx] = arr[min_idx], arr[i]

    return arr

arr = [5, 2, 9, 1, 15, 6]
print(selection_sort(arr))
```
결과
```py
[1, 2, 5, 6, 9, 15]
```
구현
```py
def insertion_sort(arr, data):
    find_index = 1

    for i in range(0, len(arr)):
        if arr[i] > data:
            find_index = i
            break

    if find_index == 1:
        return len(arr)

    return find_index


before = [31, 5, 19, 12, 15]
after = []

print("before:", before)

for i in range(len(before)):
    data = before[i]
    index = insertion_sort(after, data)
    after.insert(index, data)

    print("after:", after)
```
결과
```py
before: [31, 5, 19, 12, 15]
after: [31]
after: [5, 31]
after: [5, 19, 31]
after: [5, 12, 19, 31]
after: [5, 12, 15, 19, 31]
```


## 11월26일(11주차)
### call_back구현

1. 개념
다른 함수에 재료(인자)로 넘겨져서, 그 함수 안에서 나중에 실행되는 함수입니다.
카페에서 진동벨을 받는 것과 똑같습니다.
1. 등록 (전달): 손님이 주문하면서 진동벨(콜백 함수)을 직원(메인 함수)에게 맡깁니다.
2. 작업 수행: 직원이 음료를 만듭니다. 손님은 기다리는 동안 다른 일을 할 수 있습니다.
3. 호출 (실행): 음료가 완성되면 직원이 진동벨을 누릅니다(콜백 함수 실행).

2. 구현
```py
import threading

def alarm():
    print("⏰ 2초 끝! 라면 익었습니다!")

print("1. 라면 물 올림 (2초 타이머 시작)")
threading.Timer(2.0, alarm).start()  # 2초 뒤에 alarm 실행 예약

print("2. 기다리는 동안 유튜브 시청 중...")  # 2초 안 기다리고 바로 실행됨

```
결과
```py
1. 라면 물 올림 (2초 타이머 시작)
2. 기다리는 동안 유튜브 시청 중...
(2초 뒤)
⏰ 2초 끝! 라면 익었습니다!

```

## 11월19일(10주차)
### 그래프구현(graph)

1. 개념
그래프(Graph)
그래프는 정점(Vertex)과 간선(Edge)으로 구성된 자료구조입니다.
정점(Vertex): 그래프에서 각각의 점
간선(Edge): 정점과 정점을 연결하는 선

2. 구현
```py
class graph:
    def __init__(self, size):
        self.SIZE = size
        self.graph = [[0 for _ in range(size)] for _ in range(size)]

G1 = graph(3)

G1.graph[0][1] = 1
G1.graph[1][0] = 1

for row in G1.graph:
    print(row)
```
결과
```py
[0, 1, 0]
[1, 0, 0]
[0, 0, 0]
```

## 11월12일(9주차)
### 이진트리(Binary Tree) 자료구조의 구현

1. 개념
이진 트리는 하나의 노드가 최대 2개의 자식 노드(왼쪽, 오른쪽)를 갖는 비선형 자료구조이다.
각 노드는 데이터와 왼쪽·오른쪽 자식 노드를 가리키는 포인터로 구성되며, 계층적인 데이터 구조를 표현한다.

2. 이진 트리 구조 개념도
```py
             [ A ]
            /     \
         Left     Right
          /         \
        [ B ]       [ C ]
        /   \       /   \
      [ D ] [ E ] [ F ] [ G ]
```

## 11월5일(8주차)
### 큐(queue) 기본 개념

1. 기본 개념과 구조  

* 양쪽 방향 입출력:
* 인큐(Enqueue): 큐의 뒤쪽(Rear)에 새로운 데이터를 삽입하는 연산입니다.
* 디큐(Dequeue): 큐의 앞쪽(Front)에서 데이터를 꺼내(삭제) 반환하는 연산입니다.


2. 주요 연산

* Enqueue: 큐 맨 뒤에 데이터 추가
* Dequeue: 큐 맨 앞의 데이터 제거 및 반환
* Peek / Front: 삭제하지 않고 맨 앞에 있는 데이터가 무엇인지 확인
* IsEmpty: 큐가 비어있는지 확인
* IsFull: 큐가 가득 차 있는지 확인 (고정 크기 큐의 경우)



## 10월29일(7주차)
### 스텍의 기본개념

1. 기본 개념과 구조

* 의미: '쌓다', '더미'라는 뜻으로, 접시를 쌓아두거나 통에 든 감자칩을 위에서부터 하나씩 꺼내는 모습을 연상하면 쉽습니다.
* 입출구: 데이터의 삽입과 삭제가 오직 한쪽 끝(Top)에서만 일어납니다.


2. 핵심 연산

* Push (푸시): 스택의 맨 위(Top)에 새로운 데이터를 삽입하는 연산입니다.
* Pop (팝): 스택의 맨 위(Top)에 있는 데이터를 삭제(추출)하는 연산입니다.
* Peek / Top (피크/탑): 맨 위에 있는 데이터가 무엇인지 확인만 하고 삭제하지는 않는 연산입니다.
* IsFull / IsEmpty: 스택이 꽉 차 있는지 또는 비어 있는지 확인하는 상태 확인 연산입니다.

## 10월15일(6주차)
### 원형 연결리스트의 기본 개념

형 연결 리스트(Circular Linked List)는 마지막 노드가 첫 번째 노드를 가리켜 모든 노드가 원 형태로 연속되게 연결된 자료구조입니다.

* NULL 포인터가 없음: 모든 노드가 다음 노드의 주소를 가지므로 리스트의 끝을 나타내는 NULL 링크가 존재하지 않습니다.
* 무한 순회 가능: 리스트를 탐색할 때 한 노드에서 출발하여 링크를 계속 따라가면 끊어지지 않고 리스트 전체 노드를 다시 방문할 수 있습니다.
* 모든 노드 접근성: 단순 연결 리스트와 달리, 리스트 내의 어떤 노드에서 시작하더라도 다른 모든 노드에 도달할 수 있습니다.


## 10월8일(5주차)
### 단순 연결 리스트의 출력 및 노드 삽입 함수 구현

```py
class Node:
    def __init__(self):
        self.data = None
        self.link = None


def printNodes(start):
    current = start
    if current == None:
        return
    print(current.data, end = ' ')
    while current.link != None:
        current = current.link
        print(current.data, end = ' ')
    print()

def insertNode(findData, insertData):
    global memory, head, currentm, pre
    current = head
    if current.data == findData:
        node = Node()
        node.data = insertData
        node.link = head
        head = node
        return

    while current.link != None:
        pre = current
        current = current.link
        if current.data == findData:
            node = Node()
            node.data = insertData
            node.link = head
            head = node
            return

    node = Node()
    node.data = insertData
    current.link = node

# 전역 변수 선언
memory = []
head, current, pre = None, None, None
dataArray = ['다현', '정연', '쯔위', '사나', '지효']

if __name__ =="__main__":
    node = Node()
    node.data = dataArray[0]
    head = node
    memory.append(node)

    for data in dataArray[1:]:
        pre = node
        node = Node()
        node.data = data
        pre.link = node
        memory.append(node)

    printNodes(head)

    insertNode("다현", "화사")
    printNodes(head)

    insertNode("사나", "솔라")
    printNodes(head)
    
    insertNode("재남", "문별")
    printNodes(head)
```



## 노드 출력 함수
* 배열(Array)은 arr[0], arr[1]처럼 인덱스 번호를 이용해 원하는 위치에 곧바로 접근할 수 있습니다. 반면, 연결 리스트는 메모리 상에 데이터가 연속적으로 존재하지 않고 서로 링크(화살표)로만 이어져 있습니다.

## 10월1일(4주차)
### 선형 리스트
## 선형 리스트 기본
* 논리적·물리적 순서 일치: 데이터가 입력된 순서대로 메모리에 연속해서 저장됩니다.
* 순차 리스트(Ordered List): 데이터 간에 1:1의 순서 관계를 가집니다.
* 배열 구현: 주로 고정된 크기의 배열을 이용해 구현합니다.
## 선형 리스트 활용
```py
kakao = ["가나", "다라", "마바", "사아", "자차"]
temp = kakao[4]
print(kakao)
kakao.append("삽입")
print(kakao)
kakao[4] = kakao[5]
kakao[5] = temp
temp = kakao[3]
print(kakao)
kakao[3] = kakao[4]
kakao[4] = temp
print(kakao)
```
## 노드(Node) 구조의 활용
```py
class Node:
    def __init__(self):
        self.data = None
        self.link = None

node1 = Node()
node1.data = "다현"

node2 = Node()
node2.data = "정연"
node1.link = node2

node3 = Node()
node3.data = "쯔위"
node2.link = node3


node4 = Node()
node4.data = "사나"
node3.link = node4


node5 = Node()
node5.data = "지효"
node4.link = node5

print(node1.data, end=', ')
print(node1.link.data, end=', ')
print(node1.link.link.data, end=', ')
print(node1.link.link.link.data, end=', ')
print(node1.link.link.link.link.data, end=' ')

print("\n\n연결리스트 출력")
current = node1
print(current.data, end=', ')
while current.link is not None: # is not None > != None
    current = current.link
    print(current.data, end=', ')

new_node = Node()
new_node.data = "재남"
new_node.link = node3 # 쯔위 노드
node2.link = new_node

print("\n\n연결리스트 출력")
current = node1
print(current.data, end=', ')
while current.link is not None: # is not None > != None
    current = current.link
    print(current.data, end=', ')

node2.link = node3 # 쯔위 노드
del(new_node)
print("\n\n연결리스트 출력")
current = node1
print(current.data, end=', ')
while current.link is not None: # is not None > != None
    current = current.link
    print(current.data, end=', ')
```

## 9월17일(3주차)
### 파이썬 기본 출력과 리스트 인덱싱.임시 변수를 활용한 데이터 삽입 및 스왑 실습 .
## 기본출력
```py
print("hello, world")
```

## 임시 변수 활용
```py
kakao = ["가나", "다라", "마바", "사아", "자차"]
temp = kakao[4]
print(kakao)
kakao.append("삽입")
print(kakao)
kakao[4] = kakao[5]
kakao[5] = temp
temp = kakao[3]
print(kakao)
kakao[3] = kakao[4]
kakao[4] = temp
print(kakao)
```


## 9월10일(2주차)
### 마크다운 문법
# h1 태그
## h2 태그
### h3 태그
...
###### h6 태그

*이텔릭체*

**볼드**

***이텔릭+볼드***
~~취소선~~



밑줄
---

1. 감자
2. 옥수수
3. 배추

* 감자
* 옥수수
* 배추
    * 배추 김치
        * 신김치

### 코드 블럭

```java
public class HelloWorld {
    public static void main(String[] args) {
        // 화면에 문장을 출력합니다
        System.out.println("Hello, Java!");
        
        int age = 20;
        String name = "홍길동";
        
        System.out.println(name + "의 나이는 " + age + "살입니다.");
    }
}
```

```py
score = 85

if score >= 80:
    print("A등급입니다.")
else:
    print("B등급 이하입니다.")

```

복사는 `Ctrl + C` 입니다.


### 링크
[구글 바로가기](https://google.com "구글 사이트")

[코드 블럭](#코드-블럭 "코드블럭 예제")

![깃 로고](./image.png "git logo")
