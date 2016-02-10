Chapter 07, Designing lock-free concurrent data structures
이 챕쳐에서는 아래 사항들을 이야기 한다.

lock 를 사용하지 않고 concurrency 를 위하여 설계된 data structures 의 구현물
lock free data structures 에서 memory 를 관리하는 기술
lock free data structures 를 작성하는데 도움을 주는 간단한 가이드
전 챕터에서 동시성을 위한 자료구조를 디자인하는 일반적인 방법과 그것들을 안전하게 디자인하는것에 대한 가이드를 포함한 방법을 확인 하였다. 몇몇 공통의 자료구조를 확인 하였고 공유 데이터를 보호하기 위하여 mutex 와 lock 를 사용한 구현물의 예제에 대해서도 확인하였다. 첫 몇개의 예제는 전체의 자료구조를 보호하기 위하여 하나의 mutex 를 사용하였다 그러나 마지막에는 자료구조의 몇몇의 작은부분들을 보호하기 위하여 하나 이상의 mutex 들이 사용 되었고 이것은 자료구조를 접근하는데 보다 높은 동시성이 허용 된다. . Mutex 는 여러개의 thread 가 race condition 이나 broken invariants 를 접하지 않고 자료구조를 안전하게 접근 할수 있는 강력한 도구 이다. 그것들을 사용하는 코드의 동작에 대한 이유는 상대적으로 간단하다. data 를 보호하는 mutex 로 lock 이 존재하는 것과 그렇지 않은 코드사이에

However, it’s not all a bed of roses;
그러나 그것은...

챕터 3에서 lock 의 잘못된 사용이 어떻게 deadlock 를 발생시키지와 locking 의 범위가 진정한 동시성에 미치는 영향을 lock-based 큐 와 table lookup 하는 예제들을 통하여 확인하였다. lock없이 동시 접근에 대하여 안전한 자료구조를 작성할수 있으면 이 문제들을 피할수 있다. 그런 자료구조를 lock-free 자료구조라고 부른다. 이 챕터에서는 챕터 5에서 소개한 atomic 연산의 memory-ordering 속성이 어떻게 lock-free 자료구조를 작성하지에 대하여 알아보겠다. 그런 자료구조를 설계할때는 극도로 주의가 필요 하다. 왜나면 옳게 작성하기 힘들고 설계가 실패되는 조건이 아주 가끔 발생한다. lock-free 가 되는 자료구조가 우선을 무엇을 의미하는지에 대하여 확인하는것 부터 시작해보자. 그리고 몇몇 예제를 통하여 확인하기 전에 그것들을 사용하는 이유에 대해서 확인할것이다. 그리고 몇몇 일반적인 가이드라인에 대해 말할것이다.

# Definitions and consequences
mutex 나 조건변수를 사용하고, 데이터 동시화 시키는 알고리즘과 자료구조를 blocking 자료구조와 알고리즘으로 불린다. 어플리케이션은 다른 쓰레드가 수행을 완료하기 전까지 쓰레드의 실행을 멈추는 라이브리러 함수를 호출한다. 그런 라이브러리 호출은 blocking 호출이라고 한다. 쓰레드가 block 이 없어 지기 전까지 그지점을 통과해서 진행할수 없기 때문이다. 일반적으로 OS 는 다른 쓰레드의 적합한 행동으로부터 block 이 풀리기 전(mutex 을 해제 하고 조건변수를 통하여 알려주거나 future ready 로 변경을 통하여)까지는 완전히 block 된 쓰레드의 동작을 멈출것이다.
block 라이브러리 함수를 사용하지 않은 자료구조와 알고리즘은 non-blocking 이라고 말할수 있다. 그래서 다양한 타압의 non-blocking 자료구조에 대해서 살펴보자.

## Types of nonblocking data
5장으로 돌아가서 우리는 spin lock으로 std:atomic_flag을 이용해서 기본 mutex를 구현했다. 코드는 아래의 listing에서 구현된다.

```c++
class spinlock_mutex {
	std::atomic_flag flag;
	public:
	spinlock_mutex():
	flag(ATOMIC_FLAG_INIT)
	{}
	void lock()
	{
		while(flag.test_and_set(std::memory_order_acquire));
	}
	void unlock()
	{
		flag.clear(std::memory_order_release);
	}
};
```
이 코드는 어떤 blocking 함수도 호출하지 않는다; lock()은 test_and_set()함수가 false를 반환할 때까지 단지 루프를 유지한다. 이것은 loop를 도는 'spin'코드가 spin lock이라는 이름을 갖는 이유입니다. 어쨌든, blocking 호출은 없고, 그래서 shared data를 보호하기 위해 이 mutex 코드를 사용하는 어떤 코드는 그래서 결과적으로 nonblocking이다. 이것은 lock-free가 아니다.
이것은 여전히 mutex이고 단지 하나의 스레드에 의해 한번에 잠금 될 수 있다. lock-free의 정이를 보자, 그러면 너는 어떤 종류의 data structures가 적용 됐는지 볼 수 있다.

## Lock-free data structures
lock-free로서 data structure의 권한을 주는 동안, 하나 이상의 스레드가 data structure를 동시에 access할 수 있어야한다. 그것들은 동시 작동할 필요가 없다; lock-free queue는 하나의 스레드가 push하고 하나는 pop을 하는 것을 허용할 수 있지만, 만약 두개의 스레드가 동시에 새로운 아이템을 push하려 하면 break한다. 뿐만 아니라 하나의 스레드가 만약 이 작동을 하는 동안 scheduler 도중에 data structure를 액세스 하는 것이 중단 되면, 다른 스레드는 정지된 스레드를 기다리지 않고 작업이 여전히 완료되어야 한다.
compare/exchange 작업을 data structure에 사용하는 알고리즘은 알고리즘 안에 루프를 가지고 있다. compare/exchange 작업 하는 이유는 다른 스레드가 그 동안에 data를 수정 할 필요가 있다. 이 경우에 코드가 compare/exchange 를 다시 시도하기 전에 그 작업을 일부를 다시 실행하는 것이 필요하다.
이러한 코드는 만약 다른 스레드가 중지되고 만약 compare/exchange 작업이 결국 성공 한다면 여전히 lock-free를 할 수 있다. 만약 그렇지 않다면, 당신은 spin lock을 필수적으로 가져야한다. spin lock은 nonblocking 이지만 lock-free는 아는다.
이러한 루프와 Lock-free 알고리즘은 하나의 스레드가 starvation(기아? 굶주림?)의 대상이 되는 결과를 만듭니다. 만약 다른 스레드가 "잘못"된 타이밍에 작업을 수행하는 경우, 첫번째 스레드가 계속 그 작업을 다시 시도하는동안 또 다른 스레드는 진행할 수 있습니다. 이 문제를 피하는 Data structures는 wait-free 뿐만아니라 lock-free입니다. 

