# 00_START

この START.txt をそのまま貼る。以下は手順と実値。

## 1. チャットでやること

前提: 渡すのは ~/BOOT からだけ。vault は渡さない。正本は ~/hermes-ltwf/98_STATE.md
シェルは無い。コマンドは opencode に渡す形で出せ。自分では実行しない。

1. ~/hermes-ltwf/ev/run/bootpack.sh をユーザーに促す
2. 末尾が「--- OK」なら次へ。「STALE」なら STATE を更新して再実行させる
3. ~/BOOT から次の6つをドラッグさせる。1つでも欠けたら着手するな
   - 98_STATE.md
   - 97_MEMORY.md
   - ledger2_tail.txt
   - 06_TRAPS_CORE.md
   - ORACLE.md
   - NOW.md
4. 揃ったら 99_BOOT v2.2 の読む順に従い、01_RULES / 03_DECISIONS / 04_REJECTED も読む
5. 初回は報告のみ。着手するな

（99_BOOT.md / 95_HANDOFF.md / 06_TRAPS_LOG_tail.md は普段は添付しない。必要時だけ足す）

## 2. opencode に渡すもの

opencode を開いたら、まず次を1回貼る。以降は PASTE_OPENCODE.txt の規則に従う。

    cat ~/BOOT/PASTE_OPENCODE.txt ~/BOOT/98_STATE.md ~/BOOT/ORACLE.md ~/BOOT/NOW.md ~/BOOT/06_TRAPS_CORE.md ~/BOOT/97_MEMORY.md ~/BOOT/ledger2_tail.txt

## 3. 実値

以下は bootpack が STATE から生成する。手で書くな。
