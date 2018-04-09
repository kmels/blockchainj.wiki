bip47.4
- Add bip47.Wallet#unsafeRemoveTxHash and tests to remove a transaction from the wallet
- Fix isValidAddress tests

bip47.3
- Add comments to bip47 classes
- Remove start(boolean startBlockChain) from bip47.Wallet. 
- bip47.Wallet#isValidAddress returns true for payment codes.
- Add unit tests for payment codes

bip47.2
- Use network's default fee in notification transaction

bip47
- Functional bip47 send and receive BTC, tBTC, BCH, tBCH