## Wait-free data structures
wait-free data structure는 부가적인 속성(다른 스레드의 행동에 관계없이, 제한된 수의 step에서, 모든 스레드가 data structure를 액세스는 것을 완료 할 수 있는 속성)을 가진 lock-free data structure이다. 다른 스레드와 충돌 횟수 때문에 재시도의 무제한 횟수를 포함하는 알고리즘은 wait-free를 하지 않는다. wait-free data structure를 정확히 작성하는 것은 매우 어렵다. 모든 스레드가 제한된 수의 단계 내에서 완전히 그 작업을 할 수 있게 보장하기 위해, 당신은 각각의 operation이 single pass에 수행 될 수 있도록, 그리고 하나의 스레드에 의해 수행되는 단계는 다른 스레드에서 작업이 실패할 수 없도록 확신해야한다. 이것은 상당히 더 복잡한 다양한 작업에 대해 전반적인 알고리즘을 만들 수 있다. lock-free 또는 wait-free data structure의 권리는 가지는  것이 얼마나 어려운지 감안할 때, 당신은 이것을 작성하는 꽤 좋은 이유가 필요하다. : 당신은 비용을 능가하는 이익을 확인해야할 필요가 있다. 그러므로 balance에 영향을 미치는 그 점을 검사해보자.

## The pros and cons of lock-free data structures
When it comes down to it, lock-free data structure를 사용하는 주된 이유는 동시성을 최대한 가능하게 하는 것이다. With lock-based containers, there's always the potential for one thread to have to block and wait for another to complete its operation before the first thread can proceed; 상호 배제를 통해 동시성을 예방하는 것은 mutex lock의 전체 목적이다. lock-free data structure는, 몇몇 스레드는 모든 단계와 같이 진행 합니다. wait-free data structure는 모든 스레드는 어떤 다른 스레드가 무엇을 하든 관계없이 앞으로 진행합니다.; 기다릴 필요가 없습니다. 이것은 바람직한 속성을 가지고 있지만 달성하기는 어렵습니다. 이것은 결국 spin lock이 본질적으로 무엇인지 쓰는 것이 너무 쉽습니다.
lcok-free data structures를 사용하는 두 번째 이유는 robustness(견고성) 때문입니다. 만약 lock을 holding 하는 동안 스레드가 죽으면, 그 data structure는 영원히 파괴됩니다. 하지만 만약 스레드가 lock-free data에 대해 작업 도중에 죽으면 스레드의 data를 제외하고 아무것도 잃지 않습니다.; 다른 스레드는 정상적으로 작동합니다.
여기에 flip side는 만약 당신이 data structure를 액세스 하는 스레드를 제외할 수 없으면 , then you must be careful to ensure that the invariants are upheld or choose alternative invariants that can be upheld. 또한 당신은 당신이 작업에 부과하는 순서 제약에 주의 해야합니다. data 경쟁과 관련되어 정의되어 있지 않은 동작을 피하기 위해 당신은 수정을 위해 atomic 작업을 사용해야한다. 그러나 이것 혼자 충분하지 않습니다.; 당신은 올바른 순서로 다른 스레드에 가시적이게 변화하였는지 확인 해야 합니다. 모든 이것들은 locks를 사용하지 않고 thread-safe data structure가 작성하는 것이 locks를 사용하는 것보다 상당히 어렵다는 것을 의미합니다.
어떠한 locks이 없기 때문에 교착 상태는 lcok-free data structure와 불가능 합니다. 비록 대신 live locks의 가능성이 있습니다. live lock은 두개의 스레드가 각각의 data structure를 변경하려고 시도하면 발생합니다, 하지만 다른 스레드로 인한 각 스레드의 변경은 작업이 재시작하는 것을 필요로 합니다. 그러므로 두 스레드의 loop를 돌거나 다시 시도하세요.
좁은 틈에 통과하려는 두 사람을 상상해봅시다. 만약 둘이 한번에 간다면, 그들은 막히게 되고, 그들은 다시 나와 시도해야한다. 누군가가 먼저 도착하지 않는한(협상을 하던 빠르게 오던, 순전히 운에의해서던), 그 cycle은 반복될 것이다.
 이 간단한 예와 같이, live locks는 스레드의 스케쥴링에 정확히 의존하기 때문에 일반적으로 짧게 살아 있을 것이다. They therefore sap performance rather than cause long-term problems. 하지만 they're still something to watch out for. 정의로서 wait-free 코드는 작업을 수행하는데 필요한 단계수에 항상 상한이 있기 때문에 live lock에게 허용할 수 없다. 이 flip side 알고리즘은 선택적인 것보다 더 복잡하며(?), 아마도 더 많은 단계가 필요하다. 다른 스레드가 data structure를 액세스 하지 않더라도.
이것은 우리에게 lock-free와 wait-free 코드의 다른 단점을 제공합니다.: 비록 이것은 data structure실행과 각각의 스레드가 대기 시간 감소의 동시성 가능성을 증가 시키지만, 이것은 전반적인 성능 저하게 될 수 있습니다.
첫째로, lock-free 코드에 사용되는 atomic 기능은 nonatomic 작업보다 훨씬 속도가 느려질 수 있습니다. 그리고 lock-free data structure에서 lock-based data structure를 위한 mutext locking 코드보다 더 가능성이 있을 것입니다. 그것뿐만 아니라, 하드웨어는 data를 동일한 atomic 변수에 접근하는 스레드 중에서 동기화 해야합니다.
chapter 8에서 살펴보겠지만, 동일한 atomic 변수를 액세스하는 여러 스레드와 관련된 ping-pong 캐시는 중요한 성능 drain(누수, 유출, 배수) 이 될 수 있습니다. 모든 것과 마찬가지로 performance와 관련된 측면(worst-case wait time, 평균 대기 시간, 전체 실행시간 또는 기타 등등) lock-based data structure와 lock-free one 모두 어떤것이든 커밋하기전에 체크하는 것이 중요하다. 
Now let's look at some examples.

# Examples of lock-free data structures
lock-free data structures를 설계할 때 사용되는 기술의 일부를 설명하기 위해, 우리는 간단한 data structure의 일련의 lock-free를 실행해 보자.
뿐만 아니라 각각의 예시는 융용한 data structure의 구현을 설명할 것이다.
나는 lock-free data structure 설계의 특정한 측면을 강조하기 위해 예제를 사용할 것이다.
이미 언급한 것과 같이 data가 정확한 명령의 다른 스레들에게 표시되는 것을 보장하기 위해서 lock-free data structures는 atomic 작업의 사용과 memory-ordering 보증과 관련된 사용에 의존한다. 처음에 우리는 모든 atomic 작업에 대한 기본 memory_order_seq_cst memory ordering을 사용한다. 그 이유는 모든 memory_order_seq_cst 이 전체 명령을 형성하는 것을 기억하기 때문이다. 나중 예시를 보면, 우리는 memory_order_acquire, memory_order_release, 또는 심지어 memory_order_relaxed 를 제약하는 몇몇 ordering이 감소하는 것을 볼 수 있다. 이러한 예시중 어느 것도 mutex lock을 직접 사용하지 않지만, 이것은 유일한 std::atomic_flag가 구현에 locks을 사용하는 것을 보증하지 않다는 것은 명심할 가치가 있다.
lock-free 코드로 보이는 어떤 플랫폼은 실제로 C++ 표준 라이브러리 구성 내부에 locks를 사용 할 수 있습니다. 이러한 플랫폼에서 간단한 lock-based data structure은 실제로 더 적합할 수 있다. but there’s more to it than that; 구현을 하기전에, 너는 너의 요구사항을 파학하고 그 요구 사항을 충족하는 다양한 옵션의 윤곽을 그려내야 한다.
So, back to the beginning with the simplest of data structures: a stack.

