# GdoMail GAS サンプルコード（Resend 対応）

* [← トップページ（導入手順・GASサンプルコード）へ戻る](./index.html)
* **[バックエンド連携仕様書（JSONプロトコル）](./spec.html)** — 独自バックエンドを構築する方向けの技術仕様
* **[プライバシーポリシー](./privacy.html)** — データの取り扱いとセキュリティについて
* **[サポート・お問い合わせ](./support.html)** — 不具合報告・ご質問・よくある確認事項

---

## Sample-GdoMail-Resend.gs
```javascript
/**
 * ============================================================================
 * GdoMail 動作確認用 サンプルバックエンドスクリプト（Resend対応・最小構成）
 * ============================================================================
 * 【仕様（動作確認用）】
 * - 本文形式: プレーンテキストのみ（HTMLメールで送信した場合もテキスト変換して送信）
 * - 送信元(From): 1アドレスのみ
 * - 添付ファイル: 非対応 / Gmail送信済みフォルダへの保存: 非対応
 * 
 * ※HTMLメール対応・添付ファイル・Gmail「送信済み」トレイへの自動保存が必要な場合は、
 *   高機能バックエンド「GdoMailer」をご利用ください。
 * 
 * 【セットアップ手順（Gmail APIの追加は不要です）】
 * 1. 「歯車（プロジェクトの設定）」＞「スクリプト プロパティ」に以下を設定
 *    - AUTH_TOKEN : 拡張機能側と一致させる任意のパスワード
 *    - API_KEY    : ResendのAPIキー（re_xxxxxxxxx）
 *    - SENDERS    : [{"email":"info@example.com","name":"送信者名"}]
 * 2. 「デプロイ」＞「新しいデプロイ」＞「ウェブアプリ」を選択（アクセス: 全員）
 * 3. 発行されたURLをGdoMailの設定画面に貼り付けて接続テストを実行
 * ============================================================================
 */

function doPost(e) {
  function createJsonResponse(obj) {
    return ContentService.createTextOutput(JSON.stringify(obj))
      .setMimeType(ContentService.MimeType.JSON);
  }

  function sha256HexGAS(text) {
    const rawHash = Utilities.computeDigest(Utilities.DigestAlgorithm.SHA_256, text, Utilities.Charset.UTF_8);
    return rawHash.map(function(byte) {
      const v = (byte < 0) ? byte + 256 : byte;
      return ('0' + v.toString(16)).slice(-2);
    }).join('');
  }

  function stripHtmlToText(html) {
    if (!html) return '';
    return html
      .replace(/<br\s*\/?>/gi, '\n')
      .replace(/<\/(p|div|h[1-6]|li|tr)>/gi, '\n')
      .replace(/<[^>]+>/g, '')
      .replace(/&nbsp;/g, ' ')
      .replace(/&amp;/g, '&')
      .trim();
  }

  const props = PropertiesService.getScriptProperties();
  const AUTH_TOKEN = props.getProperty('AUTH_TOKEN');
  const API_URL = props.getProperty('API_URL') || 'https://api.resend.com/emails';
  const API_KEY = props.getProperty('API_KEY');

  try {
    const data = JSON.parse(e.postData.contents);
    const expectedHash = AUTH_TOKEN ? sha256HexGAS(AUTH_TOKEN) : '';
    const isAuthorized =
      (data.authTokenHash && data.authTokenHash === expectedHash) ||
      (data.authToken && data.authToken === AUTH_TOKEN);

    if (!isAuthorized) {
      return createJsonResponse({ error: 'Unauthorized' });
    }

    if (data.action === 'getConfig') {
      return createJsonResponse({ success: true, maxAttachmentMb: 0 });
    }

    if (data.action === 'getSenders') {
      const raw = props.getProperty('SENDERS');
      const allSenders = raw ? JSON.parse(raw) : [];
      return createJsonResponse({
        success: true,
        senders: Array.isArray(allSenders) ? allSenders.slice(0, 1) : [],
        maxAttachmentMb: 0
      });
    }

    // 添付ファイル制限（サンプル版は非対応）
    if (data.attachments && data.attachments.length > 0) {
      return createJsonResponse({ error: '動作確認用サンプルスクリプトでは添付ファイルに対応していません。' });
    }

    if (!API_KEY) {
      return createJsonResponse({ error: 'API_KEY がスクリプトプロパティに設定されていません。' });
    }

    // プレーンテキストのみで送信（HTMLモードで送られた場合もテキスト化して送信）
    const plainText = data.textContent || (data.htmlContent ? stripHtmlToText(data.htmlContent) : '');
    const senderName = data.senderName || data.senderEmail;

    const payload = {
      from: senderName + ' <' + data.senderEmail + '>',
      to: data.to || [],
      subject: data.subject || '(件名なし)',
      text: plainText
    };
    if (data.cc && data.cc.length > 0) payload.cc = data.cc;
    if (data.bcc && data.bcc.length > 0) payload.bcc = data.bcc;

    const response = UrlFetchApp.fetch(API_URL, {
      method: 'post',
      contentType: 'application/json',
      headers: { 'Authorization': 'Bearer ' + API_KEY },
      payload: JSON.stringify(payload),
      muteHttpExceptions: true
    });

    const statusCode = response.getResponseCode();
    const result = response.getContentText() ? JSON.parse(response.getContentText()) : {};

    if (statusCode >= 400) {
      const errMsg = result.message || 'API Error (' + statusCode + ')';
      return createJsonResponse({ error: errMsg });
    }

    return createJsonResponse({ success: true, savedToSent: false });
  } catch (err) {
    return createJsonResponse({ error: err.message });
  }
}
```

---

* [← トップページ（導入手順・GASサンプルコード）へ戻る](./index.html)
* **[バックエンド連携仕様書（JSONプロトコル）](./spec.html)** — 独自バックエンドを構築する方向けの技術仕様
* **[プライバシーポリシー](./privacy.html)** — データの取り扱いとセキュリティについて
* **[サポート・お問い合わせ](./support.html)** — 不具合報告・ご質問・よくある確認事項
