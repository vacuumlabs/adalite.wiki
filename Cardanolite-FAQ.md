#### Disclaimer
CardanoLite is not created by Cardano Foundation. The official Cardano team did not review this code and is not responsible for any damage it may cause you. The CardanoLite project is in alpha stage and should be used for penny-transactions only. We appreciate the feedback, especially a review of the crypto-related code.

### Privacy and security
You are fully responsible for keeping your credentials safe!<br>
&nbsp;-&nbsp;[How does Cardanolite handle sensitive data?](#data-security)<br>
&nbsp;-&nbsp;[What is `mnemonic`?](#mnemonic)<br>
&nbsp;-&nbsp;[How to keep my wallet safe?](#keep-safe)<br>
&nbsp;-&nbsp;[I have forgotten or lost my mnemonic](#lost-mnemonic)<br>

### Daedalus compatibility
&nbsp;-&nbsp;[Can I use my Daedalus wallet in CardanoLite?](#daedalus-in)<br>
&nbsp;-&nbsp;[Can I use my CardanoLite wallet in Daedalus?](#daedalus-export)<br>

### Actions
Create a new wallet<br>
&nbsp;-&nbsp;[How to create a new wallet?](#create)<br>
Access an existing wallet<br>
&nbsp;-&nbsp;[How can I access my CardanoLite wallet?](#open)<br>
&nbsp;-&nbsp;[Can I open my Daedalus wallet in CardanoLite?](#daedalus-in)<br>
&nbsp;-&nbsp;[How to use hardware wallets (Trezor, Ledger)?](#hw-wallets)<br>
&nbsp;-&nbsp;[Where is my balance?](#balance)<br>
Send ADA<br> 
&nbsp;-&nbsp;[How to send funds?](#send)<br>
&nbsp;-&nbsp;[What is that transaction fee?](#fee)<br>
&nbsp;-&nbsp;[What is the smallest and the biggest amount I can send?](#amount)<br>
&nbsp;-&nbsp;[Why can't I send all my funds?](#net-amount)<br>
&nbsp;-&nbsp;[It says Transaction successful, but the balance didn't change.](#send-delay)<br>
Receive ADA<br>
&nbsp;-&nbsp;[How do I get some ADA?](#get-ada)<br>
&nbsp;-&nbsp;[What do used and unused addresses mean?](#un-used-addresses)<br>
&nbsp;-&nbsp;[Can I use `Already Used Addresses` to receive funds?](#used-addresses)<br>
&nbsp;-&nbsp;[Cannot see the funds that should have already arrived?](#send-delay)<br>
Refresh<br>
&nbsp;-&nbsp;[Bance and history seem outdated even after I've pressed 'refresh`.](#send-delay)<br>

***

##### <a id="data-security">How does Cardanolite handle sensitive data?</a>
When you open a wallet in CardanoLite, a wallet is created in your browser and stays there until you log out. No sensitive data are sent anywhere out. We cannot see them either. All the data about addresses balances and  transaction history are fetched from public [Cardano blockchain explorer](https://cardanoexplorer.com/) API (we use our own forked instance). The transactions are constructed and signed inside your browser (CardanoLite support for [Trezor model T](https://trezor.io/) is in progress) and signed transaction (not sensitive) is submitted into blockchain via tcp requests proxy. We may log your IP for visits statistics. 

##### <a id="mnemonic">What is `mnemonic`?</a>
Mnemonic is a passphrase to access a wallet. e.g. `civil void tool perfect avocado sweet immense fluid arrow aerobic boil flash`

We use the same compatible mnemonics as the [Deadalus](https://daedaluswallet.io/) official Cardano client - 12 words form [this wordlist](https://github.com/vacuumlabs/cardano/raw/master/wallet/valid-words.en.js), according to [BIP 39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki) standard.

##### <a id="keep-safe">How to keep my wallet safe?</a>
- Beware of phishing - bookmark your crypto related sites, then use those bookmarks and only those. Do not trust links in e-mail, private messages etc. and under any circumstances fill your sensitive data there. 
- Do not send your credentials via e-mail. 
- Do not store it as plaintext anywhere on your device. You may handwrite the mnemonic on paper and keep it safe (paper cannot be hacked from network).
- Get yourself a hardware wallet. We are working on [Trezor](https://trezor.io/) support right now.
- Double check addresses when sending funds. Submitted transactions cannot be reverted. 

##### <a id="lost-mnemonic">I have forgotten or lost my mnemonic</a>
Cardanolite does not really store your funds permanently - each time you interact with it, you have to insert the [mnemonic](#mnemonic) - the root password to your account. If you lose it, we cannot help you to restore the funds.

##### <a id="daedalus-in">Can I use my Daedalus wallet in CardanoLite?</a>
**No**, since Daedalus use a different address generation algorithm, you will see only a part (if any) of your addresses and funds from Daedalus account.

##### <a id="#daedalus-export">Can I use my CardanoLite wallet in Daedalus?</a>
**Yes**! You can decide any time to open CardanoLite wallet in [Daedalus](https://daedaluswallet.io/) official wallet app. **But** beware, that **any active usage (sending funds) from Daedalus may break the back compatibility** and you won't be able to use your wallet with CardanoLite anymore (you won't see your addresses (and associated funds) generated randomly by Daedalus)!


##### <a id="create">How to create a new wallet?</a>
Currently, there is only the option to create a wallet directly on the website, through generating a new [mnemonic](#mnemonic) directly there.

**This is the only chance to [save](#keep-safe) it securely** - before you access it for the first time! There is no place we store it for you.

You can also use [mnemonic](#mnemonic) generated by any compatible generator. 

##### <a id="open">How can I access my CardanoLite wallet?</a>
Just enter your [mnemonic](#mnemonic)(passphrase) in the login form and click `Go!`.

For now, we support access by a [mnemonic](#mnemonic). Support for encrypted JSON file and [hardware wallets](#hw-wallet) [Trezor model T](https://trezor.io/) is in progress.

##### <a id="hw-wallet">How to use hardware wallets?</a>
Computers might be vulnerable to attacks on program and operating system level. Thus the best security for your private key/passphrase is to store it where no one can steal it from. Special hardware wallet - vault e.g. [Trezor](https://trezor.io/) or [Ledger](https://www.ledgerwallet.com/) is better since the private key never leaves the device, yet it can sign transactions.
  
CardanoLite support for [Trezor model T](https://trezor.io/) is in progress.

##### <a id="balance">Where is my balance?</a>
You can see your account balance on `Dashboard` after you load a wallet and any time in the upper navigation menu.

The balance shown relies on the public [Cardano blockchain explorer](https://cardanoexplorer.com/) API data, which might be delayed for a minute.

##### <a id="send">How to send funds with CardanoLite?</a>
To send ADA just navigate to the `Send` in the upper navigation menu. Enter the `address`, where you want to send the funds e.g. `DdzFFzCqrhsvk6CSvgbH3fq9jvhUy3ifakcu58H4nEba9S1SvtuE7GyZ6vD1esT8hCCGQ9EqfL6SggryPmSCmMjELXKA1Qx1BySxqwy4`,  check it twice, because transactions cannot be reverted. Fill in the net [amount](#amount) the receiver will get, CardanoLite will show you the associated [fee](#fee) and click on the `Submit` button. You will be prompted to review transaction details again and confirm the transaction. 

Do not worry, that the [balance and a history might not update immediately](#send-delay).

##### <a id="fee">What is that transaction fee?</a>
Each transaction in the Cardano [costs a fee due to the Cardano protocol](https://cardanodocs.com/cardano/transaction-fees/). We do not charge you anything more. The fee is calculated automatically for given address and amount, and it consists of a fixed and variable part, that depends on transaction "text" length. You can see it on the right side of the form. 

The sum of the net transaction amount and the fee is the `total`, that cannot exceed your balance.

##### <a id="amount"> What is the smallest and the biggest amount I can send?</a>
Transaction amount in Cardano works with the precision 0.000001 ADA = 1 Lovelace. Thus you can send at least 0.000001 ADA.

The upper bound is, that the total of a net transaction amount plus [fee](#fee) cannot exceed your [balance](#balance).

##### <a id="net-amount">Why can't I send all my funds?</a>
**Yes, you can** send all your funds, but the total of a net transaction amount plus [the transaction fee](#fee) cannot exceed your [balance](#balance).

##### <a id="send-delay">It says Transaction successful, but the balance didn't change.</a>
You might not see the transaction history and balance updated immediately. Do not worry, balance and history show public [Cardano blockchain explorer](https://cardanoexplorer.com/) API data, which might be delayed for a minute.

##### <a id="get-ada">Where is my address to receive ADA?</a>
You can see your addresses to receive funds when you navigate to `Receive` in the upper menu. It is preferred to use new address to receive funds for enhanced privacy.

##### <a id="un-used-addresses">What do used and unused addresses mean?</a>
You can see your addresses to receive funds when you navigate to `Receive` in the upper menu. 

For each address, there is a copy to clipboard button <img src="https://github.com/vacuumlabs/cardano/raw/master/public_wallet_app/assets/copy.png"  alt="copy icon" height="14"> 
and a link to Cardano blockchain explorer <img alt="link to CardanoExplorer" height="14" src="https://github.com/vacuumlabs/cardano/raw/master/public_wallet_app/assets/link.png">, where you can check address history and get QR code for easier address sharing.

It is preferred to use new addresses for receiving funds for enhanced privacy because sender can see the history of transactions associated with an address. Even though already used addresses work as well.  

##### <a id="used-addresses">Can I use `Already Used Addresses` to receive funds?</a>
**Yes**, it will work fine. Using new addresses for receiving funds increases your privacy because sender can see the history of transactions associated with an address.