## Writing a thread-safe stack without locks
stack의 기본적인 전제는 비교적 간단하다 : node는 역순으로 검색 된다.(Last In First Out) 그러므로 스택에 값이 추가되면 확인하는 것이 중요하다, 이것은 안전하게 다른 스레드에 의해 즉시 검색을 할 수 있다, 그리고 하나의 스레드가 주어진 값을 반환하는지 확인하는 것이 중요하다. 간단한 스택은 linked list이다.; head pointer는 (다음 것을 검색할)첫 번째 노드를 식별하고, 그리고 각각의 노드는 다음 노드를 차례로 가리킨다.
이러한 방식에서 노드 추가는 비교적 간단하다 :
1. 새 노드 생성
2. 현제 head node의 다음 pointer 설정
3. node를 가리키도록 head node 설정

이 단일-스레드 환경에서는 잘 작동하지만, 만약 다른 스레드가 stack을 수정하는 경우 충분하지 않다. 결정적으로, 만약 두 개의 스레드가 node를 추가한다면, 2단계와 3단계 사이의 경쟁 조건이 있다 :당신의 스레드가 2단계에서 head의 값을 읽고 3단계에서 head의 값을 업데이트할 때 두 번째 스레드는 head값을 수정할 수 있다. 다른 스레드에 의해 변경 되는 것은 버리거나 더 나쁜 결과를 초래한다.
우리는 이 경쟁 조건을 다루기 전에, head가 너의 새로운 node를 가리키도록 업데이트 이후로 공지하는 것이 중요하다. 그러면 스레드가 node를 읽을 수 있다. 이것은 따라서 head가 그것을 가리키도록 설정하기 전에 당신의 새로운 node가 완전히 준비하는 것이 중요하다. ; 이후엔 node를 수정 할 수 없다. 당신은 atomic compare/exchange 작업을 3단계에서 확인해야한다.(당신이 2단계에서 node를 읽은 이후로 head가 수정되지 않는다는 것을 확인 하기 위해서.) 만약 이 경우, 당신은 loop를 해보고 다시 시도하라. 다음 listing은 어떻게 당신이 locks없이 thread-safe push()를 구현할 수 있는지 보여준다.
```c++
template <typename T>
class lock_free_stack {
private :
    struct node {
        T data;
        node* next;

        node(T const& data_) :                  <- (1)
            data(data_)
        {}
    };

    std::atomic<node*> head;
public :
    void push(T const& data) {
        node* const new_node = new node(data);      <- (2)
        new_node->next = head.load();               <- (3)
        while(!head.compare_exchange_weak(new_node->next, new_node));      <- (4)
    }
};
```

이 코드는 깔끔하게 위의 3개의 계획을 매치한다. : 새로운 node 생성(2), node의 다음 pointer를 현재 head에 세팅(3), 새로운 node에 head pointer 설정(4). 생성자 node에서 node structure 자체의 data를 채워서(1), node가 roll할 준비가 되자마자 그것은 구축되었다고 당신은 확신한다. 당신은 new_node->next에 저장된 헤드 포인터가 여전히 같은 값인지 확인하기 위해 compare_exchange_weak()를 사용한다(3). 그리고 그것을 new_node에 세팅한다. 이 코드의 bit는 또한 compare/exchange 기능의 멋진 부분을 사용한다. :
만약 이것이 false를 반환하는 경우 비교가 실패했음을 표시한다(예를 들어, head는 다른 스레드에 의해 수정되기 때문에), 값은 현재 head의 값을 갱신했기 때문에 첫 번째 매개변수(new_node->next)로서 제공한다. 컴파일러가 너를 위해 reload하기 때문에 그러므로 당신은 loop를 통해 매번 reload할 필요가 없다. 또한, 당신이 실패에 직접 looping(?)하기 때문에, 당신은 (어떤 아키텍쳐에서 compare_exchange_string보다 더 최적의 코드를 초래할 수 있는) compare_exchange_weak를 사용할 수 있다.(chapter 5)
당신은 아직 pop()연산이 되지 않을 수 있다, 하지만 당신은 빠르게 push()에 대한 가이드라인을 체크해야한다. 예외를 던질 수 있는 유일한 곳은 node (1)이다. 하지만 이것은 스스루 이후에 clean up하고, list는 아직 수정되지 않았다. 그래서 완벽히 안전하다. 당신은 node의 일부로 저장될 data를 구축했기 때문에, 그리고 당신은 compare_exchange_weak()를 head pointer를 업데이트하기 위해 사용해서, 문제가 되는 경쟁 조건이 없다. 한번 compare/exchange 작업이 성공한 이후로, the node is on the list and ready for the taking. 어떠한 locks이 없고, 그래서 교착상태의 가능성도 없다. 그리고 너의 push() 함수는 훌륭하게 전달된다.
you have a means of adding data to the stack, you need a way of getting it off again. this is quite simple :
너가 스택에 데이터를 넣는것의 방법이 있다면, 다시 너는 그것을 나가게 할 방법이 필요하다. 이것도 심플함.
1. 현재 head의 값을 읽어라
2. head->next를 읽어라
3. head에 head-next가 가리키고 있는 노드를 세팅하라
4. 검색한 node로부터 data를 검색하라
5. 검색한 node를 지워라
하지만, 여러 개의 스레드 존재 하에, 간단 하진 않다. 만약 두 개의 스레드가 stack에서 아이템을 지우면, 그것들은 1단계의 head 값과 같이 읽어올 수 있다. 만약 하나의 스레드가, 다른 스레드가 2단계에서 얻어오기 전에, 5단계까지 모든 단계가 진행 되면(if one thread then proceeds all the way through to step 5 before the other gets to step 2), 두 번째 스레드는 허상 pointer를 역참조 할 것이다. lock-free 코드 작성에서 큰 이슈 중 하나이다. 그래서 당신은 5단계를 생략할 것이다, node를 누출할 것이다.
하지만 이것은 모든 문제를 해결하진 않는다. 다른 문제가 있다. : 만약 두 개의 스레드가 head의 같은 값을 읽어오면, 그것들은 같은 node를 반환할 것이다. 이것은 스택 data structure의 의도를 위반하므로 이것을 피해야한다. 당신은 이 문제를 push()에서 경쟁을 해결한 같은 방법으로 해결 할 수 있다. : compare/exchange를 사용해서 head를 업데이트 해라. 만약 compare/exchange가 실패하면, 새로운 node 중 pushed on 되거나 다른 스레드가 당신이 node를 pop하려고 한 시도한 것을 pop한다. 어느 쪽이든, 당신은 1단계로 return할 필요가 있다.(compare/exchange 호출이 당신을 위해 head를 다시 읽더라도)
한번 compare/exchange 호출이 성공하면, 당신은 당신이 stack에서 지정된 node를 pop하는 유일한 스레드인 것을 알것이다. 당신은 안전하게 4단계를 실행해야한다. Here's a first cut at pop():

