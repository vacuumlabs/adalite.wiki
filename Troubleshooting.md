## Hardware Wallets

### "Wallet initialization error" or stuck on "Waiting for Commands..." while connecting with my Ledger Nano S/X

- If you are on a Linux system, please check that you have the proper udev rules set. To set them, we recommend you downloading this repository: https://github.com/LedgerHQ/udev-rules and executing `./add_udev_rules.sh` in the downloaded folder.

- On Windows 10 (build 1903) there are reports about AdaLite with Ledger Nano S/X displaying a U2F error. This is a general Ledger problem: https://www.ledger.com/windows-10-update-sunsetting-u2f-tunnel-transport-for-ledger-devices/ Once the solution from Ledger developers is ready, we will deploy the fix. Until then, please use Ledger on other platform or earlier Windows release.