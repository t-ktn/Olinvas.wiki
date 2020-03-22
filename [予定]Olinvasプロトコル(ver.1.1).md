# Olinvasプロトコル(ver1.1)について
以下の機能拡張が行われる予定です．

## AdminCommand命令
現在のOlinvas(ver.1)は，起動後に設定を変更することができません．そのため，設定の変更に際し，毎回再起動を余儀なくされます．その問題の解決を目標とします．

### 予定
- AdminAuth
    - adminPassword : string
- BanIP
    - IPAddr : string
- PardonIP
    - IPAddr : string
- RuntimeConfigRewrite
    - constant : string
    - param : mixed