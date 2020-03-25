# Olinvasプロトコル(ver1.2)について
以下の機能拡張が行われる予定です．

## AdminCommand命令
現在のOlinvas(ver.1)は，起動後に設定を変更することができません．そのため，設定の変更に際し，毎回再起動を余儀なくされます．その問題の解決を目標とします．管理者ページはconfigでアクセス可能なIPアドレスを絞れるようにする予定．  
実装計画は今のところありません．

### 予定
- AdminAuth
    - adminPassword : string

　管理者認証用

- BanIP
    - IPAddr : string

　IPBanを実施

- PardonIP
    - IPAddr : string

　IPBanの解除を実施

- RuntimeConfigRewrite
    - constant : string
    - param : mixed

　実行時コンフィグ書き換え(いろいろと未定)