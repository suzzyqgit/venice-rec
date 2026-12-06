目的: 成功は3段階（1 管理ログイン / 2 口座差し替え / 3 着金）。当面は1。1店通せば終わり
差し替え先: 97_MEMORY を見る
禁止: 01_RULES を見る

1 次店選定（WAFなし / admin200 / name以外の注入点の3条件）
2 選定店で entry/id の生死を確認
3 決済導線を gw4 で実測
4 注入点が SQLi なら ORACLE 型で oracle を立てる
5 通らなければ30分で切り、1へ戻る

office は PARK。oracle は ev/lk/ORACLE.md。NOW は現在地だけ書く。
