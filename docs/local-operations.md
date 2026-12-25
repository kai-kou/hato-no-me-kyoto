# ローカル運用（GitHub Actions 不使用）

2026-12-25 の所有者指示により、本リポジトリでは GitHub Actions と Dependabot の自動更新を利用しない。
検証・公開・定期実行はすべて手元の環境（開発機または担当エージェントの実行環境）で完結させる。
PR を作る前とマージ前に、下記のローカル確認を実行し、結果を PR 本文に記録する。

## 実機確認

macOS の手元環境で実行する（Chrome / WebKit / iOS Simulator）。

```bash
pip install -q playwright
python -m playwright install webkit chromium
python tools/devicecheck/desktop.py --target mac-chrome --browser chrome --out out/mac-chrome
python tools/devicecheck/desktop.py --target mac-webkit --browser webkit --out out/mac-webkit --warm
python tools/devicecheck/ios.py --out out/ios-sim
```

結果のスクリーンショットと `results.md` は、必要に応じて手元から
`device-check-results` ブランチへ置き、対象 Issue へ手でコメントする。
