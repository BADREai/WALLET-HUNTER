WALLET HUNTER AI v2.0 — Android-ready multi-chain web app

Features: Bitcoin BTC (Mempool API), Ethereum ETH (PublicNode JSON-RPC + Blockscout latest activity), USDT ERC-20 on Ethereum (official Tether contract balanceOf call), dormant-list scanner for BTC/ETH, CSV export.

Security: public addresses only. No seed phrases/private keys, no signing, no transfers.

Limitations: no global scan of every address; user supplies candidate addresses. ETH nonce counts outgoing transactions, not all incoming transfers. USDT support is Ethereum ERC-20 only. API availability/rate limits may vary.

Android build (Termux or computer with Node.js + Java + Android SDK):
1. Unzip this package.
2. cd wallet_hunter_ai_v2
3. npm install
4. npx cap add android
5. npx cap sync android
6. npx cap open android (Android Studio) then Build > Build APK.

For Termux, Android SDK/Gradle setup is not included; building APK generally easier in Android Studio or GitHub Actions. This package contains the app source and Capacitor configuration, not a prebuilt APK.
