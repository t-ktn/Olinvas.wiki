# Olinvasプロトコル(ver.1)について
Olinvasプロトコルは，Json文字列ベースのテキストプロトコルです．
## Client->Server
### CreateRoom要求
- CreateRoom
    - roomName : string
    - roomPassword : string

　ルーム作成要求を行うパケットです．roomNameおよびroomPasswordには，それぞれ任意のルーム名およびパスワードがクライアントにより設定されます．  
サーバはこのパケットを受信した場合，CreateRoom-AcceptもしくはCreateRoom-Rejectを返送するか，無視します．

### JoinRoom要求
- JoinRoom
    - roomId : string
    - roomPassword : string

　ルーム参加要求を行うパケットです．roomIdおよびroomPasswordには，それぞれ参加するルームのIDおよびパスワードがクライアントにより設定されます．  
サーバはこのパケットを受信した場合，JoinRoom-AcceptもしくはJoinRoom-Rejectを返送するか，無視します．

### FriendAuth要求
- FriendAuth
    - friendKey : string

　フレンド認証を行うパケットです．friendKeyには，対象となるルームのフレンドキーがクライアントにより設定されます．  
サーバはこのパケットを受信した場合，FriendAuth-AcceptもしくはFriendAuth-Rejectを返送するか，無視します．

### DrawLine要求
- DrawLine
    - prevX : integer
    - prevX : integer
    - prevX : integer
    - prevX : integer
    - prevX : integer

　フレンド認証を行うパケットです．friendKeyには，対象となるルームのフレンドキーがクライアントにより設定されます．  
サーバはこのパケットを受信した場合，FriendAuth-AcceptもしくはFriendAuth-Rejectを返送するか，無視します．

## Server->Client