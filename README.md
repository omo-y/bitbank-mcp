gpt-oss用mcp

CoinbaseのXRP/USDチャート情報を読み取り、チャートをSVGファイルで書き出す。

変更後
# ビルド
docker build -t mcp-xrp-coinbase .

# ログイン（PAT）
docker login ghcr.io -u omo-y -p <YOUR_GH_PAT>

# タグ付け
docker tag mcp-xrp-bitbank ghcr.io/omo-y/mcp-xrp-coinbase:1.0.0

# push
docker push ghcr.io/omo-y/mcp-xrp-coinbase:1.0.0

【注意事項】
差分ファイル内の変更対象文字列が、元ファイルの文字列と異なる場合は、git apply my_patch.diffは失敗する。
原因：文字コードの不一致で発生する場合。
■日本語文字列を含む場合など。
-VS Codeでは正常に表示されるのにPowerShellで文字化けする。
 --VS Codeは、ファイルの文字コードを自動的に判別して正しく表示
 --PowerShellは、自動判別機能がVS Codeほど強力ではなく、特定の文字コード（通常はUTF-8 with BOMやShift JIS）を想定して動作します。そのため、想定外の文字コード（BOMなしUTF-8）のファイルが入力されると、文字化けやエラーが発生します。
■差分ファイルの文字化けによるエラーを解決するには、文字コードを修正してgit applyを実行する必要があります。
■改行コードの違い
Gitは、パッチファイルを適用する際に、改行コードの違いを厳密にチェックする
-Linux/macOSでは、改行コードとしてLF（\n）が使われます。
-Windowsでは、改行コードとしてCRLF（\r\n）が使われます。
■PowerShell / Windows 環境での注意
Git Bash や WSL 上の Linux 環境で実行するのが安全です。
Windows 標準の PowerShell から git apply は利用できますが、文字コード（改行コード CRLF / LF）で失敗することがあります。その場合は一度 WSL に移動して適用すると確実です。
-WSL が使えるなら、WSLシェルで dos2unix README.md my_patch.diff → git apply my_patch.diff も有効です。



