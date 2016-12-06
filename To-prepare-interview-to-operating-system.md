This contents used to Korean.

# List of contents
1. []()


# Thread
## Definition
Thread는 Application의 가장 작은 실행단위이며,<br>
각 Application은 최소 하나 이상의 Thread로 구성된다.<br>
각 Thread마다 별도의 Stack이 존재하고,<br>
각 Thread는 같은 Application에 있는 다른 Thread와 독립적으로 동작한다.<br>
Thread끼리는 File Handle이나 Memory 같은 자원을 공유한다.<br>
대부분의 Thread는 System에서 생성하고 관리하며,<br>
이런 Thread를 **Native Thread** 또는 **Kernel-level Thread** 라고 부르며,<br>
Software에서 구현하는 Thread를 **Green Thread**라고 부른다.<br>
Green Thread(이하 Thread)는 보통 멀티코어를 활용할 수 없으며,<br>
동기 입출력 등을 구현하기 어렵다.<br>
동시에 실행시킬 수 있는 **Thread는 Hardware의 Core 개수로 제한**되기 때문에,<br>
OS에서는 스케줄링을 통해 여러 스레드를 잘게 쪼갠 시간 단위로 실행시킨다.<br>
OS에서 아무 때나 Thread의 실행을 멈추고 다른 Thread를 실행시킬 수 있기 때문에 **선점형 Threading**이라고 한다.<br>
**비선점형 Threading(혹은 협력형 모델)**은 어떤 Thread가 멈추고 다른 Thread가 실행되려면,<br>
원래 실행되고 있던 Thread에서 명시적으로 어떤 행동을 해야한다.<br>
다른 Thread가 시작될 수 있도록 한 Thread를 멈추는 것을 **Context Switching**이라고 한다.

# Process
## Definition
Process는 ~~CPU를 사용하기 위한 단위~~ Thread가 Processor를 사용하기 위한 최소의 단위<br>
Process에는 여러개의 Thread가 만들어질 수 있고 최소 1개 이상의 Thread를 가지고 있다.


# Summary

Process | Thread
----|----
큰 그릇 | 큰 그릇에 담기는 것 
여러 개의 Thread를 가짐 | 하나의 프로세스에 여러개 만들어짐 
OS로부터 작업을 받는 작업의 단위 | Process가 할당받은 자원을 이용하는 실행의 단위
Process 간의 자원을 공유할 수 없음 | Thread간에는 자원을 공유할 수 있음
