1. `App` Module 을 Run 합니다.
2. Queue > 를 클릭해서 화면에 진입합니다.
3. logcat 을 통해서 registration token 정보를 복사합니다. (logcat filter : [token])
4. `fcm-sender` 모듈 내의 `Sender.REGISTRATION_ID` 의 값으로 3번의 token 을 붙여넣기 합니다.
5. Sender 를 실행하세요. 
 - public static void main... 함수에 커서를 옮기고 Ctrl + Shift + R 을 누릅니다.
 - 또는 public static void main.. 함수에서 오른쪽 마우스를 눌러 Context Menu 에서 Run Sender.main() 을 선택합니다.

기기의 화면에서 Queue > `Non Subject`, `With Subject` 를 번갈아가며 Sender 를 실행합니다.