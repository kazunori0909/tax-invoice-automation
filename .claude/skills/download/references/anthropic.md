# Anthropic (Claude) 固有手順

**方式**：claude.ai Billing + レシピ A（Billing に対象月が無い場合は Gmail のメール添付にフォールバック）

## 手順（claude.ai Billing 経由）

1. `https://claude.ai/settings/billing` を開く
   - `https://claude.ai/new#settings/billing` にリダイレクトされ、**設定ダイアログ**（`dialog "設定"`）内に請求ページが表示される
   - 描画に数秒かかる。snapshot が「読み込み中...」のみなら数秒待って再取得する
   - ログイン画面（`/login?...reauth=1`）に飛ばされたらユーザーにログインを依頼して停止
   - 注意：`console.anthropic.com/settings/billing` は API 課金用で**別物**
2. **YYYY-MM の導出**：請求書テーブル（`table "請求書"`：日付 / 合計 / ステータス / アクション）の
   **「日付」列**を基準にする（PDF の Date of issue ではない。理由は下記「注意・落とし穴」参照）
3. 対象行のアクション列 `link "PDF をダウンロード"` をレシピ A でクリック
   → `.playwright-mcp/Invoice-XXXXXXXX-XXXX.pdf` に保存される（新規タブは開かない）→ リネーム移動

## フォールバック（メール経由）

### メールの仕様

| 項目 | 値 |
|------|-----|
| 送信元 | `invoice+statements@mail.anthropic.com` |
| 件名 | `Your receipt from Anthropic, PBC #XXXX-XXXX-XXXX` |
| 添付1 | `Invoice-XXXXXXXX-XXXX.pdf`（欲しいもの） |
| 添付2 | `Receipt-XXXXXXXX-XXXX.pdf`（不要） |

### 手順

1. Gmail 検索：`from:mail.anthropic.com`
2. 対象月の "Your receipt from Anthropic" メールを開く
3. **YYYY-MM の導出**：本文の `Paid MMMM DD, YYYY` から（例：Paid May 31, 2026 → `2026-05`）

```javascript
const body = document.querySelector('.a3s')?.innerText || '';
const match = body.match(/Paid\s+(\w+)\s+\d+,\s+(\d{4})/);
```

4. Invoice PDF の添付をレシピ A でダウンロード → リネーム移動
5. メールも見つからない場合はユーザーに報告して停止

## 注意・落とし穴

- 「PDFをダウンロード」リンクの URL（Stripe の `acct_xxx` を含む）は機密扱い
- PDF はどちらのルートでも同一（Stripe 生成の Invoice PDF。メール添付はその写し）
- **claude.ai の請求書テーブルの日付と PDF の Date of issue は1日ズレることがある**
  （契約更新日が月境界付近のためタイムゾーン差で前日になる）。
  **年月の判定は必ず claude.ai テーブル側の日付を使う**（MF 連携のカード明細の取引日と一致するのはこちら）

## 確認済み実例

- claude.ai 経由（2026-10-20 実機確認、9・10月分）：テーブル日付「2026年9月1日」の PDF は
  Date of issue が August 31, 2026（期間 Aug 31–Sep 30）。テーブル側（9月）を年月として採用し、
  MF 連携データの取引日（9/1）と一致することを確認
- メール経由（2026-06-01 実行）：検索 `from:mail.anthropic.com` でヒット。添付の aria-label クリックで `.playwright-mcp/` に自動保存
