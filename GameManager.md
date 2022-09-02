# Larva.GameManager Class
> GameManager 클래스는 게임 진행을 담당합니다.

## Properties
### [GameManager]().Singleton
- GameManager 클래스는 Singleton 패턴이 적용됩니다.
- 하나의 Scene에서 유일하게 존재해야 합니다.
- 다른 Script에서 바로 GameManager 클래스에 접근할 수 있습니다.

### [GameStatus]().Status
- 

## Life cycle

### Start
- 플레이어들에게 초기 카드 나누어 주기
- Status를 Playing으로 변경

### FixedUpdated
- Playtime 갱신하기
