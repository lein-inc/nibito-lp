# ニビト LP（デザイン確認用・パスワード保護）

- 公開: https://lein-inc.github.io/nibito-lp/ （pw: nibito-lp-2026）
- 生成元: `~/Desktop/claude_data/nibito/lp_mock/index.html`（平文はこのリポジトリに置かない）
- 暗号化: `STATICRYPT_PASSWORD="nibito-lp-2026" npx -y staticrypt ~/Desktop/claude_data/nibito/lp_mock/index.html -d . --short --remember 30 -t password_template_mono.html --template-title "ニビト サイト構成 確認用（デザイン未着手）" --template-instructions "パスワードを入力してください" --template-button "閲覧する" --template-placeholder "パスワード" --template-error "パスワードが違います" --template-toggle-show "パスワード表示" --template-toggle-hide "パスワード非表示" --template-remember "このブラウザで30日間記憶する"`
