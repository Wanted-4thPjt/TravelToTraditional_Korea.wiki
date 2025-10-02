# Q & A Page

## 251001

1. Migrate한 Level 에서 Prop의 Material(? Texture?)이 깨짐
   - 깃 문제인 것 같으니, 직접 수정해주거나, 다시 클론을 받아보고, 안되면 추가로 찾아보는걸로

2. Host - Client 동기화 기준

Host의 Level에서 Create Actor(초록색 +)로 Sphere를 추가해 주었는데, Client 에서는 Collider는 인식이 되는데 Mesh가 안보임.
   - 모든 빌드 버전이 무조건 같아야 함.
BP_Ball로 따로 만든 Actor를 Editor 수준에서 Spawn한 Level과, Sphere(Static Mesh Actor)가 존재하는 Level끼리는 또 동기화가 되었음.<br>
   - 이건 뭔 버그임? 같이 보자.
