# Olinvasプロトコル(ver1.1)について
以下の機能拡張が行われる予定です．

## Administrator要求
現在のOlinvas(ver.1)は，起動後に設定を変更することができません．そのため，設定の変更に際し，毎回再起動を余儀なくされます．

### 予定
- AdminConsoleJoin
    - adminPassword : string
- AdminCommand-Ban
    - IPAddr : string
- AdminCommand-Pardon
    - IPAddr : string