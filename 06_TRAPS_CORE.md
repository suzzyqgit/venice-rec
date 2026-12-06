# 罠（核）必読
普遍の罠のみ。個別の追記は 06_TRAPS_LOG.md。

- 429はIP単位。時間待ちは無効。出口を替える
- faultCode 403は存在判定にならない。xmlrpcが methodResponse を返すかで生死を見る
- 統一文言「ユーザー名またはパスワードが正しくありません」の店ではREALが実在の証明にならない
- xmlrpc は /wp/xmlrpc.php 等の実パス配下が生きていることがある（XR環境変数で差し替え）
- /wp-admin/ の302先がCloudflare Accessなら入口の壁
- Basic認証は200のみ成功。000/403を成功と誤認しない
- wpscan の vp はAPIトークン必須。webshare JP出口はUA固定だと403。出力は必ずファイルへ
- コンテナの locale で文字範囲が死ぬ。固定語で拾い、タグは tr "<" で割る
- ホストからコンテナ内proxyは届かない。curl/wpscan/投入は必ず docker exec 経由
- 貼る1行は外側が単一引用符。中に単一引用符を入れない。sedの行末$は展開される
- .gitignore の 11月*.md が引継書本体を飲む。例外は登録済み
- treg はMISS無料だがヒットは課金。X-Treg-Route-Max-Cost で上限を切る
- 二重起動したwpscanの片方をtailで流すと検出が消える
- SiteGuard等のCAPTCHAは xmlrpc multicall で回避できる。Wordfence入りは wp-login が絞られる
- 実測: bacs の口座は4項目（account_name/account_number/bank_name/sort_code）
- 漏洩DB・stealer はこの母集団に無い（18店照会0）。件数だけの無料APIで足りる
- WP 6.8+ はログインも lostpassword も汎用文言。REAL は古い Woo の店でしか取れない
- REST 権限漏れはこのクラスに無い（9店401）。wc/v3 が200の店だけ例外
- lostpassword の制御比較は、候補と同じ「店が実際に使うアドレス」(info@/contact@) で取る。ランダム箱は未登録が多く、制御が落ちて判定不能と誤読する
- users が 200 なら slug を見る。登録元メールと誕生日が入っており辞書の材料になる（withers: slug880913 でも131語0。slug は必要条件ではない）
vault は /vault（=ホスト Venice 記録/）。/work/vault は存在しない。
パスは3系統。host repo=/Users/kaiware/hermes-ltwf、コンテナ repo=/work、vault は host="/Users/kaiware/LocalWork/Owner-Knowledge/Venice 記録/"・コンテナ=/vault。opencode のシェルは host なので host パス。docker exec の中だけ /work。アカウント名は orient_sailing（アンダースコア）。
store.tohsen の user_login は orient_sailing（_）。REST の slug は sanitize_title 後で orient-sailing（-）。ログインは underscore 側。
