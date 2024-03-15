## This page might be outdated due to the Shelley update!

#### Disclaimer
AdaLite is not created by Cardano Foundation, Emurgo, or IOHK. The official Cardano team has not reviewed this code and is not responsible for any damage it may cause you. The AdaLite does not store your private keys and you are responsible for storing them safely. Please be aware that if your computer is compromised, your mnemonic may be leaked when used as the access method on Adalite. We encourage you to use AdaLite with a hardware wallet for maximum safety. We appreciate feedback, especially a review of the crypto-related code.

## Topics

- **[Privacy and Security](#privacy-and-security)**
  - [How does AdaLite handle sensitive data?](#data-security)
  - [What is a mnemonic?](#mnemonic)
  - [How to keep my wallet safe?](#keep-safe)
  - [I have forgotten or lost my mnemonic](#lost-mnemonic)

- **[Hardware Wallets](#hardware-wallets)**
  - [What hardware wallets does AdaLite support?](#hw-wallets-support)
  - [Why hardware wallets are worth it?](#why-hw-wallets)
  - [How to use AdaLite with Trezor/Ledger/BitBox02 hardware wallets?](#how-to-use-with-trezor)

- **[Compatibility With Other Wallets](#compatibility-with-other-wallets)**
  - [Can I use my AdaLite wallet in Daedalus?](#daedalus-export)
  - [Can I use my Daedalus wallet in AdaLite?](#daedalus-in)
  - [Is AdaLite compatible with Yoroi?](#yoroi-compatibility)

- **[Creating a New Wallet](#creating-a-new-wallet)**
  - [How to create a new mnemonic wallet?](#create)
  - [How to create a new HW wallet?](#create-HW)

- **[Accessing an Existing Wallet](#accessing-an-existing-wallet)**
  - [How can I access my AdaLite wallet?](#open)
  - [Where is the wallet balance fetched from?](#balance)
  - [Why do I see only 20 receive addresses?](#20-addresses)
  - [What if I don't see any balance on my wallet or it is lower than it should be?](#low-balance)

- **[Sending ADA](#sending-ada)**
  - [How do transaction fees work?](#fee)
  - [What is the minimum and maximum amount I can send?](#amount)
  - [It says Transaction successful, but the balance and transaction history didn't change.](#send-delay)

***
### Privacy and Security

**You are fully responsible for keeping your credentials safe!**<br>

##### <a id="data-security">How does AdaLite handle sensitive data?</a>
When you load a wallet in AdaLite, a wallet instance is created in your browser and stays there until you log out or close the tab. No sensitive data are sent outside. All the relevant data about addresses - their balances and transaction history - are fetched from our own backend service, hosted at https://explorer2.adalite.io. The transactions are constructed and signed inside your browser and the signed transaction (not sensitive, since nobody can modify it without your private keys) is submitted to the Cardano network via our proxy, because the browser cannot send raw TCP requests, which is [the protocol](https://cardanodocs.com/technical/protocols/network-transport/) of the Cardano transaction submission nodes.

We encourage you to use [Trezor model T/Safe 3](https://trezor.io/?offer_id=12&aff_id=1071&source=help) or [Ledger Nano](https://shop.ledger.com/?r=8410116f31f3) hardware wallet to avoid handling sensitive data (i.e. private keys) directly on your own computer.

##### <a id="mnemonic">What is a mnemonic?</a>
A mnemonic is a passphrase, consisting usually of 12 or 24 words, which serves as a seed to restore the addresses and their respective public and private keys associated with your wallet. A mnemonic looks something like this: `civil void tool perfect avocado sweet immense fluid arrow aerobic boil flash`

We use the same mnemonics and address/keypairs derivation scheme as [Deadalus](https://daedaluswallet.io/) - the official Cardano wallet, following the [BIP 39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki) standard.

##### <a id="keep-safe">How to keep my wallet safe?</a>
- Beware of phishing - bookmark your crypto related sites, then use those bookmarks and only those. Do not trust links in e-mail, private messages etc. and under any circumstances fill your sensitive data there. 
- Do not send your credentials via e-mail. 
- Do not store your mnemonic as plain text anywhere on your device. We recommend storing it written by hand on paper and keeping it safe.
- Double check addresses when sending funds. Submitted transactions cannot be reverted.
- Use a hardware wallet. We currently support [Trezor Model T/Safe 3](https://trezor.io/?offer_id=12&aff_id=1071&source=help) and [Ledger Nano S and Nano X](https://shop.ledger.com/?r=8410116f31f3).

##### <a id="lost-mnemonic">I have forgotten or lost my mnemonic</a>
AdaLite does not permanently store any data related to your wallet - each time you reload the page, you have to log in again. If you lose the mnemonic, either to log into Adalite or to recover your hardware wallet, we cannot help you with restoring it.

### Hardware Wallets

#### <a id="hw-wallets-support">What hardware wallets does AdaLite support?</a>
AdaLite currently supports [Trezor model T/Safe 3](https://trezor.io/?offer_id=12&aff_id=1071&source=help) and Ledger Nano S and Nano X. Support for other hardware wallets might be added later.

##### <a id="why-hw-wallets">Why hardware wallets are worth it?</a>
Computers might be vulnerable to attacks on program and operating system level. Thus the best security for your private key/passphrase is to store it where no one can steal it from. Dedicated hardware wallets - vaults e.g. [Trezor](https://trezor.io/?offer_id=12&aff_id=1071&source=help) or [Ledger](https://www.ledger.com?r=8410116f31f3) are better since the private key never leaves the device when signing transactions.

#### <a id="how-to-use-with-trezor">How to use AdaLite with Trezor/Ledger/BitBox02 hardware wallets?</a>
Here are links to the respective tutorials:
* [Trezor](https://wiki.trezor.io/Cardano_(ADA))
* [Ledger](https://github.com/vacuumlabs/adalite/wiki/How-to-use-Ledger-Nano-S-and-Nano-X-with-AdaLite)
* [BitBox02](https://shiftcrypto.support/help/en-us/35-adalite-cardano/176-adalite-guide)

### Compatibility With Other Wallets

AdaLite generates by default 15-word mnemonics which can be used in Yoroi as well. Until March 26th, 2019, AdaLite generated 12-word mnemonics which were compatible with Daedalus. You can still use both 12 and 15 words mnemonics and AdaLite would recognize them. Details about AdaLite's interoperability with Yoroi and Daedalus are explained below.

##### <a id="yoroi-compatibility">Is AdaLite compatible with Yoroi?</a>
Yes. If you have a 12-word mnemonic from AdaLite, you can import it to Yoroi through the "Import Daedalus Wallet" option in the top right corner of the Yoroi extension. If you have a 15-word mnemonic, you can use it both in AdaLite and Yoroi. Hardware wallets managed with Yoroi can also be managed on AdaLite and vice versa, from March 2019. If you use more than [10 addresses](#20-addresses) on your wallet in Yoroi, we will display all used addresses in AdaLite.

##### <a id="daedalus-export">Can I use my AdaLite wallet in Daedalus?</a>
Yes, in case you still have a 12-word mnemonic, you can decide at any time to import your AdaLite wallet to [Daedalus](https://daedaluswallet.io/), the official Cardano wallet. But after using the wallet to send funds or receiving them to unused addresses in Daedalus, we do not recommend using it again in AdaLite, since it manages the addresses in a different way than Daedalus which may result in a part of the funds being inaccessible in AdaLite afterward. If you would like to return to AdaLite, we recommend moving the funds to some of the AdaLite receive addresses.

##### <a id="daedalus-in">Can I use my Daedalus wallet in AdaLite?</a>
Yes, but bear in mind that Daedalus currently generates new addresses randomly and AdaLite uses only a certain range of addresses, so you will most likely see zero balance in AdaLite. But all the transactions you make with addresses generated by AdaLite should be recognized and almost immediately synced by Daedalus.

### Creating a New Wallet

##### <a id="create">How to create a new mnemonic-based wallet?</a>
Mnemonic wallets can be created directly on the website, through generating a new [mnemonic](#mnemonic) there. You may also use [mnemonics](#mnemonic) generated by any BIP-39 compliant generator. After creating the wallet, you can export it as an encrypted JSON that you can load the next time instead of typing the whole mnemonic.

##### <a id="create-HW">How to create a new HW wallet?</a>
You can create a new [Trezor model T/Safe 3](https://trezor.io/?offer_id=12&aff_id=1071&source=help) wallet by following instructions on [Trezor website](https://wiki.trezor.io/User_manual). Further instructions how to set-up ADA wallet are to be found [in this short Trezor tutorial](https://wiki.trezor.io/Cardano_(ADA)).

For Ledger Nano S and Nano X follow this [tutorial](https://github.com/vacuumlabs/adalite/wiki/How-to-use-Ledger-Nano-S-and-Nano-X-with-AdaLite).

### Accessing an Existing Wallet

##### <a id="open">How can I access my AdaLite wallet?</a>
For now, we support access by a [mnemonic](#mnemonic), encrypted JSON and [hardware wallets](#hw-wallet) [Trezor Model T/Safe 3](https://trezor.io/?offer_id=12&aff_id=1071&source=help) and Ledger Nano S and Nano X.

##### <a id="balance">Where is the wallet balance fetched from?</a>
The balance shown is fetched from our own [backend service](https://github.com/vacuumlabs/adalite-backend-service), hosted at https://explorer2.adalite.io. The communication with the blockchain explorer does not involve the exchange of any sensitive data (i.e. private keys), therefore it is safe.

##### <a id="20-addresses">Why do I see only 20 receive addresses?</a>

AdaLite restricts the number of addresses per wallet to 20 to provide the best user experience since it is a web wallet and all the data have to be fetched from the network. The only exception are wallets that have been used on other compatible interfaces (such as Yoroi, but not Daedalus) that have more than 10 active addresses - here we will discover and display all addresses up to the last used address.

##### <a id="low-balance">What if I don't see any balance on my wallet or it is lower than it should be?</a>
Although AdaLite commonly limits the number of active addresses to 20, we became [Icarus](https://iohk.io/blog/iohk-release-icarus-to-the-cardano-community/) compliant in March 2019 and we follow the same address discovery process as Yoroi and we will show correct balance also if you import address from different Icarus compliant wallet (such as Yoroi).

But if you created or accessed your wallet with Icarus non-compliant tool (for example official Daedalus wallet in the Byron-era) and generated some addresses with it, it is very likely that this tool used a different derivation sequence for addresses generation (or even did random addresses generation) and AdaLite simply won't check the balance of these addresses. No matter how the addresses of your wallet were generated, they should be always accessible with official Daedalus client.

### Sending ADA

##### <a id="fee">How do transaction fees work?</a>
Each transaction in the Cardano network [costs a fee](https://cardanodocs.com/cardano/transaction-fees/). There aren't any additional charges incurred by AdaLite. The fee depends linearly on the serialized transaction size in bytes and currently it's usually around 0.17-0.2 ADA per transaction. The transaction size is influenced mainly by the number of transaction inputs, which may vary depending on your transaction history. Intuitively - the more small inbound transactions you have, the bigger your fees for future outbound transactions may be. You can learn more about Cardano transactions in the [Official Docs](https://cardanodocs.com/cardano/transactions/).

##### <a id="amount">What is the minimum and maximum amount I can send?</a>
Transaction amount in Cardano works with the precision 0.000001 ADA = 1 Lovelace. Therefore you must send at least 0.000001 ADA.

The maximum amount sent can be at most your wallet balance minus the [fee](#fee) for that transaction, which may vary.

The absolute maximum amount you can theoretically currently send in AdaLite is 9007199254.740991 ADA ((2^53 - 1) / 10^6). In the future it may be raised to 45000000000000000 which is the absolute limit for Cardano transactions, as stated in their [docs](https://cardanodocs.com/cardano/transactions/).

##### <a id="send-delay">It says Transaction successful, but the balance and transaction history didn't change.</a>
You might not see the transaction history and balance updated immediately after performing the transaction, but do not worry, the balance and history might be delayed by approximately a minute. Please wait ~20 seconds and try to refresh the wallet again. Also, as the Cardano blockchain is very fast and there is no transaction backlog, we don't track pending transaction in the transaction history.
