#### Disclaimer
CardanoLite is not created by Cardano Foundation. The official Cardano team did not review this code and is not responsible for any damage it may cause you. The CardanoLite project is in alpha stage and should be used for penny-transactions only. We appreciate the feedback, especially a review of the crypto-related code.

## Topics

- **[Privacy and security](#privacy-and-security)**
  - [How does Cardanolite handle sensitive data?](#data-security)
  - [What is `mnemonic`?](#mnemonic)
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

- **[Sending ADA](#sending-ada)**
  - [How do transaction fees work?](#fee)
  - [What is the minimum and maximum amount I can send?](#amount)
  - [It says Transaction successful, but the balance didn't change.](#send-delay)

- **[Receiving ADA](#receiving-ada)**
  - [Where are my addresses to receive ADA?](#get-ada)
  - [What do used and unused addresses mean?](#un-used-addresses)
  - [What do "used" addresses mean?](#used-addresses)
  - [Can I use `Already Used Addresses` to receive funds?](#can-i-use-used-addresses)
  - [It says Transaction successful, but the balance and transaction history didn't change.](#send-delay)

***
### Privacy and security

**You are fully responsible for keeping your credentials safe!**<br>

##### <a id="data-security">How does Cardanolite handle sensitive data?</a>
When you load a wallet in CardanoLite, a wallet instance is created in your browser and stays there until you log out or close the tab. No sensitive data are sent outside. All the relevant data about addresses - their balances and transaction history, are fetched from our [fork](https://github.com/vacuumlabs/cardanolite-sl) of the official [Cardano blockchain explorer](https://cardanoexplorer.com/) API hosted at https://explorer.cardanolite.com. The transactions are constructed and signed inside your browser and the signed transaction (not sensitive, since nobody can modify it without your private keys) is submitted to the Cardano network via our proxy, because the browser cannot send raw TCP requests, which is [the protocol](https://cardanodocs.com/technical/protocols/network-transport/) of the Cardano transaction submission nodes.

We are working on [Trezor model T](https://trezor.io/) support to avoid handling sensitive data (i.e. private keys) even in your own computer.

##### <a id="mnemonic">What is `mnemonic`?</a>
A mnemonic is a passphrase consisting usually of 12 or 24 words which serves as a seed to restore the addresses and their respective public and private keys associated with your wallet. A mnemonic looks something like this: `civil void tool perfect avocado sweet immense fluid arrow aerobic boil flash`

We use the same mnemonics and address/keypairs derivation scheme as [Deadalus](https://daedaluswallet.io/) - the official Cardano wallet, following the [BIP 39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki) standard.

##### <a id="keep-safe">How to keep my wallet safe?</a>
- Beware of phishing - bookmark your crypto related sites, then use those bookmarks and only those. Do not trust links in e-mail, private messages etc. and under any circumstances fill your sensitive data there. 
- Do not send your credentials via e-mail. 
- Do not store your mnemonic as plain text anywhere on your device. We recommend storing it written by hand on paper and keeping it safe.
- Double check addresses when sending funds. Submitted transactions cannot be reverted.
- Use a hardware wallet. We are working on [Trezor Model T](https://trezor.io/) support right now, so it will be available soon.

##### <a id="lost-mnemonic">I have forgotten or lost my mnemonic</a>
Cardanolite does not permanently store any data related to your wallet - each time you reload the page, you have to reinsert the [mnemonic](#mnemonic) - the root password to your account. If you lose it, we cannot help you with restoring it.

##### <a id="hw-wallets">Why hardware wallets are worth it?</a>
Computers might be vulnerable to attacks on program and operating system level. Thus the best security for your private key/passphrase is to store it where no one can steal it from. Dedicated hardware wallets - vaults e.g. [Trezor](https://trezor.io/) or [Ledger](https://www.ledgerwallet.com/) are better since the private key never leaves the device when signing transactions.
  
CardanoLite support for [Trezor model T](https://trezor.io/) is in progress.

### Daedalus compatibility

##### <a id="#daedalus-export">Can I use my CardanoLite wallet in Daedalus?</a>
**Yes** You can decide at any time to import your CardanoLite wallet in [Daedalus](https://daedaluswallet.io/), the official Cardano wallet. **But** after using the wallet to send funds or receiving them to unused addresses in Daedalus, we do not recommend using it again in Cardanolite, since it manages the addresses in a different way than Daedalus which may result in a part of the funds being innaccessible in Cardanolite afterwards. If you would like to return to Cardanolite, we recommend creating a new wallet and sending the funds there from the old one.

##### <a id="daedalus-in">Can I use my Daedalus wallet in CardanoLite?</a>
**No**, because Daedalus currenctly generates new addresses randomly and Cardanolite uses only a certain range of addresses, you will most likely see in Cardanolite zero balance.

### Creating a new wallet

##### <a id="create">How to create a new wallet?</a>
Currently, there is only the option to create a wallet directly on the website, through generating a new [mnemonic](#mnemonic) there. You may also use [mnemonics](#mnemonic) generated by any BIP-39 compliant generator. 

### Accessing an existing wallet

##### <a id="open">How can I access my CardanoLite wallet?</a>
For now, we support only access by a [mnemonic](#mnemonic). Support for encrypted JSON files and [hardware wallets](#hw-wallet) [Trezor model T](https://trezor.io/) is in progress.

##### <a id="balance">Where is the wallet balance fetched from?</a>
The balance shown is fetched from our own [Cardano blockchain explorer](https://cardanoexplorer.com/) (fork)[https://github.com/vacuumlabs/cardanolite-sl], hosted at (https://explorer.cardanolite.com). The communication with the blockchain explorer does not involve the exchange of any sensitive data (i.e. private keys), therefore it is safe.

It is also worth noting that Cardanolite searches sequentially only a certain range of addresses, starting from the initial address and ending when 5 consecutive addresses are found to be never used (no transactions recorded with them) in the blockchain explorer. This number is generally called "[gap limit](https://blog.blockonomics.co/bitcoin-what-is-this-gap-limit-4f098e52d7e1)".

### Sending ADA

##### <a id="fee">How do transaction fees work?</a>
Each transaction in the Cardano network [costs a fee](https://cardanodocs.com/cardano/transaction-fees/). There aren't any additional charges incurred by Cardanolite. The fee depends linearly on the transaction size in bytes and currently it's usually around 0.17-0.2 ADA. The transaction size is influenced mainly by the number of transaction inputs which may vary depending on your transaction history. Intuitively - the more small inbound transactions you have, the bigger your fees for future outbound transactions may be. You can learn more about Cardano transactions in the [Official Docs](https://cardanodocs.com/cardano/transactions/).

##### <a id="amount">What is the minimum and maximum amount I can send?</a>
Transaction amount in Cardano works with the precision 0.000001 ADA = 1 Lovelace. Thus you must send at least 0.000001 ADA.

The maximum amount sent can be at most your wallet balance minus the [fee](#fee) for that transaction, which may vary.

The absolute maximum amount you can theoretically currently send in Cardanolite is 9007199254.740991 ADA ((2^53 - 1) / 10^6). In the future it may be raised to 45000000000000000 which is the absolute limit for Cardano transactions, as stated in their [docs](https://cardanodocs.com/cardano/transactions/).

##### <a id="send-delay">It says Transaction successful, but the balance and transaction history didn't change.</a>
You might not see the transaction history and balance updated immediately after performing the transaction, but do not worry, balance and history are based on public [Cardano blockchain explorer](https://cardanoexplorer.com/) API data, which might be delayed for a minute. Please wait ~20 seconds and try to refresh the wallet again.

### Receiving ADA

##### <a id="get-ada">Where are my addresses to receive ADA?</a>
You can see your addresses to receive funds when you navigate to the `Receive` tab in the upper menu. It is preferred to use new address to receive funds for enhanced privacy.

For each address, there is a copy to clipboard button <img src="https://github.com/vacuumlabs/cardano/raw/master/public_wallet_app/assets/copy.png"  alt="copy icon" height="14"> 
and a link to Cardano blockchain explorer <img alt="link to CardanoExplorer" height="14" src="https://github.com/vacuumlabs/cardano/raw/master/public_wallet_app/assets/link.png">, where you can check address history and get QR code for easier address sharing.

##### <a id="used-addresses">What do "used" addresses mean?</a>
Used addresses are addresses that were involved in at least one transaction.

##### <a id="can-i-use-used-addresses">Can I use `Already Used Addresses` to receive funds?</a>
**Yes**, it will work fine. Using new addresses for receiving funds increases your privacy because it is harder to determine/estimate your wallet balance and it also prevents holding funds on an address that had its public key revealed in a transaction. Revealing the public key is currently safe, since it isn't possible to get the private key from it with current knowledge and computational resources.