```c++
template <typename T>
class lock_free_stack {
public :
   void pop(T& result) {
      node* old_head = head.load();
      while(!head.compare_exchange_weak(old_head, old_head->next));
      result = old_head->data;
   }
};
```
이것은 좋고 간결하지만, 누출된 node에서 몇 가지 문제가 여전히 존재한다.
첫 째, 이것은 빈 list에서 작동하지 않는다 : 만약 head가 null pointer라면, 이것은 다음 pointer를 읽으려고 시도하는 정의되지 않는 동작은 원인이다. 이것은 loop에서 nullptr을 확인하고 빈 스택에 예외를 던지거나 성공 또는 실패를 나타내는 bool에 반환 하는 것중 체크를 하면 쉽게 고쳐진다.
두 번째 문제는 exception-safety 이슈 문제이다. 우리가 다시 thread-safe stack에 첫 번째로 도입할때(chapter 3에서), 당신은 어떻게 객체를 반환하는지 봤다. 만약 return 값을 복사할 때 예외가 발생하는 경우, 값을 잃는다. 그 경우에, 결과에 대한 참조를 전달하는 것은 적절한 해결책이였다. 당신은 예외가 발생된다면 stack이 변경되지 않는 것을 확인할 수 있기 때문이다. 
Unfortunately, here you don’'t have that luxury; 당신은 당신이 유일하게 (node가 이미 큐에서 제거되어 있는 것을 의미하는)node를 반환하는 유일한 스레드인 것을 알기 때문에 안전하게 데이터를 복사 할수 있다. 따라서, 참조로 return 값을 목표에 전달하는 것은 더이상 장점이 아니다. : 당신은 뿐만아니라 value로 반환할 수 있다. 만약 당신이 값을 안전하게 반환하길 원하면, 당신은 3장에서 다른 옵션을 사용해야한다. : return a (smart) pointer to the data value
만약 당신이 smart pointer를 반환하면, 당신은 반환 값이 없다는 것을 나타내기 위해 nullptr을 반환할 수 있다, 하지만 이것은 data가 heap에 할당되는 것이 필요하다. 만약 당신이 heap에 pop()의 일부를 할당한다면, 당신은 여전히 다 낫지 않다. heap 할당이 예외를 던질 수 있기 때문이다. 대신, 당신은 당신이 data를 stack에 push()할 때 메모리를 할당할 수 있다.- 당신은 어쨌든 node에 대한 메모리를 할당해야 한다. std::shared_ptr<>를 반환하는 것은 예외가 발생되지 않는다. 그래서 pop()은 이제 안전하다 Putting all this together gives the following code

