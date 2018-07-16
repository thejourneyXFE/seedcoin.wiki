# How to install a Masternode for Linux

One wallet is installed remotely on the VPS, it will not have funds in it for security reasons. It is called "cold wallet". One wallet is installed locally on your windows computer, it will have the funds in it. It is called "hot wallet". It proofs that you own the funds and is used as a remote control for your masternode. This guide covers installing an Seedcoin Masternode on a linux vps running Ubuntu 16.04 with a Windows wallet as controller.

### 1. Prepare Collateral

Open your Windows (hot) wallet, go to File > Receiving addresses
Label your main adress with something like "main.
Go to "New Address" to generate a additional new address.
Enter Label: MN1 (or MN2, MN3 ... if you have already some masternode running) for the new address.
Copy the newly made address with right click > copy address
Send exactly 50000 coins to the new address you just made and wait for at least 15 confirmations!
While you are waiting you can continue to the next stop.

### 2. Prepare Masternode data

Open a new text document. Go to your controller (hot) wallet and go to Tools > Debug Console and:
- enter "masternode genkey" and copy the shown up private key to your text file. 
- enter "masternode outputs" and copy hown up the transaction id and the output index to your text file.
- copy your main wallet adress to the text file. 

### 3. Setup Masternode

Go to the masternode tab, click at "My Master Nodes" and at the "Create..." button.
Enter as Alias a short alias for your new node, for example mn1
Enter in Address your VPS (cold) wallet static ip and the port 9999 like 123.56.23.56:9999
Enter in Privkey your private key you generated in step 2
Enter in TxHash your transaction id you copied in step 2
Enter in Output Index the number you copied in step 2
Enter in Reward Address your main wallet address 
Enter in Reward % the number 100 ... to get 100% of the mn rewards to your main address.
Double check if everything is correct and hit the "OK" button.
Your masternodes shows up now in the "My Masternodes List. If not, hit the "Update" button ...
but do not start it now because we are not ready yet.

### 4. Set up your masternode

Get a clean and new linux vps here: https://www.vultr.com/?ref=7478460
Click at Deploy new server, choose a server location. Then select 64Bit Ubuntu 16.04 as Server type.
Take the smallest server size and hit the "Deploy now" button.
Login with a ssh client (use putty.exe for windows) to your new server. Access data you will find at "server datails"
If you are in, copy and paste this command:

    wget https://raw.githubusercontent.com/seedcoinfoundation/masternode-installer/master/install.sh && sudo chmod 755 install.sh && ./install.sh

Wait some minutes while our script installs all you need automaticly.
Confirm the firewall warninig with "y" and enter your server IP and your private masternode key from step 2 when the script asks for it. After is autoinstaller is done, you can leave the VPS with "exit"

### 5. Start your masternode

Go to your controller (hot) wallet, if its locked unlock it first. Select your masternode and hit the start button.
Do not stake with your controller wallet because you will mess up the collateral. Leave it locked or put staking=0 in 
the Seedcoin.conf file of your controller wallet. Your newly activated masternode should show up in the list quickly
and you will receive your first rewards in a while.
