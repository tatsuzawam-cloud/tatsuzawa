# 曲の解説2（Shazam → Claudeプロジェクト）ショートカット

中身：ミュージックを認識 → テキスト（曲名・アーティスト・Apple Music URL）→ クリップボードにコピー → Claudeを開く

## Macでの読み込み（1分）
1. `曲の解説2_未署名.shortcut` を「ダウンロード」フォルダに保存
2. ターミナルで次の1行を実行（Macのショートカットで署名します）
   ```
   cd ~/Downloads && shortcuts sign -m anyone -i 曲の解説2_未署名.shortcut -o 曲の解説2.shortcut && open 曲の解説2.shortcut
   ```
3. 「ショートカットを追加」→ iCloud経由でiPhoneに自動で入ります

## iPhoneでの仕上げ（任意・30秒）
- 「Claudeを開く」を「プロジェクトを開く → 曲の解説」に差し替えると、プロジェクトに直接飛びます
