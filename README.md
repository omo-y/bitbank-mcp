gpt-oss用mcp

CoinbaseのXRP/USDチャート情報を読み取り、チャートをSVGファイルで書き出す。

変更後
# ビルド
docker build -t mcp-xrp-coinbase .

# ログイン（PAT）
docker login ghcr.io -u omo-y -p <YOUR_GH_PAT>

# タグ付け
docker tag mcp-xrp-bitbank ghcr.io/omo-y/coinbase:1.0.0

# push
docker push ghcr.io/omo-y/mcp-xrp-coinbase:1.0.0
