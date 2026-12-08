# Phase 34: 外部サービス仕様変化への追従

## 課題

2026-10 の月次実行（8〜10 月分のまとめ処理）で、既存手順と実機の食い違いが見つかった。

1. claude.ai の請求画面が設定モーダル化し、請求書テーブルの各行から PDF を直接ダウンロードする形式に変わった
   （`download/references/anthropic.md` の「表示」→ Stripe ホスト型請求書ページ経由の手順が使えない）
2. MF 連携のカード明細で、Google AI の表記が `services/google-ai.yml` の `mf_search.keyword`
   （`GOOGLE PLAY JAPAN`）と一致しなくなった

## 方針

- `references/anthropic.md` の主手順を「テーブル行の『PDFをダウンロード』リンクをレシピ A でクリック」に書き換える。
  年月導出（テーブル日付列基準）は変更しない
- `services/google-ai.yml` の `mf_search.keyword` を現行表記に合わせて `GOOGLE ONE` に変更する

## 決定事項ログ

### 2026-10-20: 月次実行時に判明した仕様変化を download/register 設定へ反映

- ユーザー指示「スキルも更新してください」により、上記 2 点を反映
- Google AI の検索キーワードは、表記全体（`GOOGLE GOOGLE ONE`）ではなく部分一致で十分な `GOOGLE ONE` を採用
  （理由：`GOOGLE` 単体では他の Google 課金も拾うため。金額照合と併用する前提）
