# Blockchain Portfolio Core

独立してbuildできる、read-onlyの分析ライブラリ。旧WebUI、pandas/float経路、設定、環境変数、home、DBをimport時に読み込まない。

- `blockchain_portfolio.model`: chain + contract/mint/nativeの資産ID、整数base units + decimalsの保有量、Decimal価格、明示された残存取得原価、取得範囲。
- `providers`: 固定されたEVM/Solanaのread RPC。口座参照・観測時刻・transportを呼出側から渡す。送信/署名/鍵/既定の保存先を持たない。
- `value_holding`: 単一保有の評価額と、渡された原価が一致する場合の含み損益。時刻・price setは呼出側が指定する。原価や価格が不明ならnullを保持する。
- `quotes`: Krakenの固定公開spot APIからSOLUSD/ETHUSD/USDCUSDの直近1約定を読む。通貨・価格種別・約定時刻を保持し、資産との対応付けはconsumerが行う。
- `history`（0.6.0）: callerが渡したZerion year応答を純粋に検証する。口座参照、Ethereum/Arbitrum/SoneiumまたはSolana、USD、`only_simple`の対応と、指定chainのpositions/transactions対応を検査する。HTTP・認証・保存は行わない。

`parse_zerion_year_chart`は[公式chart契約](https://developers.zerion.io/api-reference/wallets/get-wallet-balance-chart)の日次整列を扱う。取得時刻直後のUTC日境界までの終端は許容するが、未来の点は採用せず除外件数を返す。日付の欠落を補間せず、数値は整数/文字列/Decimalからのみ読み、JSONのfloat経由を拒否する。wallet/tokenの所有・原価・入出金調整済み損益や全資産の完全性は証明しない。応答の正確な数値・取得時刻と認証値の分離はcallerが管理する。

EVMはEthereumのETH・ネイティブUSDC・stETH・USDT、ArbitrumのETH・ネイティブUSDCと、Soneium mainnetのETH・USDC.e。Soneiumは[公式network情報](https://docs.soneium.org/docs/builders/sfa)のchain ID 1868とRPCを固定し、同一blockで読む。[公式bridge資料](https://docs.soneium.org/docs/users/bridging)にあるUSDC.eは別contract/coverageとして保持し、ネイティブUSDCや同価格とは扱わない。Solanaはnative SOL、legacy SPL、Token-2022。DeFi/NFT評価、その他token/networkは未対応として明示する。失敗を空残高や0へ変えず、coverageを返す。例外本文・RPC URLを結果へ入れない。

RPCは`blockchain-portfolio-core/<version>`のUser-Agentでアプリを識別する。Python標準の識別名がHTTP 403 / Cloudflare 1010になる場合に対する[公式の設定案内](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-1xxx-errors/error-1010/)に沿う。ブラウザの識別名は使わず、固定接続先・TLS検証・redirect拒否・失敗時のcoverageを維持する。

trading-opsはconsumerの一つ。口座一覧・所有区分・取得原価の根拠・内部送金照合・採用する資産表現・実験帰属・保存・UIのpolicyはconsumerが管理する。SDKは所有者を推測せず、異なる口座の合計や期間損益を計算しない。

```sh
PYTHONPATH=packages/portfolio-core/src python3 -m unittest discover -s packages/portfolio-core/tests -v
python3 -m pip wheel --no-deps ./packages/portfolio-core -w /path/to/wheelhouse
```

配布対象はこのsubprojectだけ。root全体、legacy data/output、設定、テストfixtureをwheelへ入れない。consumerはimmutable commitとpackage subdirectoryを指定し、正規化行/評価結果にSDK版とschema版を残す。

価格参照は[Kraken Recent Trades](https://docs.kraken.com/api-reference/market-data/get-recent-trades)。GET先・product・応答keyを固定し、redirect/認証探索/暗黙fallbackを持たない。JSON数値はDecimal文字列で読み、時刻をfloatへ変換しない。`kraken_quote(product, payload, at=...)` はreceipt clockをcallerが指定する。`Price.kind` は任意の価格種別で、valuationにも記録する。直近約定は執行可能価格や全venue共通の公正価値を保証しない。


0.4.0ではEthereumのstETHとUSDTを[発行元Lido](https://docs.lido.fi/deployed-contracts/)・[Tether](https://tether.to/en/supported-protocols/)のcontractで固定し、他の保有と同じblockのbalanceOfを読む。stETHはrebasing ERC-20の現在数量であり、shares・基礎ETH・ステーキング預託残高を別の保有として作らない。

`coingecko_get` / `coingecko_quote`は[contract指定の公開価格API](https://docs.coingecko.com/demo/reference/simple-token-price)をEthereum stETH/USDTの各1 contractに限定して読む。更新時計とDecimal数値を保持し、価格種別は`reference`（集約された参考価格）。ETHと同価格、USDT=1 USDと仮定せず、認証探索・有料化・別経路fallbackは持たない。欠測や古い価格の扱いはconsumerが決める。

0.5.0はSolanaの価格接続用に、[公開coin一覧](https://docs.coingecko.com/demo/reference/coins-list)の`platforms.solana`とcaller指定mintを大文字小文字も含め完全一致で照合する。未掲載・複数ID一致は選ばず、記号や名称の一致を代用しない。選べたcoin IDだけを[価格API](https://docs.coingecko.com/demo/reference/simple-price)へ最大64件の一括照会で送り、Decimal参考価格・提供元更新時刻を保持する。wallet、数量、原価を価格APIへ送らない。catalog 32MiB、価格2MiB、timeout20秒、redirect拒否。レート制限時の再送・別provider fallback・認証探索は無い。catalogの取得/照合digestと採用価格の鮮度はconsumerが記録する。tokenの売却可能性・安全性やNFT/DeFiの価値を証明する機能ではない。

0.7.0 adds fixed unauthenticated GMO NAC/JPY ticker bytes and strict Decimal quote parsing. See https://api.coin.z.com/docs/ . Exact ticker/provider/receipt clocks and raw SHA256 are retained. `last_trade` is a different-venue reference, not executable proceeds. Consumer owns freshness and asset mapping. No account quantity or credentials are sent.

0.8.0: fixed unauthenticated Coincheck public reference rates for BTC/XLM/IOST against JPY and ECB90-day EUR cross-rate XML. Exact raw bytes, hashes, Decimal and missing provider price clock retained. Sources: https://coincheck.com/ja/documents/exchange/api and https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html . FX publication/adoption and ownership policy remain consumer concerns.

0.8.2 adds NAC/JPY to the [Coincheck public reference rate](https://coincheck.com/ja/documents/exchange/api). The rate uses the caller’s observation clock and preserves the unknown market update time.
