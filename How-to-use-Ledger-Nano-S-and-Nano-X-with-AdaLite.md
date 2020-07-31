## This page might be outdated due to the Shelley update!
# Before you start
* Though the guide contains only images and mentions of Ledger Nano S, for Nano X the setup should basically be the same. Though Nano X supports Bluetooth, AdaLite currently supports Nano X only in USB mode.
* In order to store your ADA on the Ledger Nano S or Nano X device, you will need the following:
* An [initialized](https://support.ledgerwallet.com/hc/en-us/articles/360000613793) Ledger Nano S/X with the [latest](https://support.ledgerwallet.com/hc/en-us/articles/360002731113) firmware installed
* Ledger Live [installed and ready to use](https://support.ledger.com/hc/en-us/articles/360006395233)
* Ledger Nano S and Nano X is currently supported only on [Google Chrome](https://www.google.com/chrome/)

# Download Cardano app onto your Ledger device
Follow the [instructions](https://support.ledger.com/hc/en-us/articles/360020095874) on the Ledger site to install the Cardano app and allow your Ledger device to work with Cardano blockchain.

# Access your Cardano wallet on Ledger Nano S with AdaLite

1. Make sure that the site you are visiting is [https://adalite.io](https://adalite.io). Plug in your Ledger Nano S, enter your PIN code and choose **Cardano app**. 

![](https://lh6.googleusercontent.com/n0viYypaO_C4qoAuA4QOwIIBeB-CAnlX39u51E6sSNdPO-ufeyGUZjQrC-RQby-mGuleV3bk8w44H74t0gHQGOqrW6qqia5Le4wUwoeaef_HtFSn5FsUk6Q8WV4qEj_P_b2fVMup)

2. Ledger device should be in **Waiting for commands…** mode 

![](https://lh6.googleusercontent.com/PqBY6QPkROfWbMr52BnZz-wLS5TNiPHPwYSLF6h4v6HtQvo3JClBfVNUpltlYm-StNYLRu63nrmrvQJiIUrKYlkIRFUq-hnkxH4o4VYG6ojSPXtFoC8jZB6poF-rrTuVag-pGtXm)

3. On the AdaLite web page, click on the **Hardware wallet** tab, under **How do you want to access your Cardano Wallet?** title.

![](https://user-images.githubusercontent.com/46428265/54430772-e2bde000-4724-11e9-85d0-f8e6f14ef0de.png)

4. Here click on **Unlock with Ledger** button.

![](https://user-images.githubusercontent.com/46428265/54430788-e94c5780-4724-11e9-9891-f453864aa8ef.png)

<!--
5. If a dropdown with devices appears, select Nano S (or Nano X) and click "Connect".
![](https://user-images.githubusercontent.com/4980147/58401590-936a2900-805e-11e9-8f2a-9d1779774658.png)
-->

5. AdaLite will show **Loading wallet data...** message and wait for inputs from the Ledger device.

![](https://user-images.githubusercontent.com/46428265/54430796-ec474800-4724-11e9-80d3-edf3be73c0a4.png)

6. On the Ledger device, pass the Export public key message by pressing both buttons simultaneously.

![](https://lh3.googleusercontent.com/48MQwLZuAA6-cpri_Yg07qsrTeILIij9vbVZQ8SUwPr5aucdttBO1phSoyR7OHtSkR3kEDKdkFJxOFil5JIfZGmO1R0eG9A4ypUKq5mxaVzSXHXLaCI0w4yHvD9n9YApfQaEJ7cB)

7. On the device, **Confirm the export of public key** to AdaLite by clicking the appropriate button.

![](https://lh6.googleusercontent.com/n2EA8q7lzQWnbYLY7YccdM3Su4RK7jqbq1WKcrBf1u-1x7EHYHUzKMSDQxVW70bd4Erw0IY2piZotNwqUsSTEU7D15oqCfTcMXAFb8GmurH_b1Xdu3eohXvLYgwXZkSxE0X7xaG6)

8. You successfully accessed your Cardano wallet on the Ledger device. You can see your current balance, past transactions (if any) and your receive addresses.

![](https://user-images.githubusercontent.com/46428265/54430821-fff2ae80-4724-11e9-9fd7-c4a3bc37b1e3.png)

# Verify the receive address on your Ledger Nano S with AdaLite

1. Access your Ledger Cardano wallet as described in the chapter **Access your Cardano wallet on Ledger Nano S with AdaLite**.

Note: If you're on a mobile version of the app, you have to click on the Recieve ADA tab (mobile version image below).

![](https://user-images.githubusercontent.com/46428265/54430859-1a2c8c80-4725-11e9-93cc-0de5382b4cd8.png)

2. Click on **View more** link of any address to see address details. The address detail popup should open and then click on **Verify on Ledger** link. 

![](https://user-images.githubusercontent.com/4980147/54925306-5377b000-4f0e-11e9-8322-3ba34326cace.png)

3. AdaLite informs you that address is being verified by **Verifying address..** message and Ledger device will show you the derivation path and address hash. Confirm that they are correct.

![](https://user-images.githubusercontent.com/4980147/54925219-24f9d500-4f0e-11e9-89dd-1201be353f7e.png)


# Send ADA from your Ledger Nano S with AdaLite

1. Access your Ledger Cardano wallet as described in chapter **Access your Cardano wallet on Ledger Nano S with AdaLite**.

Note: If you're on a mobile version of the app, you have to click on the Send ADA tab (mobile version image below).

![](https://user-images.githubusercontent.com/46428265/54430858-1a2c8c80-4725-11e9-9bb5-a4d5bbeefbac.png)

2. Fill the address and amount fields in Send ADA form. Click **Send ADA**.

![](https://user-images.githubusercontent.com/46428265/54430825-008b4500-4725-11e9-9ad3-3cd1da55fe4c.png)

3. AdaLite will display a confirmation screen, just click **Confirm Transaction**.

![](https://user-images.githubusercontent.com/46428265/54430846-126ce800-4725-11e9-9af2-3c716b2b362d.png)

4. AdaLite will display a waiting screen with a spinner and **Waiting for Ledger...** message while you confirm the transaction on your Ledger device.

![](https://user-images.githubusercontent.com/46428265/54430847-126ce800-4725-11e9-8ae3-9bab03f9c024.png)

5. Confirm that you want to start a new transaction by pressing the right button on your Ledger device.

![](https://lh6.googleusercontent.com/TJDAE5Oi88nd6akCQzcg8iN-aTl9fudgf6tBWm5jvbXZOGc6Zv13FOZkPOQ-e54WFXouftTYZF4eS-_G76gnI7QKNaU0qXsNg6GfipqpnVIuXHaOQnhN_ErxlGp2lanQzgYIVhiP)

6. Verify the amount that will be sent and continue by pressing both buttons simultaneously.

![](https://lh6.googleusercontent.com/TJDAE5Oi88nd6akCQzcg8iN-aTl9fudgf6tBWm5jvbXZOGc6Zv13FOZkPOQ-e54WFXouftTYZF4eS-_G76gnI7QKNaU0qXsNg6GfipqpnVIuXHaOQnhN_ErxlGp2lanQzgYIVhiP)

7. Verify the receiving address. You can scroll the address by pressing right and left buttons. Continue by pressing both buttons simultaneously.

![](https://lh5.googleusercontent.com/RtYDGgyft0cKgAGZI-mNDaJlIzZV0J3pUwtfUF8gjfe4_IQxGSs_HHf1QQ9RzijP9O7QaTkfxadjIqlKqgIjMAh6uhqTlcF3yCZTM3aOZyYX4BMUWP3AHLNAsKJYkuyIs4057WEA)

8. Verify the transaction fee and continue by pressing both buttons.

![](https://lh5.googleusercontent.com/BIS9BYc9VfRi0z5rIdIvyUB41CabQB_j78fjs4F-BnfgWeP_cw-2C_XzaafdxZth10pmf7gLOCiVxR_P2vlsKsdOBUsWyf7k7HLXtEIs02xRcug-aMKv_qYi0FBY1hGfPfdigl3D)

9. If everything on previous screens matched the data displayed on the AdaLite confirmation screen, confirm the transaction by pressing the right button.

![](https://lh4.googleusercontent.com/VRTmDx4X868gae5jwPCo6mAEYxfz_YKL42VRhsay7cBUWOKITWcV3Q1bE_HIwJsTqGGHG8O3gZ_x1N0qHqe2F27HYD4f3E5zutHibeOd1GX6I4aMZ7OwIBB-qwJGgDYUwvHgsbpY)

10. AdaLite will submit the transaction. This may take some time (no more than 30 seconds).

![](https://user-images.githubusercontent.com/46428265/54430848-126ce800-4725-11e9-8594-d1cbffe3974c.png)

11. AdaLite informs you that transaction was successfully submitted with green message **Transaction successful**

![](https://user-images.githubusercontent.com/46428265/54430856-1a2c8c80-4725-11e9-8bf1-863b4e674013.png)

# Additional support
* For further Ledger Nano S device-related troubleshooting please refer to the official [Ledger website](https://support.ledger.com/hc/en-us/categories/115000820045-Ledger-Nano-S) or contact them [directly](https://support.ledger.com/hc/en-us/requests/new)
* For AdaLite website related issues, please review this [Troubleshooting section](https://github.com/vacuumlabs/adalite/wiki/Troubleshooting) or contact us at [adalite@vacuumlabs.com](mailto:adalite@vacuumlabs.com)
