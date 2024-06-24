몬스터라는 것이 존재하고, AIController에 모든 것을 넣었음
Behavior tree
BlackBoard
AI Perception

Behavior tree와 Blackboard는 BTC, BBC 로 몬스터에 Setting해준 것을 compoonent로 가져온다.
AIController가 초기화 해준 후 Run 해준다.

AIPerception이란 AI 감지 기능이며, 시야 소리 충격 등등의 감각을 넣을 수 있다.
초기화 하는 방식은 안의 코드를 간단하게 보면 된다.


AIPerception은 Task와 긴밀하게 소통한다.
Task는 몬스터의 State라고 생각하면 되고, Behavior Tree에서 사용되고 있다.
Blackboard 값을 기반으로 행동하고, SetValueAsFloat이런 식의 이름을 사용한다.
모든 Task는 한 개의 Task를 상속받고 있고, 그 이유는 BlackBoardValue를 Fstring값으로 사용해야 하는데, 각 Task마다 어차피 
같은 블랙보드의 값을 사용하기도 하고 하여 초기화 해야 할 목록들을 부모에 넣고 InitTask로 초기화 해준다.

기본적으로 몬스터는 정찰, 대기를 반복하며, AIPerception이 관측을 완료한다면, 모든 Task는 일단 정지 (2024-06-25 기준)
Chase 추격 Task만 작동한다. (추격과 공격만 반복 할 예정)

