# Troubleshooting

## Hardware Wallets

### The button to access AdaLite with Ledger is greyed out
You are probably using Firefox which does not have Ledger support on Adalite for now. We recommend you using Google Chrome instead.

### "Wallet initialization error" while connecting with my Ledger Nano S
If you are on a Linux system, please check you have the proper udev rules set. To set them, we recommend you downloading this repository: this repository: https://github.com/LedgerHQ/udev-rules and running the `add_udev_rules.sh` script in the downloaded folder.