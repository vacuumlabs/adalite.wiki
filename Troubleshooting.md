# Troubleshooting

## Hardware Wallets

### The button to access AdaLite with Ledger is greyed out
You are probably using Firefox which does not have Ledger support on Adalite for now. We recommend you using Google Chrome instead.

### "Wallet initialization error" while connecting with my Ledger Nano S
If you are on a Linux system, please check that you have the proper udev rules set. To set them, we recommend you downloading this repository: https://github.com/LedgerHQ/udev-rules and executing `./add_udev_rules.sh` in the downloaded folder.

### I see no Ledger device in the list of devices when logging in
Please make sure you started the Cardano app on your Ledger. Once you start it, Ledger should appear among the available devices.