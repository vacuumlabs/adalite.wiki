#### Disclaimer
CardanoLite is not created by Cardano Foundation. The official Cardano team did not review this code and is not responsible for any damage it may cause you. The CardanoLite project is in alpha stage and should be used for penny-transactions only. We appreciate the feedback, especially a review of the crypto-related code.

## Topics

- **[Privacy and security](#privacy-and-security)**
  - [How does CardanoLite handle sensitive data?](#data-security)
  - [What is a mnemonic?](#mnemonic)
  - [How to keep my wallet safe?](#keep-safe)
  - [I have forgotten or lost my mnemonic](#lost-mnemonic)
  - [Why hardware wallets are worth it?](#hw-wallets)

- **[Daedalus compatibility](#daedalus-compatibility)**
  - [Can I use my Daedalus wallet in CardanoLite?](#daedalus-in)
  - [Can I use my CardanoLite wallet in Daedalus?](#daedalus-export)

- **[Creating a new wallet](#creating-a-wallet)**
  - [How to create a new wallet?](#create)

- **[Accessing an existing wallet](#accessing-an-existing-wallet)**
  - [How can I access my CardanoLite wallet?](#open)
  - [Where is the wallet balance fetched from?](#balance)
  - [Why do I see only 10 receive addresses?](#10-addresses)
  - [What if I don't see any balance on my wallet or it is lower than it should be?](#low-balance)

- **[Sending ADA](#sending-ada)**
  - [How do transaction fees work?](#fee)
  - [What is the minimum and maximum amount I can send?](#amount)
  - [It says Transaction successful, but the balance and transaction history didn't change.](#send-delay)

***
### Privacy and security

**You are fully responsible for keeping your credentials safe!**<br>

##### <a id="data-security">How does CardanoLite handle sensitive data?</a>
When you load a wallet in CardanoLite, a wallet instance is created in your browser and stays there until you log out or close the tab. No sensitive data are sent outside. All the relevant data about addresses - their balances and transaction history - are fetched from our [fork](https://github.com/vacuumlabs/cardanolite-sl) of the official [Cardano blockchain explorer](https://cardanoexplorer.com/) API hosted at https://explorer.cardanolite.com. The transactions are constructed and signed inside your browser and the signed transaction (not sensitive, since nobody can modify it without your private keys) is submitted to the Cardano network via our proxy, because the browser cannot send raw TCP requests, which is [the protocol](https://cardanodocs.com/technical/protocols/network-transport/) of the Cardano transaction submission nodes.

We are working on [Trezor model T](https://trezor.io/) support to avoid handling sensitive data (i.e. private keys) even in your own computer.

##### <a id="mnemonic">What is a mnemonic?</a>
A mnemonic is a passphrase, consisting usually of 12 or 24 words, which serves as a seed to restore the addresses and their respective public and private keys associated with your wallet. A mnemonic looks something like this: `civil void tool perfect avocado sweet immense fluid arrow aerobic boil flash`

We use the same mnemonics and address/keypairs derivation scheme as [Deadalus](https://daedaluswallet.io/) - the official Cardano wallet, following the [BIP 39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki) standard.

##### <a id="keep-safe">How to keep my wallet safe?</a>
- Beware of phishing - bookmark your crypto related sites, then use those bookmarks and only those. Do not trust links in e-mail, private messages etc. and under any circumstances fill your sensitive data there. 
- Do not send your credentials via e-mail. 
- Do not store your mnemonic as plain text anywhere on your device. We recommend storing it written by hand on paper and keeping it safe.
- Double check addresses when sending funds. Submitted transactions cannot be reverted.
- Use a hardware wallet. We are working on [Trezor Model T](https://trezor.io/) support right now, so it will be available soon.

##### <a id="lost-mnemonic">I have forgotten or lost my mnemonic</a>
CardanoLite does not permanently store any data related to your wallet - each time you reload the page, you have to reinsert the [mnemonic](#mnemonic) - the root password to your account. If you lose it, we cannot help you with restoring it.

##### <a id="hw-wallets">Why hardware wallets are worth it?</a>
Computers might be vulnerable to attacks on program and operating system level. Thus the best security for your private key/passphrase is to store it where no one can steal it from. Dedicated hardware wallets - vaults e.g. [Trezor](https://trezor.io/) or [Ledger](https://www.ledgerwallet.com/) are better since the private key never leaves the device when signing transactions.
  
CardanoLite support for [Trezor model T](https://trezor.io/) is in progress.

### Daedalus compatibility

##### <a id="#daedalus-export">Can I use my CardanoLite wallet in Daedalus?</a>
Yes, you can decide at any time to import your CardanoLite wallet in [Daedalus](https://daedaluswallet.io/), the official Cardano wallet. But after using the wallet to send funds or receiving them to unused addresses in Daedalus, we do not recommend using it again in CardanoLite, since it manages the addresses in a different way than Daedalus which may result in a part of the funds being inaccessible in CardanoLite afterwards. If you would like to return to CardanoLite, we recommend moving the funds to some of the CardanoLite receive addresses.

##### <a id="daedalus-in">Can I use my Daedalus wallet in CardanoLite?</a>
Yes, but bear in mind that Daedalus currently generates new addresses randomly and CardanoLite uses only a certain range of addresses, so you will most likely see zero balance in CardanoLite. But all the transactions you make with addresses generated by Cardanolite should be recognized and almost immediately synced by Daedalus.

### Creating a new wallet

##### <a id="create">How to create a new wallet?</a>
Currently, there is only the option to create a wallet directly on the website, through generating a new [mnemonic](#mnemonic) there. You may also use [mnemonics](#mnemonic) generated by any BIP-39 compliant generator. After creating the wallet, you can export it as an encrypted JSON that you can load the next time instead of typing the whole mnemonic.

### Accessing an existing wallet

##### <a id="open">How can I access my CardanoLite wallet?</a>
For now, we support access by a [mnemonic](#mnemonic) and encrypted JSON. Support for [hardware wallets](#hw-wallet) [Trezor model T](https://trezor.io/) is coming soon.

##### <a id="balance">Where is the wallet balance fetched from?</a>
The balance shown is fetched from our own [Cardano blockchain explorer](https://cardanoexplorer.com/) [fork](https://github.com/vacuumlabs/cardanolite-sl), hosted at https://explorer.cardanolite.com. The communication with the blockchain explorer does not involve the exchange of any sensitive data (i.e. private keys), therefore it is safe.

##### <a id="10-addresses">Why do I see only 10 receive addresses?</a>

CardanoLite restricts the number of addresses per wallet to 10 to provide the best user experience since it is a web wallet and all the data have to be fetched from the network.

##### <a id="low-balance">What if I don't see any balance on my wallet or it is lower than it should be?</a>
CardanoLite currently provides access and checks balance only on first 10 sequentially derived addresses for each wallet. If you created or accessed your wallet with another tool (for example official Daedalus wallet) and generated some addresses with it, it is very likely that this tool used different derivation sequence for addresses generation (or even did random addresses generation) and CardanoLite simply won't check the balance of these addresses. No matter how the addresses of your wallet were generated, they should be always accessible with official Daedalus client.

### Sending ADA

##### <a id="fee">How do transaction fees work?</a>
Each transaction in the Cardano network [costs a fee](https://cardanodocs.com/cardano/transaction-fees/). There aren't any additional charges incurred by CardanoLite. The fee depends linearly on the serialized transaction size in bytes and currently it's usually around 0.17-0.2 ADA per transaction. The transaction size is influenced mainly by the number of transaction inputs, which may vary depending on your transaction history. Intuitively - the more small inbound transactions you have, the bigger your fees for future outbound transactions may be. You can learn more about Cardano transactions in the [Official Docs](https://cardanodocs.com/cardano/transactions/).

##### <a id="amount">What is the minimum and maximum amount I can send?</a>
Transaction amount in Cardano works with the precision 0.000001 ADA = 1 Lovelace. Therefore you must send at least 0.000001 ADA.

The maximum amount sent can be at most your wallet balance minus the [fee](#fee) for that transaction, which may vary.

The absolute maximum amount you can theoretically currently send in CardanoLite is 9007199254.740991 ADA ((2^53 - 1) / 10^6). In the future it may be raised to 45000000000000000 which is the absolute limit for Cardano transactions, as stated in their [docs](https://cardanodocs.com/cardano/transactions/).

##### <a id="send-delay">It says Transaction successful, but the balance and transaction history didn't change.</a>
You might not see the transaction history and balance updated immediately after performing the transaction, but do not worry, balance and history are based on public [Cardano blockchain explorer](https://cardanoexplorer.com/) API data, which might be delayed for a minute. Please wait ~20 seconds and try to refresh the wallet again. Also, as the Cardano blockchain is very fast and there is no transaction backlog, we don't track pending transaction in the transaction history.