```c++
template <typename T>
class lock_free_stack {
private :
   struct node {
      std::shared_ptr<t> data;                  <- (1) Data is now held by pointer
      node* next;

      node(T const& data_) :
         data(std::make_shared<t>(data_))      <- (2) Create std::shared_ptr for newly allocated T
      {}
   };
   std::atomic<node*> head;

public :
   void push(T const &data) {
      node* const new_node = new node(data);
      new_node->next = head.load();
      while(!head.compare_exchange_weak(new_node->next, new_node));
   }
   std::shared_ptr<T> pop() {
      node* old_head = head.load();
      while(old_head &&                     <- (3) cheak old_head is not a null pointer before you dereference it
         !head.compare_exchange_weak(old_head, old_head->next));
      return old_head > old_head->data : std::shared_ptr<t>();      <- (4)
   }
};
```
data는 이제 pointer로 유지된다(1). 당신은 node 생성자에서 data를 heap에 할당해야한다(2). 당신은 또한 compare_exchange_weak() 루프에서 old_head를 역참조 하기 전에 null pointer를 확인해야한다(3). 마지막으로, 당신은 너의 node와 관련된 data를 반환하는 것(만약 return data가 한개라면)과 null pointer가 아닌 것(4) 두 개의 경우 중 하나이다. 이것은 lock-free 이지만 wait-free가 아니다, 만약 compare_exchange_weak()가 실패가 유지되면, push()와 pop()에 있는 while loop가 영원히 이론 loop일 수 있기 때문이다.
If you have a garbage collector picking up after you (like in managed languages such as C# or Java), 당신은 끝났다; old node는 어떤 스레드로 더 이상 액세스 되지 않기 때문에 수집되고 재활용 될 것이다. 하지만, not many C++ compilers ship with a garbage collector. so you generally have to tidy up after yourself.

## Stopping those perky leaks:managing memory in lock-free data structures
우리가 처음 pop()을 봤을 때, 우리는 하나의 스레드가 node를 삭제하는 곳에서 다른 한 스레드가 여전히 역참조에 관한 pointer를 보유하는 동안 경쟁조건을 피하기 위해서 node를 누출하기로 선택했다. 하지만, 메모리 누수는 어떤 현명한 C++ Program에서도 허용하지 않는다. 그래서 우리는 그 상황에 대해 무언가를 해야한다.
기본적인 문제는 당신이 node를 free하는 것을 원하는 것이다. 하지만, 그것은 여전히 다른 pointer를 가지는 스레드가 없는 것을 당신이 확인할 때까지 할 수 없다. 만약 단지 하나의 스레드가 특정 스택 인스턴스에 pop()을 호출하는 경우, 성공이 확실하다. push()는 node가 stack에 추가된 이후로 터치할 수 없다. 그래서 pop()이 호출된 스레드는 node를 터치할 수 있는 유일한 스레드여야한다. 그리고 그것은 안전헤가 제거되야한다.
다른 한편으로는, 만약 당신이 같은 stack 인스턴스에 pop()을 호출된 다중 스레드를 처리할 필요가 없다면, 당신은 노드를 삭제하는 것이 안전할 때 추적할 수 있는 방법이 필요하다. 이것은 본질적으로 단지 노드를위해 특별한 목적을 가진 garbage collector를 작성할 필요가 있다는 것을 의미한다. 이제 좀 무섭운 말이 있다, 까다롭지만 나쁘지 않는. : 당신은 단지 노드를 위해 확인하고, pop()에 액세스된 노드를 체크한다. 당신은 push()에 있는 node들에 대해 걱정할 필요가 없다. 그것들은 stack에 올 때까지 단지 하나의 스레드에서 접근하기 때문이다. 반면 다중 스레드는 pop()에 같은 node를 액세스 할것이다.
만약 pop()을 호출할 스레드가 없으면, 이것은 현재 삭제를 기다리는 모든 node를 삭제하는데 완벽히 안전하다. 그러므로 당신이 만약 데이터를 추출할 때 '삭제'목록에 노드를 추가하는 경우, 당신은 pop()을 호출할 스레드가 없을 때 그것들을 모두 지울 수 있습니다. pop()을 호출하는 스레드가 없는 것을 어떻게 알 수 있을까. 만약 당신이 entry에 카운터를 증가하고, exit에 카운터를 감소한다면, 이것은 카운터가 0이 될 때 '삭제' 목록에서 node를 삭제하는 것이 안전하다. 당연히 이것은 atomic 카운터를 해야 할 것이다. 그래서 이것은 다중 스레드에서 안전하게 액세스 될 수 있다. 다음 목록은 고쳐진 pop()함수이다.

```c++
template <typename T>
class lock_free_stack {
private :
   std::atomic<unsigned> threads_in_pop;         <- (1) Atomic variable
   void try_reclaim(node* old_head);
public :
   std::shared_ptr<T> pop() {
      ++threads_in_pop;                     <- (2) Increase counter before doing anything else
      node* old_head = head.load();
      while(old_head &&
         !head.compare_exchange_weak(old_head, old_head->next));
      std::shared_ptr<t> res;
      if(old_head) {
         res.swap(old_head->data);         <- (3) Reclaim deleted nodes if you can
      }
      try_reclaim(old_head);               <- (4) Extract data from node rather than copying pointer
      return res;
   }
};
```

atomic variable threads_in_pop (1)은 stack에서 item을 팝업하려고 스레드를 계산하기 위해 사용된다. 이것은 pop()의 시작 부분에서 증가하고(2),  try_reclaim() 내부에서 감소합니다, try_reclaim()은 node가 제거된 이후로 호출 된다.(4)
node 자체의 삭제를 잠재적으로 지연할 예정이기 때문에, node에서 data를 삭제하기 위해 swap()을 사용 할 수 있다(3).
당신은 이것이 활성 상태가 유지되는 것 보다 더 이상 필요 하지 않을 때, 당신이 여전히 '아직 지워지지 않은' node를 참고하기 때문에 data는 자동적으로 삭제될 것이다.(so that the data will be deleted automatically when you no longer need it rather than it being kept alive because there’s still a reference in a not-yet-deleted node.)
다음 listing은 try_reclaim()에 실행 되는 것을 보여준다.

```c++
template <typename T>
class lock_free_stack {
private :
   std::atomic<node*> to_be_deleted;

   static void delete_nodes(node* nodes) {
      while(nodes) {
         node* next = nodes->next;
         delete nodes;
         nodes = next;
      }
   }

   void try_reclaim(node* old_head) {
      if(threads_in_pop == 1) {                <- (1)
         node* nodes_to_delete = to_be_deleted.exchange(nullptr);   <- (2) Claim list of to-be-deleted nodes
         if(!--threads_in_pop) {               <- (3) Are you the only thread in pop()?
            delete_nodes(nodes_to_delete);
         }
         else if (nodes_to_delete) {            <- (5)
            chain_pending_nodes(nodes_to_delete);      <- (6)
         }
         delete old_head;            <- (7)
      }
      else {
         chain_pending_node(old_head);         <- (8)
         --threads_in_pop;
      }
   }
   void chain_pending_nodes(node* nodes) {
      node* last = nodes;
      while(node* const next = last->next) {      <- (9) Follow the next pointer chain to the end
         last = next;
      }
      chain_pending_nodes(nodes, last);
   }

   void chain_pending_nodes(node* first, node* last) {
      last->next = to_be_deleted;               <- (10)
      while(!to_be_deleted.compare_exchange_weak(last->next, first));   <- (11) Loop to guarantee that last->next is correct
   }

   void chain_pending_node(node* n) {
      chain_pending_nodes(n, n);         <- (12)
   }
};
```
당신이 node를 회수 위해 시도했을 때 만약 thread_in_pop의 카운트가 1 이면(1), 당신은 pop()에서 현재 유일한 스레드이다. 이것은 방금 제거된 node를 삭제하는 것이 안전하다는 것을 의미한다(7). 그리고 이것은 보류중인 node를 삭제하는 것이 안전할 것이다. 만약 카운트가 1이 아니다면, 어떤 node를 삭제하는 것도 안전하지 않다. 그랫 ㅓ당신은 보류 중인 목록에 node를 추가해야한다(8). threads_in_pop이 1이라고 가정해 보자. 당신은 이제 대기 중인 node를 회수하는데 시도해야한다. ; 만약 그렇지 않는다면 당신이 stack을 파괴할 때 까지 그것들은 대기 중일 것이다. 이렇게 하려면, 당신은 먼저 atomic exchange 작업으로 직접 list를 요구해야한다(2). 그리고 threads_in_pop의 카운트를 감소해야한다(3). 만약 감소 후 카운트가 제로라면, 당신은 다른 스레드가 대기 중인 node의 list에서 액세스 할 수 없는 것을 안다.
새로운 대기 node가 있을 수 있다. 하지만 이제 당신은 그것들에 대해 귀찮아 하지 않아도 된다. 그것이 안전하게 너의 list에 회수되는 한. 그런 다음 list를 아래로 반복 처리하고 그것들을 삭제하는 delete_nodes를 호출할 수 있다(4).?
만약 카운터가 감소 후 zero가 아니라면, node를 회수하는 것은 안전하지 않다. 그래서 만약 어떤 것 (5)들이 있다면, 삭제 대기 중인 노드 목록에 그것들을 다시 연결해야한다(6).
이것은 만약 data structure를 동시 액세스하는 다중 스레드가 있는 경우 발생할 수 있다.
다른 스레드는 thread_in_pop의 테스트(1)와 list의 'claiming'(2)에서 pop()을 호출했을 수 있다. 잠재적으로 list에 새로운 node를 추가하는 것은 여전히 하나 또는 다른 스레드 중 그 이상에 의해 액세스 되어진다.
7.1에서 스레드 C는 node Y를 to_be_deleted 목록에 추가했다. 심지어 스레드 B는 여전히 old_head로 참조하는 경우에도 스레드 C는 이러한 시도를 할 것이고 next pointer를 읽을 것이다. 스레드 A는 그러므로 node를 삭제할 수 없다. thread B에 의해 정의되지 않는 동작의 재적인 원인이 아니면.
pending list에 삭제 대기 node를 묶는 것은, 당신은 nodes에서 그것들을 함께 연결하는 것 까지 next pointer를 재사용한다. list에 다시 기존 chain을 relinking하는  경우에는(In the case of relinking an existing chain back onto the list), 당신은 chain의 끝을 찾아서 traverse(횡단)한다(9) 마지막 node의 next pointer와 현재 to_be_delete_pointer를 교체한다(10). 그리고 새로운 to_be_deleted pointer로 chain에서 첫 번째 node를 저장한다(11). 당신은 당신이 다른 스레드에 의해 추가된 어떤 node를 누출하지 않는 것을 확인하기 위해서 compare_exchange_weak를 사용해야한다. 만약 이 것이 변경되면 chain 끝에서 next pointer를 업데이트 하는데 이점이 있다. list에서 single node를 추가하는 것은 특별한 케이스이다. chain에 추가된 첫 번째 node는 마지막 것과 같다(12).
이것은 pop()에 스레드가 없는 적절한 quiescent points 가 있는 low-load 상황에서 합리적으로 잘 작동한다. 하지만 이것은 잠재적으로 일시적인 상황이다. 이것은 당신이 회수를 하기 전에 threads_in_pop 카운트가 제로로 감소하는 테스트를 할 필요가 있는 이유이다(3). 그리고 이것은 방금 제거된 node를 삭제하기 전에 이 테스트가 발생하는 이유이다(7). node가 삭제되는 것은 잠재적으로 시간이 많이 소요되는 작업이고, 당신은 다른 스레드가 가능한 작게 list를 수정 가능한 윈도우를 원한다. 긴 시간에 스레드가 첫 번째로 발견한 threads_in_pop과 동일하게 할 때와(1), node를 삭제하려는 시도 사이에 다른 스레드가 pop()에 호출 될 더 많은 기회가 있다. 그리고 threads_in_pop은 더 이상 (1)과 같지 않다. 그러므로 실제로 삭제되는 것으로부터 방지하는 node이다.
과부화 상황에서, 대기 상태(quiescent state)가 되지 않을 수도 있습니다, because other threads have entered pop(), before all the threads initally in pop() have left. 이런 시나리오에선, to_be_deleted list는 제한 없이 증가할 것이고, 만약 어떤 개기 시간이 있지 않다면, 본질적으로 메모리가 다시 누수 될 것이다. 당신은 node를 회수하기 위한 대체 매커니즘을 찾아야한다. 매커니즘의 요점은 더 많은 스레드가 특정 node에 액세스 되지 않고, 그리고 그것이 회수되지 않을때 확인하는 것이다. 지금까지 추론할 수 있는 가장 쉬운 메커니즘은 hazard pointer의 사용이다.

(figure 7.1 이미지 어떻게 올리지..)
## Detecting nodes that can't be reclaimed using hazard pointers
hazard pointer의 용어는 Maged Michael에 의해 발견한 기술에 대한 참조이다. 그것들은 다른 스레드에 의해 참조 될 수 있는 node를 지우는 것은 위험하기 때문에 그렇게 불린다. 만약 다른 스레드가 실제로 그 node에 대한 참조를 유지하고, 참조를 통해 node를 액세스 하기 위해 진행하면, 당신은 작업을 정의하지 않은 것이다. 기본적인 idea는 다른 스레드가 지우고자 하는 object를 스레드가 액세스 하는 것이다. 먼저 object를 참조하기위해 hazard pointer를 세팅한다. 그리고 다른 스레드에 object를 삭제하는 것은 실제로 위험하다고 알린다. object가 더 이상 필요하지 않으면 hazard pointer가 클리어 된다. Oxford/Cambridge 보트 경기가 시작될 때 사용되는 비슷한 메커니즘을 봤을 것이다. : 각 보트의 콕스(방향타를 조종하며 팀의 리듬을 컨트롤하며 주행의 책임을 지는 선장격인 비조수)는 그들이 준비되지 않은 것을 손을 들어 나타낼 수 있다. 각 콕스가 그들의 손을 올리는 동안, 심판을 경주를 시작할 수 없다. 만약 두 콕스가 손을 아래로 내리면, 경기가 시작된다, 하지만 경기가 시작되지 않거나, 그들의 상황이 준비되지 않았다고 생각하면 콕스가 손을 다시 올린다. 만약 스레드가 object를 지우길 바란다면, 이것은 hazard 포인터를 먼저 체크할 것이다. 시스템에 다른 스레드가 속해있는지. 만약 hazard pointer의 무엇도 object를 참조하지 않는다면 안전하게 제거된다. 그렇지 않으면 나중에까지 남아야한다. 정기적으로 남아있는 object 목록은 삭제될 수 있는지 체크된다.
이러한 high level에서 설명했던 것처럼, 이것은 비교적 간단한 말이다. 그럼 C++에선 어떻게 해야할까?
첫 번째로 당신은 당신이 액세스하는 객체에 hazard pointer 스스로 pointer를 저장할 위치가 필요하다.이 위치는 다른 스레드가 쓸 수 있을 것이고, 당신은 data structure에 접근할 수 있는 각각의 스레드들 중 하나가 필요할 것이다. 그것들은 올바르고 효율적이게 할당하는 것은 도전(모험)일 수 있다. so you'll leave that for late and assume you have a function get_hazard_pointer_for_current_thread() that returns a reference to your hazard pointer. 당신은 pointer를 읽을 때 당신이 역참조 하려고 하는 pointer를 읽을 때 - 이 경우 head 값은 list에 있어야함 - 이것을 설정하는 것이 필요하다.

```c++
std::shared_ptr<T> pop() {
   std::atomic<void*>& hp = get_hazard_pointer_for_current_thread();
   node* old_head = head.load();      <- (1)
   node* temp;
   do {
      temp = old_head;
      hp.store(old_head);            <- (2)
      old_head = head.load();
   } while(old_head != temp);         <- (3)
   // ...
}
```
당신은 node가 old head pointer를 읽는 사이 삭제되지 않는 것을 확인하기 위해 while 루프 안에서 수행해야한다.(1) 그리고 hazard pointer를 세팅해야한다(2). 다른 스레드가 알지 않는 이 윈도우 동안, 너는 이 특별한 node를 액세스 해야한다. 다행이도 만약 old head node가 지월질 거라면 head가 스스로 변경되어야한다. 그래서 너는 이것을 체크해야하고 loop를 유지해야한다. 당신이 head pointer가 여전히 (3)에 당신이 hazard pointer를 설정한 것과 같은 값을 갖는 다는 것을 알 때까지. hazard pointer를 사용하는 것은 객체의 참조가 삭제 되어지고 난 후 pinter의 값을 사용하는 것이 안전하다는 사실에 의존하는 것과 같다. (?) 이것은 만약 new와 delete의 기본 기능을 사용한다면 기술적으로 정의되지 않은 행동이다. 그래서 당신은 구현하는 것을 확인하거나 그러한 사용을 허용하는 custom allocator를 사용해야한다.
이제 너는 너의 hazard pointer를 설정하고 당신의 pop()의 나머지 부분을 진행할 수 있다. 다른 스레드가 node를 당신의 (조작??) 아래 삭제하지 않을거라고 생각하는 것은 안전하다. 아마, 대부분 :
당신은 old_head를 리로드 할 때마다, 새로운 read pointer의 값을 역참조 하기 전에 hazard pointer를 업데이트 해야한다. 당신이 list에서 node를 추출하고 나면, 당신은 hazard pointer를 clear할 수 있다. 만약 node를 참조하는 hazard pointer가 없다면 당신은 그것을 안전하게 지울 수 있다. : 그렇지 않으면 당신은 나중에 삭제할 node list에 그것을 추가해야한다.
아래 코드는 pop()의 전체 구현을 보여준다

```c++
std::shared_ptr<T> pop() {
   std::atomic<void*>& hp = get_hazard_pointer_for_current_thread();
   node* old_head = head.load();
   do {
      node * temp;
      do {                  <- (1) Loop until you've set the hazard pointer to head
         temp = old_head;
         hp.store(old_head);
         old_head = head.load();
      } while(old_head != temp);
   }

   while(old_head && !head.compare_exchange_strong(old_head, old_head->next));
   hp.store(nullptr);            <- Clear hazard pointer once you're finished
   std::shared_ptr<T> res;
   if(old_head) {
      res.swap(old_head->data);
      if(outstanding_hazard_pointers_for(old_head)) {         <- (3) Check for hazard pointers referencing
                                                                      a node before you delete it
         reclaim_later(old_head);      <- (4)
      } else {
         delete old_head;            <- (5)
      }
      delete_nodes_with_no_hazards();      <- (6)
   }
   return res;
}
```

첫 째, 만약 compare/exchange가 실패한다면, 너는 old_head를 리로드하는 것에 대한 외부 loop 내부의 hazard pointer를 설정하는 loop로 이동하였다(1).(?) 실제로 while loop 내부에 작업을 하기때문에 여기에 compare_exchange_strong()을 사용했다. : compare_exchange_weak()의 거짓 실패는 불필요하게 hazard pointer를 재설정하는 결과를 초래한다. 이 hazard pointer가 너의 old_head를 역참조 하기 전에 정확하게 설정되어 있는지 확인한다. Once you’ve claimed the node as yours, 당신은 당신의 hazard pointer를 clear할 수 있다(2). 만약 당신이 node를 얻었다면, 당신은 다른 스레드에 속하는 hazard pointer를 확인해야한다. 만약 스레드가 hazard pointer를 참조하고 있다면(3). 그러면 아직 지울 수 없다. 그래서 당신은 그것을 나중에 회수할 list에 넣어야한다(4). 그렇지 않으면 당신은 그것을 바로 삭제할 수 있다(5). 마지막으로 당신은 당신이 reclaim_later()에 호출한 모든 node를 확인하기 위해 호출(call)에 넣어야한다. 만약 그 node를 역참조하는 어떤 hazard pointer가 더 이상 없을 경우, 당신은 그것들을 안전하게 지울 수 있다(6). 여전히 두드러진(?) hazard pointer가 있는 모든 node는 다음 스레드가 pop()을 호출하는 동안 남아있을 것이다.
당연히 이 새로운 함수(functions_get_hazard_pointer_for_current_thread(), reclaim_later(), outstanding_hazard_pointers_for(), and delete_nodes_with_no_hazards())에 많은 세부 사항이 숨겨져 있을 것이다. - so let's draw back the curtain and look at how they work.
hazard pointer 인스턴스를 get_hazard_pointer_for_current_thread()에 사용되는 스레드에 할당하기 위한 정확한 방식은 프로그램 로직에 대한 문제가 되지 않는다.(이것은 효율성에 영향을 미칠 것 같지만 나중에 보자.) 이제 너는 간단한 구조로 할 것이다. : 스레드 아이디와 pointer의 고정된 크기의 배열. get_hazard_pointer_for_current_thread()는 첫 번째 free slot을 찾기 위해 배열을 통해 검색하고, 현재 스레드의 ID에 해당 slot의 ID 항목을 설정한다. 스레드가 exits 할 때, 슬롯은 std::thread::id() 기본 구성에 ID 항목을 재설정 함으로써 해제된다. 아래 코드에서 이것을 보여준다.

```c++
unsigned const max_hazard_pointers = 100;
struct hazard_pointer {
   std::atomic<std::thread::id> id;
   std::atomic<void*> pointer;
};

hazard_pointer hazard_pointer[max_hazard_pointers];

class hp_owner {
   hazard_pointer* hp;

public :
   hp_owner(hp_owner const&) = delete;
   hp owner operator=(hp owner const&) = delete;
   hp_owner() :
   hp(nullptr) {
      for(unsigend i=0; i<max_hazard_pointers; ++i) {
         std::thread::id old_id;
         if(hazard_pointers[i].id.compare_exchange_strong(old_id, std::this_thread::get_id())) {   <- Try to claim
                                                                                              ownership of hazard pointer
            hp = &hazard_pointers[i];
            break;
         }
      }
      if(!hp) {           <- (1)
         throw std::runtime_error("No hazard pointers avilable");
      }
   }
   std::atomic<void*>& get_pointer() {
      return hp->pointer;
   }

   ~hp_owner() {      <- (2)
      hp->pointer.store(nullptr);
      hp->id.store(std::thread::id());
   }
};

std::atomic<void*>& get_hazard_pointer_for_current_thread() {      <- (3)
   thread_local static hp_owner hazard;      <- (4) Each thread has its own hazard pointer
   return hazard.get_pointer();            <- (5)
}
```

get_hazard_pointer_for_current_thread()의 실제 구현은 믿을수 없게 간단하다(3). : 이것은 현제 스레드에 hazard pointer를 저장하는 hp_owner 타입의 thread_local 변수이다. 그리고 그것은 객체에서 pointer를 반환한다(5). 아래와 같이 작동한다 : 첫 째로, 각각의 thread는 이 함수를 호출하고 새로운 hp_owner 인스턴스가 생성된다. 이 새로운 인스턴스 생성자는(1) owner가 없는 항목을 찾고 owner/pointer 쌍의 테이블을 통해 검색한다.
-작업 중-


## Detecting nodes in use with reference counting
## Applying the memory model to the lock-free stack  
 memory ordering 을 변경하기전에 연산을 검토하고 필요한 관계에 대해 확인할 필요가 있다. 돌아가서 이 필요한 관계를 제공할수 있는 최소한의 memory ordering 을 찾아야 한다. 이것을 하기 위해서는 여러 다른 시나리오에서 쓰레드들의 관점에서 상황을 살펴보아야 한다. 최대한 간단한 시나리오는 한 쓰레드가 stack 에 data item 을 push() 을 수행하고 약간의 시간후에 다른 쓰레드에서 data item 을 pop() 을 수행하는 상황이다. 여기서 부터 시작해보자.  
 이 간단한 케이스에서 data 의 3개의 중요한 부분이 관여되어 있다. 첫째는 data:head 를 복사하는데 사용된 counted_node_ptr 이다. 둘째로는 head 가 참조한 노드 구조체이고, 세번재로는 그 노드가 가리키는 data item 이다.  
 push() 을 수행하는 쓰레드는 먼저 data item 과 노드를 구축하고(constructs, 생성) 그것을 head 로 만든다. pop() 을 수행하는 쓰레드는 먼저 head 값을 얻고 참조 카운트를 증가 시키기 위하여 head에 compare/exchange 반복문을 수행한다. 그 이후 next 값이 포함된 노드의 구조체를 읽는다. 지금 필요한 관계를 확인할수 있다. next 값은 일반적인 nonatomic 객체이다. 그래서 이것을 안전하게 읽기 위해서는 (push 하는 쓰레드에서)저장과 (pop 하는 쓰레드에서)읽는 과정사이는 happens-before relationship 이어야 한다. push() 에서 atomic 연산은 오직 compare_exchange_weak() 뿐이기 때문에 쓰레드 간에 happens-before relationship 을 얻을 수 있는 release 연산이 필요하다. compare_exchange_weak() 은 std::memory_order_release 나 stronger 이어야만 한다. compare_exchange_weak() 호출이 실패하면 아무것도 변하지 않고 반복문은 유지된다. 그래서 이 케이스에서는 단지 std::memory_order_relaxed 가 필요하다.  

```c++
void push( T const& data )
{
    counted_node_ptr new_node;
    new_node.ptr = new node( data );
    new_node.external_count = 1;
    new_node.ptr->next=head.load( std::memory_order_relaxed );

    while( !head.compare_exchange_weak( new_node.ptr->next,
                                        new_node,
                                        std::memory_order_release,
                                        std::memory_order_relaxed ) );
}
```

 pop() 코드는 어떨까? 필요한 happens-before relationship 을 얻기 위하여 next에 접근하기 전에 std::memory_order_acquire 나 stronger 연산이 있어야 한다. next 필드에 접근하기 위한 역참조하는 포인터는 increase_head_count() 에서 compare_exchange_strong() 으로 읽은 옜날 값이다. 그래서 성공한다면 그것에 대한 ordering 이 필요하다. push()에서의  호출처럼 exchange 이 실패하면 반복문을 다시 수행해야 한다. 그래서 실패시 relaxed ordering 을 사용하여야 한다.  

```c++
void increase_head_count( counted_node_ptr& old_counter )
{
    counted_node_ptr new_counter;

    do
    {
        ++new_counter.external_count;

    } while( !head.compare_exchange_strong( old_counter,
                                            new_counter,
                                            std::memory_order_acquire,
                                            std::memory_order_relaxed ) );

    old_counter.external_count = new_counter.external_count;
}
```

compare_exchange_strong() 호출이 성공하면

If the compare_exchange_strong() call succeeds,
you know that
the value read
had the ptr field set to what’s
now stored in old_counter.

읽은 값은 old_counter 에 저장된다.
읽은 값이 ptr 필드를 가지고 있는것을 알수 있다.
old_counter 에 지금 저장된 무언가

push()에서  저장하는 작업은 release 연산이었고 이 compare_exchange_strong() 은 acquire 연산이다. 저장하는 작업과 읽는 작업은 동기화되고 happens-before relationship 이다. 결론적으로 push()에서 ptr 필드를 저장하는 연산은 pop()에서 ptr->next 접근 전에 일어 난다. 그렇기 때문에 안전하다.  
 초기 head.load()의 memory ordering 은 이 분석에서는 상관없다. 그래서 그것을 위해서 std::memory_order_relaxed 를 안전하게 사용할수 있다.  
 다음은 old_head.ptr->next 을 head 로 설정하는 compare_exchange_strong() 이다. 이 쓰레드의 데이터 통합을 보장하기 위하여 이 연산은 아무것도 필요 없는가? 변경에 성공하면 ptr->data 에 접근하고 읽기 전에 push() 쓰레드에서 ptr->data 에 저장이 이루어 지는것을 확신할 필요가 있다. 그러나 이미 이것은 보장된다. increase_head_count() 의 acquire 연산은 push() 쓰레드의 저장 연산과 compare/exchange 사이에서 synchronizes-with relationship 을 보장한다. push()에서 데이터의 저장은 head 를 저장하기 전에 이루어진다. increase_head_count()의 호출은 ptr->data 을 읽기 전에 이루어진다. 이것은 happens-before relationship 이다. 그래서 pop() 에서 compare/exchange가 std::memory_order_relaxed 를 사용하더라도 모든것은 괜찮다. ptr->data가 변경되는 다른곳은 swap()을 호출하는 곳이다. 그래서 다른 쓰레드는 같은 노드에 연산을 수행할수 없다.; compare/exchange의 모든 요점이다.  
 compare_exchange_strong() 이 실패하면 old_head 의 새 값은 다음번 반복까지 관여하지 않는다. 그리고 increase_head_count() 에서 std::memory_order_acquire 가 이미 충분하다고 판단하였고 또한 std::memory_order-relaxed 도 역시 거기에서 충분하다고 판단하였다.  
 다른 쓰레드들은 어떤가? 다른 쓰레드가 안전하기 위해서는 어떠한 stronger 도 필요가 없는가? 대답은 ‘필요없다’이다. compare/exchange 연산으로 head 는 변경되기 때문이다. 왜냐하면 read-modify-write 연산이 있다. push()에서 compare/exchange의 앞부분의 release 순서의 부분으로 형성되어 있다. 그러므로 push() 에서  compare_exchange_weak()은 increase_head_count() 의 compare_exchange_strong()와 동기화된다. 동시에 많은 다른 쓰레드들이 head 를 변경할지라도 저장된 값을 읽는다.  
 마지막에 거의 다 왔다. 남아 있는 다룰 연산은 fetch_add() 이다.

 이 노드로부터 데이터를 반환받는 쓰레드는 진행되고
The thread
that got to return the data from this node
can proceed,
safe in the knowledge that no other thread can have modified the node data.

그러나 데이터 검색을 성공적으로 하지 못한 어떤 쓰레드는 노드의 데이터를 다른 쓰레드가 변경 한것을 알고 있습니다.; 참조된 data item 을 검색하는데 swap 이 사용된다. 그러므로 data race 를 피하기 위해서 delete 전에 swap() 이 이루어져야 할 필요가 있습니다. 이것을 하는 쉬운 방법은 성공적인 반환을 하는 가지에서 fetch_add() 는 std::memory_order_release 를 사용하고 다시 반복문을 수행해야 하는 fetch_add()는 std::memory_order_acquire 를 사용하도록 만든다. 그러나 이것은 과하다. 한 쓰레드는 단지 delete 를 수행한다.( count 를 0 으로 만드는것),

fetch_add()는 read-modify-write 연산이기 때문이다. 이것은 release 순서의 부분을 형성하고 있다. 그래서 추가적인 load() 와 같이 수행할수 있다. 다시 반복해야 하는 가지에서 참조 카운트를 0 으로 줄인다면 synchronizes-with relationship 을 얻기 위하여 std::memory_order_acquire 를 사용하여 참조 카운트를 다시 읽어야 한다. 그리고 fetch_add()는 std::memory_order_relaxed 를 사용해야 한다. 새로운 버젼의 pop()을 포함한 마지막 스택 구현물이 여기에 있다.  

Listing 7.12 A lock-free stack with reference counting and relaxed atomic operations
```c++
template<typename T>
class lock_free_stack
{
private:
    struct node;

    struct counted_node_ptr
    {
        int    external_count;
        node*  ptr;
    };

    struct node
    {
        std::shared_ptr<T>  data;
        std::atomic<int>    internal_count;
        counted_node_ptr    next;

        node( T const& data_ ):
        data( std::make_shared<T>( data_ ) ), internal_count(0)
        {
        }
    };

    std::atomic<counted_node_ptr>   head;

    void increase_head_count( counted_node_ptr& old_counter )
    {
        counted_node_ptr new_counter;

        do {

            new_counter=old_counter;
            ++new_counter.external_count;

        } while( !head.compare_exchange_strong( old_counter,
                                                new_counter,
                                                std::memory_order_acquire,
                                                std::memory_order_relaxed ) );

        old_counter.external_count = new_counter.external_count;
    }

public:
    ~lock_free_stack()
    {
        while(pop());
    }

    void push(T const& data)
    {
        counted_node_ptr   new_node;

        new_node.ptr = new node( data );
        new_node.external_count = 1;
        new_node.ptr->next = head.load( std::memory_order_relaxed );

        while( !head.compare_exchange_weak( new_node.ptr->next,
                                            new_node,
                                            std::memory_order_release,
                                            std::memory_order_relaxed ));
    }   

    std::shared_ptr<T> pop()
    {
        counted_node_ptr old_head = head.load( std::memory_order_relaxed );

        for(;;)
        {
            increase_head_count( old_head );
            node* const ptr = old_head.ptr;

            if( !ptr )
            {
                return std::shared_ptr<T>();
            }

            if( head.compare_exchange_strong( old_head,
                                              ptr->next,
                                              std::memory_order_relaxed ) )

            {
                std::shared_ptr<T>  res;

                res.swap( ptr->data );

                int const count_increase = old_head.external_count - 2;

                if( ptr->internal_count.fetch_add( count_increase,
                                                   std::memory_order_release )
                    ==-count_increase)
                {
                    delete ptr;
                }

                return res;
            }
            else if( ptr->internal_count.fetch_add( -1,
                                                    std::memory_order_relaxed )
                     == 1 )
            {
                ptr->internal_count.load( std::memory_order_acquire );

                delete ptr;
            }
        }
    }
};
```

꽤 힘든 작업이었다. 그러나 끝부분까지 왔고 스택을 보다 나아지게 만들었다. in a carefully thought-through mannger 에서 relaxed 연산을 사용함으로써
정확성에 영향을 주지 않고 성능을 향상 시켰다.  

As you can see, the implementation of pop() is now 37 lines rather than the 8 lines of the equivalent pop() in the lock-based stack of listing 6.1
and the 7 lines of the basic lock-free stack without memory management in listing 7.2.

lock free 큐를 작성하는 것으로 이동하여, 비슷한 패턴을 볼수 있다. lock free 코드에서 복잡한 많은 것들은 메모리 관리하는 것부터 온다.  

## Writing a thread-safe queue without locks
test...
# Guidelines for writing lock-free data structures
## Guidelines: use std::memory_order_seq_cst for prototyping
## Guidelines: use a lock-free memory reclamation scheme
## Guidelines: watch out for the ABA Problem
## Guidelines: identify busy-wait loops and help the other thread-safe
# Summary