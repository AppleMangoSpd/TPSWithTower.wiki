메시지 전달이 필요한 객체들이 상속받는 인터페이스
각 객체의 Notifier가 관리한다

Obeserver 패턴에 사용된다

이벤트를 받아서 각 이벤트에 맞는 행동을 취하게 하는 void OnNotify(int inputEvent)를 필수로 구현해야 한다
int로 받은 이벤트는 각 객체의 열서형 이벤트 타입으로 캐스팅해서 사용된다.