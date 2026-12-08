# Phase 34 KNOWLEDGE

## claude.ai 請求画面（2026-10-20 実機確認）

- `https://claude.ai/settings/billing` に遷移すると `https://claude.ai/new#settings/billing` にリダイレクトされ、
  チャット画面の上に **設定ダイアログ（`dialog "設定"`）** として請求ページが開く。描画まで数秒かかるため、
  直後の snapshot は「読み込み中...」のみのことがある → 数秒待って再取得する
- 請求書テーブル（`table "請求書"`）の列は「日付 / 合計 / ステータス / アクション」。アクション列は
  **`link "PDFをダウンロード"`**（Stripe の PDF 直リンク）で、クリックで download イベントが発生し
  `.playwright-mcp/Invoice-XXXXXXXX-XXXX.pdf` に保存される（新規タブは開かない）
- テーブル日付は毎月 1 日（例：2026年9月1日）。PDF の Date of issue は前月末日
  （例：August 31, 2026、期間 Aug 31–Sep 30）で、日付が 1 日ずれる。MF のカード明細の取引日はテーブル日付と一致する
- セッションが切れていると `/login?from=logout&reauth=1` に飛ばされる（ユーザーの再ログインが必要）

## MF 連携カード明細の Google AI 表記（2026-10-20 実機確認）

- 2026-09-14 の課金で、摘要が `GOOGLE GOOGLE ONE` になっていた（2026-06 時点の `GOOGLE PLAY JAPAN` ではない）

## MF 連携カード明細の Anthropic 表記ゆれ（2026-10-20 実機確認）

- 同じカードの Anthropic 課金でも、月によって摘要が `ANTHROPIC* CLAUDE SUB (SAN FRANCISCO)`（2026-09-01）と
  `ANTHROPIC* CLAUDE SU`（2026-10-01）の 2 通りあった。`mf_search.keyword: ANTHROPIC` はどちらにも部分一致する
- 長い表記の行には自動仕訳ルールが当たらず、借方が MF の推定（algorithm）で「事業主貸」になっていた。
  手動で通信費／サブスクリプション（生成AI）に直し、「自動仕訳ルールとして保存」を付けたまま登録した
  → register Step 5.2 の「借方が明らかに不適切」に該当するケースは、初回以外でも表記ゆれで起こりうる

## MF クラウド会計ログイン

- しばらく使わないとアカウント選択 → パスワード入力を求められる（Playwright プロファイルの MF セッション切れ）

## 2026-12-08 月次実行（10〜12 月分）で判明した挙動

- claude.ai 請求書テーブルのリンクラベルが `link "PDF をダウンロード"`（「PDF」の後に半角スペース）になっていた。
  ref 指定でクリックすれば影響なし
- 「PDF をダウンロード」クリック直後のツール結果に表示される `Downloaded file ...` イベントは、
  **直前のクリック分が遅れて表示される**ことがある（2 件目クリックの結果に 1 件目のファイル名が出た）。
  ファイル名だけで判断せず、`.playwright-mcp/` の最新ファイルを確認し、PDF の請求書番号・Date of issue で照合する
- Anthropic の MF カード明細の取引日が、claude.ai テーブル日付（12/1）より 1 日早い 11/30 になる月があった
  （PDF の Date of issue と同日）。±3 日許容の範囲内で、MF 実取引日を採用した
- Google AI の MF カード明細の取引日が 11/13（アンカー 14 日より 1 日早い）になる月があった
- MF 自動仕訳ルールが摘要まで学習しており、Google AI の明細に過去月の摘要
  （「Google AI Pro 2026年6月請求分（…）」）がプリフィルされていた → 毎回摘要を上書きする必要がある
- 前回（2026-10-20）実行時点で未同期だった Google AI 10/14 分は、12 月時点で未仕訳一覧に入っていた
  （PDF は取得済みだったため登録のみ実施）
- 新キーワード `GOOGLE ONE` で 10/14 分（摘要 `GOOGLE GOOGLE ONE`）を特定できることを確認
- Playwright プロファイルのセッションは約 7 週間空けると claude.ai・Google・MF の 3 つとも切れていた
